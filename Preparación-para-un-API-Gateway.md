# Preparación para un API Gateway

Pronostix todavía no corre detrás de un API Gateway. Esta página explica qué decisiones
del código actual lo hacen posible sin reescribir la API, cuáles son deliberadas, y qué
falta de verdad para que ese Gateway exista.

Estado verificado el 3 de septiembre de 2026 sobre la rama `main`
(commit `51038a2`, Django 5.2.17, DRF 3.16.1, 21 de 21 pruebas en verde).

Revisado el 12 de octubre de 2026 (commit `5b2242a`): las referencias a líneas apuntan
al código actual, y la sección 7 cuenta qué cambió cuando pusimos Nginx delante en el
Taller 02.

---

## 1. Qué es un API Gateway y qué problema resuelve

Un API Gateway es una pieza que se pone delante de uno o varios servicios y se vuelve la
única puerta pública hacia ellos. El cliente ya no conoce direcciones de servicios: le
habla al Gateway, y el Gateway enruta.

Existe porque hay un conjunto de preocupaciones que son idénticas para todos los
servicios y que nadie quiere resolver N veces: autenticación de la petición, límite de
tasa, versionado, CORS, registro y correlación de peticiones, caché de respuestas,
balanceo entre réplicas, corte de circuito cuando una instancia se cae. Sin Gateway,
cada servicio implementa eso por su cuenta, cada uno lo hace un poco distinto, y el
cliente carga con la diferencia.

La frontera que nos importa es esta:

| Lo resuelve el Gateway | Lo resuelve la aplicación |
|---|---|
| Quién puede hablar (token válido, cuota) | Qué puede hacer este usuario en este evento |
| A qué instancia va la petición | Qué hace la petición con el dominio |
| Reintentar, cortar, cachear | Si la operación es válida según el negocio |
| Versionado y enrutamiento por ruta | El significado de cada estado |

Un Gateway no sabe, ni debe saber, que un plan gratuito no genera cobro. Esa regla vive
en `ventas/domain/logic.py`. Preparar el sistema para un Gateway significa, sobre todo,
no ensuciar la API con cosas que son del Gateway, y no delegar en él cosas que son del
dominio.

---

## 2. Por qué `/api/v1/` desde ahora y no cuando haga falta

Porque la versión es lo único de una API que no se puede agregar después sin romper a
alguien. El día que exista un cliente apuntando a `/eventos/`, moverlo a
`/api/v1/eventos/` es un cambio incompatible y hay que coordinar el despliegue con
quien consume. Ponerlo desde el primer commit de la API cuesta cero.

Además, la regla de enrutamiento más simple que puede tener un Gateway es un prefijo de
ruta. Con `/api/v1/*` ya definido, la configuración de enrutamiento es una línea y no
un catálogo de rutas sueltas. Cuando exista `v2`, las dos versiones pueden convivir
detrás del mismo Gateway con reglas distintas, y la migración de clientes deja de ser
un evento con fecha.

En Pronostix el prefijo cumple hoy una tercera función: separa el espacio HTML del
espacio JSON dentro de la misma app.

```python
# ventas/urls.py
path('', CatalogoView.as_view(), name='catalogo'),
path('evento/<int:evento_id>/', EventoDetalleView.as_view(), name='evento_detalle'),
path('comprar/<int:evento_id>/', ComprarPaseView.as_view(), name='comprar_pase'),
path('api/v1/eventos/', EventoListAPIView.as_view(), name='api_eventos'),
path('api/v1/comprar/', ComprarPaseAPIView.as_view(), name='api_comprar'),
```

Todo lo que un Gateway debería exponer al mundo cuelga de un solo prefijo. Todo lo
demás es la aplicación web y puede quedar fuera.

---

## 3. La API no depende de sesión

Esto no es una casualidad de configuración, es explícito en `config/settings.py:50`:

```python
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': [],
    'DEFAULT_PERMISSION_CLASSES': [
        'rest_framework.permissions.AllowAny',
    ],
}
```

