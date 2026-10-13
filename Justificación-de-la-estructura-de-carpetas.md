# Justificación de la estructura de carpetas

Django ofrece por defecto `models.py`, `views.py` y `urls.py`. Pronostix agrega tres
carpetas dentro de la app `ventas`: `domain/`, `infra/` y `api/`. Esta página explica
qué problema concreto resolvió cada una, con qué criterio se reparten los archivos, y
qué prueba de la suite respalda cada afirmación.

Estado verificado el 3 de septiembre de 2026 sobre la rama `main`
(commit `51038a2`, Django 5.2.17, DRF 3.16.1, 21 de 21 pruebas en verde).

Revisado el 12 de octubre de 2026 (commit `5b2242a`, 27 de 27 pruebas en verde): las
referencias a archivo y línea apuntan al código actual. Las cifras del refactor (las 49
líneas, las 1256 líneas del dominio) se dejan como estaban, porque describen ese momento.

---

## 1. El problema que teníamos

La estructura no fue una decisión de diseño previa: fue una refactorización con causa.
El commit `51038a2` del 2 de septiembre, *"mover reglas de negocio de modelos y vistas
al dominio"*, borra 49 líneas de `ventas/models.py`. Eso que se borró eran las reglas
del negocio viviendo como métodos de modelo Django:

| Método eliminado de `models.py` | Dónde vive hoy |
|---|---|
| `Plan.es_gratuito()` | `domain/logic.py` → `ReglasPlan.es_gratuito` |
| `Plan.incluye_mercado()` | `domain/logic.py` → `ReglasPlan.incluye_mercado` |
| `Evento.ha_finalizado()` | `domain/logic.py` → `ReglasEvento.ha_finalizado` |
| `Suscripcion.esta_vigente()` | `domain/acceso.py` → `AccesoMercado.puede_ver` |
| `Mercado.prediccion_vigente()` | `domain/acceso.py` → `AccesoMercado.prediccion_vigente` |
| `Prediccion.mas_probable()` | `domain/modelo.py` → `MotorPronostico.mas_probable` |

Cuatro cosas nos estaban doliendo:

**a) No se podía probar una regla sin base de datos.** Para verificar que un plan
gratuito no genera cobro, o que el IVA se calcula con redondeo correcto, había que
instanciar un modelo Django, y eso arrastra ORM, migraciones y base de datos de prueba.
La regla no era comprobable por sí sola. Hoy `domain/logic.py` y `domain/modelo.py` no
importan nada de Django: solo `decimal`. Son funciones puras sobre datos.

**b) La misma consulta se iba a escribir dos veces.** Antes del refactor,
`CatalogoView` hacía el ORM directamente en la vista:

```python
# ventas/views.py, antes de 51038a2
'eventos': Evento.objects.select_related('local', 'visitante', 'competicion'),
```

Cuando apareció `EventoListAPIView`, ese `select_related` tenía que existir también en
la API. Dos lugares para el mismo `JOIN`, dos lugares para olvidar una tabla. Hoy hay
uno solo: `CatalogoService.listar()` en `ventas/services.py:90`, llamado desde
`ventas/views.py:12` (HTML, a través de `CatalogoService.portada`) y desde
`ventas/api/views.py:14` (JSON).

**c) "El evento no existe" no tenía una sola respuesta.** La vista web dejaba reventar
el `Evento.DoesNotExist` de Django. La API necesitaba un 404 en JSON. Si cada capa
atrapa la excepción del ORM por su cuenta, el significado de negocio queda repartido.
Hoy `CompraService._evento` (`ventas/services.py:37`) traduce una única vez el
`DoesNotExist` a `EventoNoEncontrado`, y cada capa decide cómo se ve: `Http404` en
`ventas/views.py:25`, `404 JSON` en `ventas/api/views.py:28`.

**d) La decisión de pasarela se iba a repetir en cada vista.** El `if` que elige entre
la pasarela simulada y la real depende de una variable de entorno. Si vive en la vista,
cada vista nueva lo copia. Vive en `infra/factories.py:14`, una sola vez.

Ninguno de estos cuatro problemas es hipotético: los tres primeros aparecen literalmente
en el diff del refactor, y el cuarto se volvió visible en el commit anterior, cuando la
compra empezó a resolverse por dos puertas distintas.

---

## 2. Criterio de reparto

La pregunta que usamos para ubicar un archivo es siempre la misma:
**¿qué tiene que cambiar para que este código cambie?**

