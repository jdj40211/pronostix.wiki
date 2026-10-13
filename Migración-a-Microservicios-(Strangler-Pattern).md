# Migración a Microservicios (Strangler Pattern)

**Módulo estrangulado: Motor de pronósticos.**

Pronostix sigue siendo un monolito Django. Lo que cambia es que el cálculo de
probabilidades por mercado deja de vivir dentro de él y pasa a un microservicio Flask
independiente. Nginx queda delante de los dos y decide a quién va cada petición por la
URL: `/api/v1/` sigue en Django, y `/api/v2/pronosticos/` va a Flask. El cliente le habla
a una sola dirección y no sabe que detrás hay dos sistemas.

---

## 1. Matriz de decisión

Se evaluaron los cinco módulos del sistema con los tres criterios del taller. El
acoplamiento se mide por cuántas tablas del monolito tendría que leer o escribir el
módulo si saliera de Django.

| Módulo | Carga de CPU | Frecuencia de cambio | Acoplamiento a la BD | Decisión |
|---|---|---|---|---|
| Catálogo de eventos (`CatalogoService`) | Baja: un `SELECT` con dos `JOIN` | Baja | Alto: `Evento`, `Equipo`, `Competicion` | Mantener en Django |
| Control de acceso a mercados (`AccesoMercado`) | Baja | Media: cambia con los planes | Muy alto: `LineaOrden`, `Orden`, `Suscripcion`, `Plan`, usuario | Mantener en Django |
| Compra de pase (`CompraService` + `OrdenBuilder`) | Baja | Media | Muy alto: escribe `Orden`, `LineaOrden`, `Transaccion` en una sola operación | Mantener en Django |
| Pasarela de pago (`PasarelaFactory`) | Media: riesgo y captura | Baja | Medio: actualiza `Transaccion` | Mantener en Django por ahora |
| **Motor de pronósticos (`MotorPronostico`)** | **Muy alta en producción**: recalcula todos los mercados de cada evento | **Alta**: cada recalibración es una versión nueva del modelo | **Nulo**: recibe deporte, mercados y rankings; no lee ni escribe tablas | **Estrangular (Flask)** |

### Justificación

**Por qué el motor de pronósticos.** Es el único módulo que gana en los tres criterios a
la vez:

- **Consumo de recursos.** Hoy las probabilidades son una línea base fija, pero en un
  producto real el motor corre simulaciones por evento y por mercado, y lo hace para
  todos los partidos del día antes de que abran los mercados. Es trabajo de CPU puro.
  Dentro del monolito, un recálculo masivo ocupa los mismos workers de Gunicorn que
  atienden el catálogo y las compras: un lote de pronósticos pesado deja a los usuarios
  esperando para pagar un pase. Fuera, se escala solo el motor.
- **Frecuencia de cambio.** El modelo es lo que más se itera en Pronostix (`v1-forma-reciente`
  hoy, la siguiente calibración mañana). Cada ajuste dentro del monolito obliga a
  redesplegar Django completo, con su migración y su riesgo de tumbar la compra. Como
  microservicio, una versión nueva del modelo es redesplegar un contenedor de 50 MB.
- **Acoplamiento.** `MotorPronostico` ya era una clase sin dependencias de Django: no
  importa ningún modelo, no toca el ORM y no conoce al usuario. Es una función de datos
  planos a datos planos. Extraerlo no obliga a compartir la base de datos ni a duplicar
  tablas, que es justo lo que hace caro estrangular un módulo.

**Por qué no la compra, aunque sea el flujo crítico.** La compra de un pase escribe
`Orden`, `LineaOrden` y `Transaccion` en la misma operación, y el control de acceso lee
esas mismas tablas para decidir si un mercado premium se muestra. Sacarla a Flask
obligaría a que los dos servicios compartan base de datos (y entonces no son
independientes) o a partir el modelo de datos y sincronizarlo (y entonces el taller se
vuelve un problema de consistencia distribuida). Es el ejemplo de lo que la matriz
recomienda no estrangular primero.

**Por qué no la pasarela.** Es candidata a futuro (mismo patrón, ya está detrás de una
interfaz `PasarelaPago`), pero cambia poco y su costo de CPU es bajo. No resuelve ningún
cuello de botella hoy.

---

## 2. Arquitectura nueva

```mermaid
flowchart LR
    C[Cliente<br/>navegador / Postman] -->|:80| N[Nginx<br/>proxy inverso]

    subgraph Docker Compose
        N -->|"/ , /api/v1/*"| D[web_django<br/>Gunicorn :8000<br/>monolito v1]
        N -->|"/api/v2/pronosticos*"| F[pronosticos_flask<br/>Gunicorn :5000<br/>microservicio v2]
        N -->|"/static/*"| S[(static_data)]
        D --> P[(PostgreSQL 15<br/>db)]
        D -. collectstatic .-> S
    end
```

