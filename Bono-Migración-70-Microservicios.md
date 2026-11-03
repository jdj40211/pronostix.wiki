# Bono: migración >70 % a microservicios

Pronostix ya no es “un Flask y un monolito gordo”. La lógica de negocio quedó
repartida en **cuatro microservicios Flask** independientes. Django se quedó
como orquestador de HTML, compra v1 y Celery.

Eso cubre el bono de excelencia del Entregable 2 (>70 % de servicios y lógica
de negocio en microservicios funcionales).

---

## Matriz actualizada

| Módulo | ¿Dónde vive? | Decisión |
|---|---|---|
| Motor de pronósticos | `microservicio_pronosticos` | Estrangulado |
| Pasarela de pago | `microservicio_pagos` | Estrangulado |
| Catálogo + mercados + IVA + integración | `microservicio_catalogo` | Estrangulado |
| Estadísticas externas (Adapter) | `microservicio_estadisticas` | Estrangulado |
| Orquestación de compra + HTML + Celery | Django | Se queda (delgado) |

**Lectura del 70 %:** de los cinco bloques de negocio del sistema, **cuatro**
corren fuera del monolito. Solo la coreografía de compra (armar orden, persistir,
disparar tarea) sigue en Django, y el cobro real ya lo hace Flask.

---

## Arquitectura

```mermaid
flowchart LR
    Client --> Nginx
    Nginx -->|"HTML /api/v1/comprar"| Django
    Nginx -->|"/api/v2/pronosticos"| MS1[pronosticos_flask]
    Nginx -->|"/api/v2/pagos"| MS2[pagos_flask]
    Nginx -->|"/api/v2/catalogo"| MS3[catalogo_flask]
    Nginx -->|"/api/v2/estadisticas"| MS4[estadisticas_flask]
    Django -->|"HTTP PAGOS_URL"| MS2
    Django -->|"HTTP CATALOGO_URL"| MS3
    Django -->|"HTTP ESTADISTICAS_URL"| MS4
    Django --> Redis
    Worker[CeleryWorker] --> Redis
    Django --> Postgres
```

---

## Contratos v2 (para Postman)

```bash
curl http://localhost/api/v2/catalogo/eventos/
curl http://localhost/api/v2/catalogo/integracion/
curl -X POST http://localhost/api/v2/pagos/ \
  -H "Content-Type: application/json" \
  -d '{"orden_id":1,"monto":"14280","modo":"MOCK"}'
curl -X POST http://localhost/api/v2/estadisticas/forma/ \
  -H "Content-Type: application/json" \
  -d '{"local":"Nacional","visitante":"Millonarios","deporte":"futbol"}'
curl -X POST http://localhost/api/v2/pronosticos/ \
  -H "Content-Type: application/json" \
  -d '{"deporte":"futbol","mercados":["moneyline"]}'
```

En Docker Compose, Django llama a los MS por red interna (`PAGOS_URL`,
`CATALOGO_URL`, `ESTADISTICAS_URL`). Sin esas variables (tests locales) usa
implementaciones locales para no romper la suite.

---

## Qué falta para la entrega

Solo **AWS Academy**: EC2, Security Group, `docker compose up` o
`docker stack deploy`, IP elástica y evidencia (`docker ps`, curls, logs Celery).

El código, la wiki, el CI y los tests ya están en GitHub.

---

Ver también: [[Migración a Microservicios (Strangler Pattern)]] · [[Entregable 2 Integración y Resiliencia]]
