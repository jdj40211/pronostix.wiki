# Entregable 2: Integración y Resiliencia

Pronostix evoluciona el Strangler del Taller 02 con comunicación asíncrona
(Celery + Redis), integración entre equipos (API propia + consumo del aliado),
consumo de un tercero vía Adapter, i18n bilingüe y artefactos para AWS Swarm.

Además, el **bono >70 %** ya está cubierto: pagos, catálogo, estadísticas y
pronósticos corren como microservicios Flask. Detalle en
[[Bono Migración 70 Microservicios]].

---

## 1. Arquitectura actual

```mermaid
flowchart LR
    Client[Cliente] -->|:80| Nginx
    Nginx -->|"/ , /api/v1/*"| Django
    Nginx -->|"/api/v2/pronosticos*"| Flask
    Django --> Postgres[(PostgreSQL)]
    Django --> Redis[(Redis)]
    Worker[CeleryWorker] --> Redis
    Django -->|"Adapter"| Terceros[TheSportsDB]
    Django -->|"HTTP"| Aliado[API_aliado]
```

| Pieza | Rol |
|---|---|
| Nginx | Única puerta pública; rutea v1/HTML a Django y v2 a Flask |
| Django | Catálogo, compra, acceso, i18n, integración |
| Flask | Motor de pronósticos (ya estrangulado) |
| Redis + worker | Cola y tareas de fondo tras la compra |
| Adapter | `ProveedorEstadisticas` → Mock o TheSportsDB |
| Aliado | Cliente HTTP con degradación si no hay URL |

---

## 2. Comunicación asíncrona

Tras un pago exitoso, `CompraService.crear_api` dispara
`notificar_compra_pase.delay(...)`. El worker (misma imagen del monolito,
comando `celery -A config worker -l info`) toma el mensaje de Redis y deja
el rastro en el log. La respuesta HTTP al usuario no espera el correo.

Broker: `CELERY_BROKER_URL=redis://redis:6379/0`.

En tests: `CELERY_TASK_ALWAYS_EAGER=1` ejecuta la tarea en proceso.

---

## 3. Servicios: exponer, consumir, Adapter

**Exponemos** `GET /api/v1/integracion/` con el contrato JSON del sistema
(proyecto, versión, eventos vigentes, mercados free). Es lo que el equipo
aliado debe llamar.

**Consumimos** al aliado con `ClienteAliado` (`ALIADO_API_URL`). Si la URL
está vacía o falla la red, la portada muestra un contrato de respaldo y la
app sigue respondiendo.

**Tercero vía Adapter:** `ProveedorEstadisticas` en el dominio;
`MockEstadisticas` y `TheSportsDbAdapter` en `infra/`. `EstadisticasFactory`
elige según `STATS_PROVIDER`. El detalle del evento muestra la forma reciente
sin acoplar la vista al HTTP.

---

## 4. i18n y usabilidad

- Idiomas: español (default) e inglés.
- Textos de plantillas con `{% trans %}` / `{% blocktrans %}`.
- Selector de idioma en el encabezado (`set_language`).
- Catálogo, compra, 404 y bloque del aliado con feedback claro (pase activo,
  desglose IVA, estados vacíos).

---

## 5. Despliegue AWS Academy

### Compose (una instancia EC2)

```bash
git clone https://github.com/jdj40211/pronostix.git
cd pronostix
docker compose up -d --build
```

### Swarm (manager + worker)

1. Security Group: 22, 80, 2377/tcp, 7946/tcp+udp, 4789/udp.
2. Manager: `docker swarm init --advertise-addr <IP_PRIVADA>`.
3. Worker: `docker swarm join --token ...`.
4. Secrets de GitHub Actions → imágenes en Docker Hub.
5. `DOCKERHUB_USER=tu_usuario docker stack deploy -c docker-stack.yml pronostix`.

Prueba de resiliencia: `docker rm -f <contenedor>`; Swarm recrea la réplica.
Escalar workers: `docker service scale pronostix_worker=5`.

---

## 6. Cómo probar

```bash
docker compose up -d --build
curl http://localhost/api/v1/integracion/
curl -X POST http://localhost/api/v1/comprar/ \
  -H "Content-Type: application/json" -d '{"evento_id":1}'
docker compose logs worker
```

Cambiar idioma en la UI (selector del encabezado) o con cookie `django_language=en`.

---

Ver también: [[Migración a Microservicios (Strangler Pattern)]] · [[Preparación para un API Gateway]]