Solo Nginx publica un puerto. Django y Flask no tienen `ports:` en el
`docker-compose.yml`: son alcanzables únicamente desde la red interna de Docker. El
microservicio tampoco tiene base de datos, porque no la necesita.

| Servicio | Imagen | Rol |
|---|---|---|
| `db` | `postgres:15` | Base de datos del monolito, con `healthcheck` para que Django no arranque antes |
| `web_django` | `Dockerfile` raíz, `python:3.11-slim` | Migra, recolecta estáticos, siembra datos y arranca Gunicorn |
| `pronosticos_flask` | `microservicio_pronosticos/Dockerfile`, `python:3.11-alpine` | Motor de pronósticos detrás de Gunicorn |
| `nginx` | `nginx:1.25-alpine` | Único punto de entrada; enruta por prefijo de URL y sirve `/static/` |

### Ruteo en Nginx

```nginx
# nginx/nginx.conf
upstream django_v1 { server web_django:8000; }
upstream flask_v2  { server pronosticos_flask:5000; }

server {
    listen 80;

    location /static/ { alias /var/www/static/; }

    # Ruta estrangulada: el motor de pronósticos ya vive en Flask.
    location /api/v2/pronosticos {
        proxy_pass http://flask_v2;
    }

    # Monolito legado: /api/v1/, vistas HTML y admin siguen en Django.
    location / {
        proxy_pass http://django_v1;
    }
}
```

Nginx elige la `location` con el prefijo más largo que coincide, así que
`/api/v2/pronosticos/` gana sobre `/` sin depender del orden en el archivo. Todo lo que
no está estrangulado cae en Django por defecto, que es lo que pide el patrón: el
monolito sigue atendiendo todo lo que nadie ha migrado.

---

## 3. Cómo se logró la separación técnica

**Qué salió del monolito.** La lógica de `ventas/domain/modelo.py` (`MotorPronostico`)
se trasladó a `microservicio_pronosticos/motor.py`. El microservicio no importa nada de
Django: son dos archivos (`motor.py` con el cálculo y `app.py` con la API) y dos
dependencias (`Flask` y `gunicorn`).

```
microservicio_pronosticos/
  app.py            API REST: rutas, validación de entrada y manejo de errores
  motor.py          Lógica de negocio extraída: probabilidades por deporte y mercado
  test_app.py       14 pruebas del motor y de la API
  requirements.txt  Flask + gunicorn
  Dockerfile        Imagen propia, independiente de la de Django
```

**Separación de responsabilidades dentro del servicio.** `motor.py` valida y calcula, y
lanza `ErrorValidacion` cuando la entrada no tiene sentido de negocio. `app.py` no
calcula nada: traduce esa excepción a `400`. Es la misma frontera que el monolito ya
tenía entre `domain/exceptions.py` y las vistas (ver
[[Preparación para un API Gateway]], sección 4).

**El microservicio ya evolucionó por su cuenta.** La versión en Flask acepta
`ranking_local` y `ranking_visitante` (el campo `Equipo.ranking` que el monolito tenía y
nunca usaba) y ajusta las probabilidades del moneyline y el hándicap según la diferencia
de puestos. Sin rankings devuelve exactamente la misma línea base que el monolito
(probado en `test_sin_ranking_conserva_la_linea_base_del_monolito`). Ese cambio no
obligó a tocar ni redesplegar Django, que es justo el beneficio que justificó la
extracción.

### Contrato de la API v2

`POST /api/v2/pronosticos/`

```json
{
  "deporte": "futbol",
  "mercados": ["moneyline", "totales", "handicap"],
  "ranking_local": 3,
  "ranking_visitante": 12
}
```

Respuesta `200`:

```json
{
  "servicio": "pronosticos-flask",
  "version_api": "v2",
  "deporte": "futbol",
  "pronosticos": [
    {
      "mercado": "moneyline",
      "probabilidades": {"local": 0.51, "empate": 0.3, "visitante": 0.19},
      "mas_probable": "local",
      "valor_esperado": 0.51,
      "version_modelo": "v1-forma-reciente"
    }
  ]
}
```

`GET /api/v2/pronosticos/salud` responde `{"estado": "ok"}` sin hacer cálculos. Es la
sonda de salud barata que la página del Gateway señalaba como faltante.

### Resiliencia: errores estructurados

Todas las respuestas de error tienen la misma forma, para que un cliente (o un Gateway)
las procese sin leer texto libre:

```json
{
  "error": {"codigo": "validacion", "mensaje": "\"deporte\" es obligatorio.", "campo": "deporte"},
  "servicio": "pronosticos-flask"
}
```