Al no montar `SessionAuthentication`, la API no lee la cookie de sesión de Django y no
exige token CSRF. La consecuencia práctica se ve en la prueba: `test_post_crea_orden_201`
hace un `POST` con `content_type='application/json'` sin login previo y sin cookie, y
recibe 201. Un `curl` desde cualquier parte se comporta igual que el cliente de pruebas.

**Por qué importa al escalar.** Si el estado del cliente vive en la sesión del servidor,
la petición número dos tiene que llegar al mismo proceso que atendió la número uno, o el
usuario "pierde" su estado. Eso obliga al Gateway a hacer afinidad de sesión (mandar
siempre al mismo backend según una cookie) o a montar un almacén de sesiones compartido.
Lo primero rompe el balanceo y complica los despliegues, porque sacar una instancia
implica botar las sesiones que tenía encima. Lo segundo agrega una dependencia de
infraestructura.

Sin sesión, cualquier réplica puede atender cualquier petición. Escalar es levantar otra
instancia y agregarla al balanceo, sin configuración adicional en el Gateway.

Es importante no exagerar la afirmación: **no depender de sesión no es lo mismo que
estar autenticado.** Hoy la API no tiene ninguna forma de identidad. Eso está en la
sección de límites.

---

## 4. Códigos de estado honestos y `domain/exceptions.py`

Un Gateway toma decisiones automáticas leyendo el código de estado, sin entender el
cuerpo de la respuesta:

- `5xx`: el backend falló. Reintentar en otra instancia, y si se repite, abrir el
  circuito y sacar esa instancia del balanceo.
- `4xx`: la petición estaba mal. No reintentar, contabilizar contra el cliente.
- `2xx`: éxito. Cachear si la ruta lo permite.

Si la API devolviera `200` con `{"error": ...}` en el cuerpo, el Gateway registraría
errores de negocio como éxitos y una caché podría guardar un fallo como si fuera una
respuesta buena. Si devolviera `500` ante un evento inexistente, el Gateway reintentaría
una petición que nunca va a funcionar, y en el peor caso abriría el circuito por culpa
de un cliente que escribió mal un id.

El caso más caro es el `409`. `ConflictoNegocio` se lanza, entre otros motivos, cuando
ya existe un pase pagado para ese evento (`ventas/services.py:48`). Si eso viajara como
`503`, el Gateway lo interpretaría como fallo transitorio y reintentaría: cobrar dos
veces al mismo usuario. `409` le dice al Gateway exactamente lo contrario, que el
problema es el estado y que reintentar no sirve.

**La relación con `domain/exceptions.py`** es lo que hace que esto sea estructural y no
disciplina. El dominio no conoce HTTP: lanza `EventoNoEncontrado` y `ConflictoNegocio`,
dos excepciones de seis líneas en total, cuya semántica es de negocio. La traducción a
código de estado ocurre en un único lugar por capa, y es un mapa de tres líneas:

```python
# ventas/api/views.py
except EventoNoEncontrado as exc:
    return Response({'error': str(exc)}, status=status.HTTP_404_NOT_FOUND)
except ConflictoNegocio as exc:
    return Response({'error': str(exc)}, status=status.HTTP_409_CONFLICT)
except ValueError as exc:
    return Response({'error': str(exc)}, status=status.HTTP_400_BAD_REQUEST)
```

La capa HTML traduce las mismas excepciones a su propio vocabulario en
`ventas/views.py:25` y `ventas/views.py:33`, sin que el dominio se entere de que existen
dos consumidores. Agregar un tercer consumidor, por ejemplo un cliente gRPC, es agregar
un tercer mapa, no tocar el negocio.

Cada código está cubierto por una prueba:

| Código | Prueba | Cómo se produce |
|---|---|---|
| 201 | `test_post_crea_orden_201` | La compra se completa y se serializa la orden |
| 400 | `test_post_sin_evento_id_400` | El serializer rechaza la forma de la petición |
| 404 | `test_post_evento_inexistente_404` | `EventoNoEncontrado` desde `CompraService._evento` |
| 409 | `test_post_evento_finalizado_409` | `ConflictoNegocio` desde la validación del Builder |