| Carpeta | Cambia cuando cambia... | Contenido |
|---|---|---|
| `domain/` | la regla de negocio | `logic.py`, `modelo.py`, `acceso.py`, `builders.py`, `interfaces.py`, `exceptions.py` |
| `infra/` | el proveedor externo o el entorno | `factories.py`, `gateways.py` |
| `api/` | el contrato HTTP/JSON | `views.py`, `serializers.py` |
| `services.py` | la coreografía del caso de uso | `CompraService`, `CatalogoService`, `PrediccionService` |
| `models.py` | el esquema de la base de datos | tablas, campos, `__str__` |
| `views.py` | la interfaz web | tres CBV delgadas |

En la práctica esto se traduce en cuatro reglas operativas:

1. **`domain/` decide, no dibuja ni transporta.** No sabe qué es un `request`, un
   `status code` ni una plantilla. `interfaces.py` define `PasarelaPago` como clase
   abstracta y su docstring lo dice explícito: *"DIP: el dominio depende de esta
   abstracción, no de un banco concreto."*
2. **`infra/` es lo que se puede reemplazar sin que el negocio se entere.**
   `gateways.py` implementa dos veces la misma abstracción: `MockPasarela` imprime en
   consola, `PasarelaPronostix` evalúa riesgo, autoriza, captura y deja rastro de
   auditoría. `factories.py` elige entre ambas leyendo `ENV_TYPE`.
3. **`api/` traduce, no calcula.** `ventas/api/views.py` tiene 41 líneas y ni una sola
   regla: valida forma con un serializer, delega en el servicio y mapea excepciones de
   dominio a códigos HTTP.
4. **`models.py` solo persiste.** Después del refactor quedan campos, `__str__` y dos
   mutadores de estado (`Orden.confirmar_pago`, `Transaccion.aprobar/rechazar`), que son
   transiciones de persistencia, no cálculo de negocio.

### Un límite que reconocemos

`domain/builders.py` y `domain/acceso.py` sí tocan el ORM: el Builder hace
`Orden.objects.create(...)` y `AccesoMercado.puede_ver` consulta `LineaOrden` y
`Suscripcion`. No son dominio puro en sentido estricto.

Fue una decisión consciente y no un descuido. Aislar el dominio del ORM por completo
exige un patrón Repository y entidades propias mapeadas a mano contra los modelos
Django, es decir duplicar cada clase. Para el tamaño actual del proyecto ese costo no se
paga solo. La regla que sí sostenemos es más modesta y verificable: **el dominio decide
qué es válido; las capas de arriba no deciden nada.** El día que el dominio necesite
correr sin Django, el punto de corte ya está identificado.

---

## 3. Cómo demostramos que la separación es real

Una estructura de carpetas puede ser puro decorado. Estas son las cinco pruebas de que
en Pronostix no lo es, cada una falsable.

**a) El mismo caso de uso sale por dos puertas sin duplicar una línea de lógica.**
`ComprarPaseView.post` (HTML) y `ComprarPaseAPIView.post` (JSON) llaman ambos a
`CompraService`. Si la lógica de compra estuviera en la vista, existiría dos veces.
Verificado por `test_post_crea_orden_pagada` (web) y `test_post_crea_orden_201` (API):
dos caminos distintos, el mismo efecto sobre la orden.

**b) Cambiar de pasarela no toca dominio ni vistas.** Solo cambia una variable de
entorno. Verificado por `test_mock_usa_consola` y `test_real_usa_pasarela_propia`, que
comprueban que `PasarelaFactory` devuelve la implementación correcta según `ENV_TYPE`.

**c) Las reglas se prueban sin HTTP.** `test_rechaza_plan_gratuito`,
`test_rechaza_evento_finalizado`, `test_rechaza_datos_incompletos` y
`test_build_valida_y_calcula_total_con_iva` no levantan cliente HTTP ni construyen un
`request`. Si esas reglas siguieran en la vista, cada prueba necesitaría una petición
completa. Que no la necesiten es la evidencia de que la regla se fue de la vista.

**d) El servicio coordina y no calcula.** `test_orquesta_builder_y_pasarela` verifica
que `CompraService` arma la orden con el Builder y cobra con la pasarela, sin hacer
aritmética propia. El IVA lo calcula `CalculadorImpuestos`, no el servicio.

Comprobación adicional que cualquiera puede correr sobre el repositorio:
`ventas/views.py` no importa `models` y no contiene ninguna llamada al ORM.

**e) Una funcionalidad nueva entra por el dominio, no por la vista.** Mostrar "Pase
activo" en el catálogo, en el detalle y en la pantalla de compra se hizo agregando
`tiene_pase` y `eventos_con_pase` a `domain/acceso.py` y exponiéndolos desde los
servicios. Las vistas no cambiaron de tamaño y siguen sin tocar el ORM. Verificado por
`test_con_pase_muestra_pase_activo`, `test_sin_pase_ofrece_comprar` y
`test_con_pase_no_ofrece_pagar_otra_vez`.

