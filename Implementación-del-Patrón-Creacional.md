# Implementación del Patrón Creacional

**Proyecto:** Pronostix — proyecciones estadísticas para apuestas deportivas  
**Módulo:** Procesamiento de Compra de Pase Premium  
**Autores:** Juan David Sierra, Juan José Palacio, Camilo Soto  
**Curso:** Arquitectura de Software 2026 — Taller 01

## Problema

Comprar un pase premium implica validar el evento, armar una Orden con líneas, calcular IVA y liquidar el cobro en la pasarela propia (autorizar, capturar, evaluar riesgo). Si esa lógica vive en la vista de Django, se viola SRP, la vista crece con cada regla nueva y no se puede reutilizar el caso de uso desde una API.

## Solución arquitectónica

| Capa | Componente | Responsabilidad |
| --- | --- | --- |
| Interfaz | `ComprarPaseView` (CBV) | Captura el request y llama al servicio. Menos de 15 líneas. |
| Aplicación | `CompraService` | Orquesta Builder + pasarela inyectada (DIP). |
| Dominio | `OrdenBuilder` | Construye la orden con Fluent Interface y valida antes de `save()`. |
| Infraestructura | `PasarelaFactory` | Elige MOCK (consola) o REAL (pasarela propia con log) según `ENV_TYPE`. |

## Diagrama de clases

```mermaid
classDiagram
    class ComprarPaseView {
        +setup_service()
        +get()
        +post()
    }
    class CompraService {
        -pasarela
        -builder
        +preparar(request, evento_id)
        +crear(request, evento_id)
    }
    class OrdenBuilder {
        +para_usuario()
        +con_pase_de()
        +con_plan()
        +build() Orden
    }
    class PasarelaFactory {
        +get_pasarela() PasarelaPago
    }
    class PasarelaPago {
        <<interface>>
        +procesar(transaccion)
    }
    class MockPasarela
    class PasarelaPronostix
    class Orden

    ComprarPaseView --> CompraService : crea via Factory
    ComprarPaseView --> PasarelaFactory
    CompraService --> OrdenBuilder : orquesta
    CompraService --> PasarelaPago : DIP
    OrdenBuilder --> Orden : build()
    PasarelaFactory --> MockPasarela : ENV_TYPE=MOCK
    PasarelaFactory --> PasarelaPronostix : ENV_TYPE=REAL
    MockPasarela ..|> PasarelaPago
    PasarelaPronostix ..|> PasarelaPago
```

## Flujo

```mermaid
sequenceDiagram
    participant V as ComprarPaseView
    participant F as PasarelaFactory
    participant S as CompraService
    participant B as OrdenBuilder
    participant P as PasarelaPago

    V->>F: get_pasarela()
    F-->>V: MOCK o REAL segun ENV_TYPE
    V->>S: crear(request, evento_id)
    S->>B: para_usuario().con_pase_de().build()
    B-->>S: Orden valida persistida
    S->>P: procesar(transaccion)
    S-->>V: contexto (exito o error)
```

## Justificación de diseño

- **Service Layer:** la vista no conoce IVA, eventos finalizados ni cómo autoriza la tarjeta. Eso permite testear el caso de uso sin HTML y, más adelante, extraer Monetización a un microservicio (Strangler Pattern del dominio Pronostix).
- **Factory + variable de entorno:** `ENV_TYPE=MOCK` evita escribir logs reales en desarrollo. La vista no se modifica (OCP).
- **Builder:** impide persistir una orden incompleta, de un evento cerrado o de un plan gratuito. El cálculo de IVA queda encapsulado; el servicio se lee como un requerimiento de negocio.

## Snippet clave

```python
# ventas/services.py
def crear_api(self, request, evento_id):
    evento = self._evento(evento_id)

    usuario = usuario_de(request)
    if AccesoMercado.tiene_pase(usuario, evento):
        raise ConflictoNegocio('Ya existe un pase pagado para este evento.')

    try:
        orden = (
            self.builder
            .para_usuario(usuario)
            .con_pase_de(evento)
            .build()
        )
    except ValueError as exc:
        raise ConflictoNegocio(str(exc)) from exc

    transaccion = Transaccion.objects.create(
        orden=orden,
        monto=orden.total,
        moneda=orden.moneda,
    )
    if not self.pasarela.procesar(transaccion):
        orden.delete()
        raise ValueError('La pasarela rechazo el pago.')
    orden.confirmar_pago()
    return {'orden': orden, 'transaccion': transaccion, 'evento': evento}
```

`crear_api` es el caso de uso completo y lo consumen las dos capas: `ComprarPaseAPIView`
lo llama directo y lo traduce a JSON, mientras `CompraService.crear` lo envuelve para la
vista HTML. El usuario se resuelve con `usuario_de(request)`, una funcion de modulo de
`ventas/services.py`, no un metodo de la clase.

La pregunta "¿este usuario ya pagó el pase?" antes era una consulta a `LineaOrden` escrita
dentro del servicio. Ahora vive en `AccesoMercado.tiene_pase` (`ventas/domain/acceso.py`),
la misma clase que decide si un mercado premium se muestra. Así el servicio, el catálogo
("Pase activo") y la pantalla de compra responden lo mismo con una sola consulta.

Antes de pagar, `CompraService.preparar` le entrega a la pantalla el evento, el IVA y el
total ya calculados con `CalculadorImpuestos`, para que la plantilla no haga aritmética.

## Cómo demostrar MOCK vs REAL

```powershell
# Desarrollo: imprime [DEBUG] Mock Pasarela... en la consola de Django
$env:ENV_TYPE="MOCK"; python manage.py runserver

# Pasarela propia: escribe pasarela_CAMILO_SOTO.log
$env:ENV_TYPE="REAL"; python manage.py runserver
```

En Docker Compose el contenedor `web_django` arranca con `ENV_TYPE=REAL`; para probar el
mock basta cambiar esa variable en `docker-compose.yml`, sin tocar código.

Pruebas que lo respaldan: `test_mock_usa_consola`, `test_real_usa_pasarela_propia`,
`test_orquesta_builder_y_pasarela` y las cuatro del Builder (`test_build_valida_y_calcula_total_con_iva`,
`test_rechaza_datos_incompletos`, `test_rechaza_evento_finalizado`, `test_rechaza_plan_gratuito`).

---

Ver también: [[Justificación de la estructura de carpetas]] · [[Preparación para un API Gateway]]