Nótese que el `400` lo produce el serializer y no el dominio: la validación de forma
(¿viene `evento_id`? ¿es un entero positivo?) es responsabilidad de la capa HTTP, y la
validación de negocio (¿el evento admite compra?) es del dominio. Son dos filtros
distintos y devuelven códigos distintos.

---

## 5. Qué comparten `PasarelaFactory` y un Gateway

Los dos son **indirección de proveedor**: el punto de uso no nombra la implementación
concreta.

`CompraService` recibe una pasarela y no sabe cuál es; solo sabe que cumple el contrato
`PasarelaPago`. La decisión se toma en un solo punto configurable:

```python
# ventas/infra/factories.py
env_type = os.getenv('ENV_TYPE', 'REAL').upper()
if env_type == 'MOCK':
    return MockPasarela()
return PasarelaPronostix()
```

Un Gateway hace lo mismo un nivel más arriba: el cliente pide `/api/v1/comprar/` y no
sabe qué instancia responde, ni si son tres réplicas, ni si mañana esa ruta la atiende
un servicio distinto. La decisión vive en la tabla de rutas del Gateway, un solo punto
configurable, y todas las implementaciones detrás cumplen el mismo contrato, que en ese
caso es el esquema JSON de la respuesta.

Verificado por `test_mock_usa_consola` y `test_real_usa_pasarela_propia`: cambiar la
implementación efectiva no requiere tocar el código que la usa, solo el entorno.

**El matiz que no queremos ocultar:** el paralelo es conceptual, no técnico. La Factory
es indirección dentro del proceso y se resuelve en tiempo de construcción del servicio;
el Gateway es indirección de red y se resuelve en cada petición. Lo que comparten es el
hábito de diseño: nadie codifica el proveedor concreto en el punto de uso, y por eso
sustituirlo no es una refactorización sino un cambio de configuración. Un equipo que ya
piensa así en el dominio no se resiste cuando la misma idea aparece en la
infraestructura.

---

## 6. Qué falta para tener un Gateway de verdad

Lo anterior describe una API que **puede** ponerse detrás de un Gateway. No describe un
sistema que ya lo tenga. Estas son las brechas reales, con su ubicación en el código.

**Identidad.** Es la más grande. `ventas/services.py:11` resuelve el usuario así:

```python
def usuario_de(request):
    if request.user.is_authenticated:
        return request.user
    User = get_user_model()
    usuario, _ = User.objects.get_or_create(username='camilo_soto', ...)
    return usuario
```

Ante una petición anónima cae a un usuario fijo. Es un atajo de desarrollo que sirve
para demostrar el flujo de compra sin montar login, y hay que decirlo con todas las
letras: **en producción esto es incorrecto**. Con un Gateway real, el Gateway valida el
token y propaga el sujeto (en un JWT o en una cabecera firmada), y el servicio lee esa
identidad. Hoy no existe ninguna ruta que pueda devolver `401` ni `403`.

**Autenticación y permisos.** `DEFAULT_AUTHENTICATION_CLASSES` está vacío y
`DEFAULT_PERMISSION_CLASSES` es `AllowAny`. Eso hoy es coherente con el punto anterior
(no hay identidad que verificar), pero es lo primero que cambia cuando la haya.

**Límite de tasa.** No hay `DEFAULT_THROTTLE_RATES`. Y hay una deuda visible: el modelo
`Plan` tiene un campo `limite_consultas_dia` que existe en la base de datos y no se
aplica en ninguna parte del código. Ese es justamente el tipo de límite que en una
arquitectura con Gateway termina configurado ahí y no en la aplicación, porque hay que
poder rechazar la petición antes de gastar un proceso de Django en ella.

**Contrato publicado.** No hay documento OpenAPI. Sin esquema, el Gateway no puede
validar peticiones en el borde, no puede generar portal de desarrollador y no puede
rechazar cuerpos malformados sin llegar al backend. Se resuelve agregando
`drf-spectacular` y exponiendo el esquema bajo el mismo prefijo `/api/v1/`.