---

## 4. Alternativas evaluadas y descartadas

**Django clásico con fat models.** Es la recomendación habitual del ecosistema: la
lógica vive en el modelo, las vistas quedan delgadas. Se descartó por dos costos
concretos. Primero, mantiene el acoplamiento que nos estaba doliendo: toda prueba de
regla arrastra base de datos. Segundo, no tiene dónde poner un `OrdenBuilder` ni una
`PasarelaFactory` sin inflar `models.py` o dejar el `if ENV_TYPE` en la vista.
El costo de la alternativa se puede medir: son las 49 líneas que el commit `51038a2`
tuvo que sacar de `models.py`.

**Una app Django por contexto** (`ventas`, `pagos`, `predicciones`). Habría dado
fronteras más duras que las carpetas. Se descartó por prematuro: el dominio completo
son hoy 1256 líneas de Python, y separarlo en apps obliga a claves foráneas cruzadas y
migraciones interdependientes desde el primer día. Queda anotado como el siguiente paso
natural si el dominio crece, porque la partición ya está insinuada por `domain/logic`,
`domain/acceso` y `domain/modelo`.

**Hexagonal estricta con Repository y entidades puras.** Habría hecho el dominio
independiente de Django por completo. Se descartó por el costo de mapeo manual descrito
arriba. De ese enfoque tomamos exactamente una pieza, `domain/interfaces.PasarelaPago`,
porque ahí el beneficio sí se cobra el mismo día: hay dos implementaciones reales
conviviendo y probadas.

---

## 5. Mapa de afirmación a evidencia

| Afirmación de esta página | Prueba que la respalda |
|---|---|
| El Builder valida antes de persistir | `test_rechaza_evento_finalizado` |
| El Builder aplica reglas de negocio, no solo formato | `test_rechaza_plan_gratuito` |
| El Builder no arma órdenes incompletas | `test_rechaza_datos_incompletos` |
| El cálculo de IVA vive en el dominio y es correcto | `test_build_valida_y_calcula_total_con_iva` |
| La elección de pasarela está centralizada en `infra/` | `test_mock_usa_consola`, `test_real_usa_pasarela_propia` |
| El servicio orquesta y no calcula | `test_orquesta_builder_y_pasarela` |
| El derecho de uso vive en `domain/acceso.py`, no en la vista | `test_premium_bloqueado_sin_pase`, `test_premium_se_abre_con_pase_pagado`, `test_premium_se_abre_con_plan_vigente`, `test_moneyline_free_siempre_visible` |
| El motor de pronóstico es coherente y aislado | `test_futbol_moneyline_suma_uno` |
| La capa web es delgada y usa los mismos servicios | `test_get_muestra_formulario`, `test_post_crea_orden_pagada`, `test_get_muestra_mercados` |
| El IVA que ve el usuario lo calcula el dominio, no la plantilla | `test_get_muestra_iva_y_total_antes_de_pagar` |
| El derecho de uso se reutiliza en todas las pantallas | `test_con_pase_muestra_pase_activo`, `test_sin_pase_ofrece_comprar`, `test_con_pase_no_ofrece_pagar_otra_vez` |
| "El evento no existe" tiene una sola traducción en la web | `test_evento_inexistente_404_con_diseno_propio` |
| El mismo caso de uso responde por HTML y por JSON | `test_post_crea_orden_pagada` + `test_post_crea_orden_201` |
| La API traduce excepciones de dominio a códigos HTTP | `test_post_evento_inexistente_404`, `test_post_evento_finalizado_409`, `test_post_sin_evento_id_400` |

Reproducible con:

```
python manage.py test
Ran 27 tests in 13.648s
OK
```

---

## 6. Qué pasó con esta estructura en el Taller 02

La separación se puso a prueba cuando tocó sacar un módulo del monolito. El motor de
pronósticos salió a Flask casi sin fricción porque `domain/modelo.py` ya no importaba
nada de Django: se copió la lógica a `microservicio_pronosticos/motor.py` y no hubo que
desenredar modelos ni vistas. Los módulos que sí tocan el ORM (`acceso.py`,
`builders.py`, el límite que reconocemos en la sección 2) son justo los que la matriz
de decisión dejó en Django. El detalle está en
[[Migración a Microservicios (Strangler Pattern)]].

---

Ver también: [[Implementación del Patrón Creacional]] · [[Preparación para un API Gateway]]
