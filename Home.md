# Pronostix

Plataforma de proyecciones estadísticas para apuestas deportivas. Muestra
probabilidades por mercado; nunca recibe apuestas. Los cobros (suscripción y pase
premium) pasan por una pasarela de pago propia.

- **Repositorio:** [jdj40211/pronostix](https://github.com/jdj40211/pronostix)
- **Stack:** Django 5.2.17 + DRF 3.16.1, rama `main`
- **Equipo:** Juan David Sierra, Juan José Palacio, Camilo Soto
- **Curso:** Tópicos Especiales en Ingeniería de Software, EAFIT 2026-2

---

## Documentación técnica

| Página | Qué responde |
|---|---|
| [[Justificación de la estructura de carpetas]] | Por qué `domain/`, `infra/` y `api/` sobre el `models / views / urls` de Django, con qué criterio se reparte cada archivo, y qué prueba respalda cada afirmación |
| [[Implementación del Patrón Creacional]] | Diagrama de secuencia de la funcionalidad más compleja: la compra de un pase premium, desde la petición hasta la captura del pago |
| [[Preparación para un API Gateway]] | Qué decisiones del código permiten poner la API detrás de un Gateway sin reescribirla, y qué falta de verdad para tenerlo |
| [[Migración a Microservicios (Strangler Pattern)]] | Matriz de decisión entre cinco módulos, por qué el motor de pronósticos sale a Flask, y cómo Nginx reparte `/api/v1/` y `/api/v2/` en Docker Compose |

---

## Estado del código

Última verificación: 3 de septiembre de 2026, commit `51038a2`.

```
python manage.py test
Ran 21 tests in 0.715s
OK
System check identified no issues (0 silenced).
```

La suite cubre el Builder (4), la Factory (2), el servicio de compra (1), el control de
acceso a mercados (4), el motor de pronóstico (1), la capa web (4) y la API por código
de estado 201/400/404/409 más el listado (5).

## Flujo crítico

`POST /api/v1/comprar/` con `{"evento_id": N}` recorre, en orden:
`ComprarPaseAPIView` → `ComprarPaseSerializer` → `CompraService` → `OrdenBuilder`
(valida y calcula IVA) → `PasarelaFactory` → `PasarelaPago` (`MockPasarela` o
`PasarelaPronostix` según `ENV_TYPE`) → `201 Created`.

La misma operación está expuesta en HTML por `ComprarPaseView`, llamando al mismo
servicio.