| Código | Cuándo | Prueba |
|---|---|---|
| 400 `validacion` | Falta `deporte`, `mercados` vacío o con un mercado inexistente, ranking negativo o no entero | `test_400_si_falta_deporte`, `test_400_si_mercado_no_existe`, `test_400_si_ranking_no_es_entero` |
| 400 `json_invalido` | El cuerpo dice ser JSON pero está roto | `test_400_si_json_esta_roto` |
| 400 `contenido_invalido` | No se envió `Content-Type: application/json` | `test_400_si_no_es_json` |
| 404 / 405 | Ruta o método inexistente: también en JSON, no la página HTML de Flask | `test_405_estructurado` |
| 500 `error_interno` | Cualquier excepción no prevista: se registra en el log y el cliente recibe un mensaje genérico, sin traza | `test_500_estructurado` |

El `500` está separado del `400` a propósito: un `400` le dice al cliente que no
reintente, un `500` le dice que el fallo es del servicio. Si el motor devolviera `500`
ante una entrada mal formada, un Gateway reintentaría peticiones que nunca van a
funcionar.

---

## 4. Impacto esperado en el sistema

- **Aislamiento de carga.** Un recálculo masivo de pronósticos consume los workers del
  contenedor `pronosticos_flask`, no los de Django. La compra de pases y el catálogo no
  se degradan cuando el motor está ocupado.
- **Escalado independiente.** El motor no tiene estado ni base de datos, así que escalar
  es `docker compose up --scale pronosticos_flask=3`; Nginx reparte entre réplicas por el
  nombre del servicio. Django no se toca.
- **Despliegues más pequeños.** Una versión nueva del modelo es reconstruir una imagen
  Alpine con dos archivos de Python, sin migraciones ni riesgo para el flujo de compra.
- **Falla contenida.** Si el microservicio cae, `/api/v2/pronosticos/` responde `502`
  desde Nginx, pero el catálogo, el detalle de eventos y la compra siguen funcionando,
  porque todavía leen las predicciones ya guardadas en la base de datos del monolito.
- **Costo que aceptamos.** Una llamada al motor ahora es un salto de red en vez de una
  llamada de función, y hay un contenedor más que operar y monitorear.

---

## 5. Cómo probarlo

```bash
docker compose up -d --build
docker compose ps        # db, web_django, pronosticos_flask y nginx en estado Up
```

Si el puerto 80 ya está ocupado en la máquina, Nginx se puede publicar en otro sin tocar
archivos: `$env:NGINX_PORT='8080'; docker compose up -d --build` (y los `curl` van a
`localhost:8080`).

Ruta vieja, atendida por Django:

```bash
curl http://localhost/api/v1/eventos/
```

Ruta estrangulada, atendida por Flask:

```bash
curl -X POST http://localhost/api/v2/pronosticos/ \
  -H "Content-Type: application/json" \
  -d '{"deporte": "futbol", "mercados": ["moneyline", "totales"], "ranking_local": 3, "ranking_visitante": 12}'
```

Error estructurado:

```bash
curl -X POST http://localhost/api/v2/pronosticos/ \
  -H "Content-Type: application/json" -d '{"mercados": ["corners"]}'
```

Aislamiento: Django y Flask no responden desde fuera de Docker.

```bash
curl http://localhost:8000/   # falla: el puerto no está publicado
curl http://localhost:5000/   # falla: el puerto no está publicado
```

Bifurcación del tráfico en los logs:

```bash
docker compose logs nginx web_django pronosticos_flask
```

Pruebas del microservicio sin Docker:

```bash
cd microservicio_pronosticos
pip install -r requirements.txt
python -m unittest -v
```

---

## 6. Lo que falta para cerrar el estrangulamiento

El patrón del estrangulador es incremental, y este es el primer paso, no el último:

- **Django todavía conserva su copia del motor.** `ventas/domain/modelo.py` sigue
  existiendo porque `PrediccionService.generar_para` y el comando `seed_pronostix` lo
  usan para guardar predicciones. El siguiente paso es que ese servicio llame a
  `/api/v2/pronosticos/` por HTTP y entonces borrar `modelo.py` del monolito. Mientras
  tanto hay dos implementaciones del cálculo base, y las protege la prueba que exige que
  den el mismo resultado sin rankings.
- **Sin autenticación entre servicios.** El microservicio confía en que solo Nginx le
  habla. Es cierto dentro de la red de Docker, pero no es una garantía de seguridad.
- **Sin límite de tasa ni caché** en la ruta v2. Nginx podría cachear respuestas
  idénticas, porque el cálculo es determinista para la misma entrada.

---

Ver también: [[Justificación de la estructura de carpetas]] (por qué el motor ya estaba
aislado) · [[Preparación para un API Gateway]] (qué parte de un Gateway ya hace Nginx)
