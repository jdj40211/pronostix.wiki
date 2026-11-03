# Pronostix

Plataforma de proyecciones estadísticas para apuestas deportivas. Muestra
probabilidades por mercado; nunca recibe apuestas. Los cobros (suscripción y pase
premium) pasan por una pasarela de pago propia.

- **Repositorio:** [jdj40211/pronostix](https://github.com/jdj40211/pronostix)
- **Stack:** Django 5.2.17 + DRF 3.16.1 (monolito), Flask 3 (microservicio de pronósticos), Nginx, PostgreSQL 15, Redis + Celery, rama `main`
- **Equipo:** Juan David Sierra, Juan José Palacio, Camilo Soto
- **Curso:** Tópicos Especiales en Ingeniería de Software, EAFIT 2026-2

---

## Documentación técnica

Las páginas están agrupadas por entrega. Cada una se puede leer sola, pero el orden de
la tabla es el orden en que se fue construyendo el sistema.

### Taller 01: monolito por capas

| Página | Qué responde |
|---|---|
| [[Justificación de la estructura de carpetas]] | Por qué `domain/`, `infra/` y `api/` sobre el `models / views / urls` de Django, con qué criterio se reparte cada archivo, y qué prueba respalda cada afirmación |
| [[Implementación del Patrón Creacional]] | Diagrama de secuencia de la funcionalidad más compleja: la compra de un pase premium, desde la petición hasta la captura del pago |
| [[Preparación para un API Gateway]] | Qué decisiones del código permiten poner la API detrás de un Gateway sin reescribirla, y qué falta de verdad para tenerlo |

### Taller 02: Strangler Pattern

| Página | Qué responde |
|---|---|
| [[Migración a Microservicios (Strangler Pattern)]] | Matriz de decisión entre cinco módulos, por qué el motor de pronósticos sale a Flask, y cómo Nginx reparte `/api/v1/` y `/api/v2/` en Docker Compose |

### Entregable 2: integración y resiliencia

| Página | Qué responde |
|---|---|
| [[Entregable 2 Integración y Resiliencia]] | Celery + Redis, API propia y consumo del aliado, Adapter a TheSportsDB, i18n ES/EN y despliegue Swarm/AWS |
| [[Bono Migración 70 Microservicios]] | Cómo se pasó de 1 a 4 microservicios Flask (>70 % de la lógica fuera de Django) |

---

## Arquitectura actual

```mermaid
flowchart LR
    C[Cliente] -->|:80| N[Nginx]
    N -->|"/ , /api/v1/*"| D[Django<br/>monolito]
    N -->|"/api/v2/pronosticos*"| F[Flask<br/>motor de pronósticos]
    D --> P[(PostgreSQL)]
    D --> R[(Redis)]
    W[CeleryWorker] --> R
```

Nginx es la única puerta pública. Lo que ya se estranguló (el motor de pronósticos) va a
Flask; la compra dispara una tarea Celery. El detalle del Entregable 2 está en
[[Entregable 2 Integración y Resiliencia]].

---

## Cómo correrlo

Con Docker (lo que se entrega en el Taller 02):

```powershell
git clone https://github.com/jdj40211/pronostix.git
cd pronostix
docker compose up -d --build
```

Queda en http://localhost. La base de datos se migra y se siembra sola al arrancar. Si el
puerto 80 está ocupado: `$env:NGINX_PORT='8080'; docker compose up -d --build`.

Sin Docker (solo el monolito, con SQLite):

```powershell
python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py seed_pronostix
python manage.py runserver
```

---

## Estado del código

Última verificación: 12 de octubre de 2026, commit `5b2242a`.

```
python manage.py test
Ran 27 tests in 13.648s
OK

cd microservicio_pronosticos
python -m unittest
Ran 14 tests in 0.035s
OK
```

La suite de Django cubre el Builder (4), la Factory (2), el servicio de compra (1), el
control de acceso a mercados (4), el motor de pronóstico (1), la capa web (10: compra,
desglose de IVA, pase activo, nombres de equipos y 404) y la API por código de estado
201/400/404/409 más el listado (5).

La del microservicio cubre el motor (4: línea base igual a la del monolito, sin empate en
baloncesto, efecto del ranking, probabilidades que suman 1) y la API (10: salud, varios
mercados, los cinco casos de `400`, `405` y `500` en JSON).

## Flujo crítico

`POST /api/v1/comprar/` con `{"evento_id": N}` recorre, en orden:
`ComprarPaseAPIView` → `ComprarPaseSerializer` → `CompraService` → `OrdenBuilder`
(valida y calcula IVA) → `PasarelaFactory` → `PasarelaPago` (`MockPasarela` o
`PasarelaPronostix` según `ENV_TYPE`) → `201 Created`.

La misma operación está expuesta en HTML por `ComprarPaseView`, llamando al mismo
servicio.

`POST /api/v2/pronosticos/` no toca Django: Nginx lo manda a Flask, `app.py` comprueba que
el cuerpo sea JSON y `motor.py` valida los campos y calcula las probabilidades.