**Paginación.** `EventoListAPIView` devuelve el listado completo con
`EventoSerializer(eventos, many=True)`. Con volumen real la respuesta crece sin techo, y
un Gateway con límite de tamaño de respuesta la cortaría. Falta `PageNumberPagination`.

**Estado local en la infraestructura.** `PasarelaPronostix.procesar` escribe el rastro de
auditoría en un archivo del disco del proceso:

```python
archivo_log = 'pasarela_CAMILO_SOTO.log'
```

Con una sola instancia funciona. Con varias réplicas detrás de un Gateway, la auditoría
queda repartida en N discos distintos y ninguno tiene la historia completa. Debe ir a
salida estándar (para que la recoja el recolector de logs) o a un almacén compartido.

**Correlación y observabilidad.** No hay identificador de petición. Un Gateway
típicamente inyecta una cabecera de correlación, y hoy nada en la aplicación la lee ni la
propaga hacia el log de la pasarela. Sin eso, seguir una compra a través del Gateway y
del backend es reconstruirla por marca de tiempo.

**Sonda de salud.** No existe una ruta barata tipo `/health` que responda sin tocar la
base de datos. El Gateway la necesita para decidir si una instancia sigue en el
balanceo. (El microservicio Flask ya tiene `GET /api/v2/pronosticos/salud`; Django
sigue sin una.)

**Ubicación de las rutas.** `/api/v1/` está declarado dentro de `ventas/urls.py`, mezclado
con las rutas HTML, porque hoy hay una sola app. Cuando haya más, el prefijo debería ser
del proyecto, con un `path('api/v1/', include(...))` en `config/urls.py`, de modo que
agregar una app no implique repetir el prefijo en cada una.

### Lectura honesta del estado

Lo que está hecho es la parte que sería cara de corregir después: el versionado en la
ruta, la ausencia de sesión, la semántica correcta de los códigos de estado y la
traducción de errores en un solo punto. Lo que falta (autenticación, límite de tasa,
esquema, paginación, salud, correlación) es aditivo: se agrega sin reescribir el
dominio, porque nada de eso vive dentro del dominio. Esa es exactamente la propiedad que
buscábamos con la separación descrita en
[[Justificación de la estructura de carpetas]].

---

## 7. Lo que cambió con el Taller 02

En el Taller 02 pusimos Nginx delante de Django y del nuevo microservicio Flask. No es un
API Gateway completo, pero ya hace la parte de enrutamiento que describe esta página, y
sirvió para comprobar si las decisiones de arriba aguantaban.

**El prefijo de versión pagó lo que prometía.** La sección 2 decía que con `/api/v1/` ya
definido, enrutar sería una línea y que `v2` podría convivir con `v1`. Así fue: en
`nginx/nginx.conf` la ruta estrangulada es un solo `location /api/v2/pronosticos` y todo
lo demás cae en Django por defecto. Ningún cliente de `/api/v1/` tuvo que cambiar.

**Una sola puerta pública.** Django y Flask no publican puertos en
`docker-compose.yml`; solo Nginx escucha en el `80`. Es la propiedad básica de un Gateway:
el cliente no conoce direcciones de servicios.

**Los códigos de estado se mantuvieron honestos al cruzar el proxy.** Nginx no reescribe
respuestas, así que el `409` de la compra y el `400` del microservicio llegan intactos al
cliente. El microservicio además devuelve todos sus errores con la misma forma JSON
(`{"error": {"codigo", "mensaje"}}`), incluidos `404`, `405` y `500`.

**Lo que Nginx no resuelve.** Sigue sin haber identidad, autenticación, límite de tasa,
esquema OpenAPI ni cabecera de correlación. Todo lo de la sección 6 sigue pendiente salvo
la sonda de salud del microservicio. El detalle de la migración está en
[[Migración a Microservicios (Strangler Pattern)]].
