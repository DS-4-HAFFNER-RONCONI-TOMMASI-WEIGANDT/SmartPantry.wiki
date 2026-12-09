## Vencimientos y advertencias en Mi despensa (RF-13, RF-15, HU-04)

Mi despensa muestra qué ítems están por vencer o vencidos y las advertencias de vencimiento activas del usuario. El estado de cada ítem se calcula al consultar; las advertencias del panel son las que ya generó el worker.

## Dónde está

- **Dominio:** `PantryItem.GetExpirationState(today, thresholdDays)`.
- **Aplicación:** `PantryItemAppService` (agrega `ExpirationState` a `PantryItemDto`) y `PantryWarningAppService` (`IPantryWarningAppService`).
- **Frontend:** pantalla Mi despensa (insignias y panel de advertencias).
- Sin migración y sin cambios en el worker ni en `ExpirationWarningManager`.

## Estado de vencimiento de un ítem

Usa la misma regla que el worker: el umbral sale de `ExpirationWarningOptions` y el día límite está incluido.

| Estado | Cuándo |
| --- | --- |
| `NoDate` | El ítem no tiene fecha de vencimiento |
| `Ok` | Vence después del umbral, o el ítem ya fue consumido |
| `ExpiringSoon` | Vence dentro del umbral (incluye hoy) |
| `Expired` | La fecha ya pasó |

- Los ítems consumidos nunca se marcan, aunque tengan fecha pasada.
- "Hoy" es la fecha de Argentina (`ExpirationCalendar`).
- La insignia ("Por vencer" o "Vencido") se calcula en el momento de consultar.

## Endpoint

| Método | Endpoint | Qué hace |
| --- | --- | --- |
| `GetMyActiveListAsync` | `GET /api/app/pantry-warning/my-active-list` | Devuelve las advertencias activas del usuario actual: nombre del producto, fecha y si está vencido. Máximo 50, las más recientes primero. |

Seguridad: `[Authorize]` (sin sesión responde 401). No recibe un Id de usuario: el dueño sale de `CurrentUser`. Solo incluye ítems que siguen en la despensa.

## Pantalla

- Insignia "Por vencer" o "Vencido" en cada ítem.
- Panel "Advertencias de vencimiento (N)" arriba de la lista. Si no hay advertencias, no se muestra; si falla la carga, se oculta y la lista sigue funcionando.
- El panel se recarga al consumir o eliminar un ítem.
- Textos en es y en.

## Decisiones

- Un ítem consumido con fecha figura como `Ok` y no como `NoDate`: para la interfaz es lo mismo, pero `NoDate` sería falso.
- El panel solo muestra advertencias de ítems activos, así que al consumir un ítem la advertencia desaparece al instante y no a la hora siguiente.
- No se modificó `ExpirationWarningManager`. La regla queda en dos lugares (la consulta del worker, que se traduce a SQL, y `GetExpirationState`); una prueba de consistencia comprueba que coinciden.
- El aviso de "no es consejo médico" no está en este panel: son avisos de fecha. Va junto a las advertencias de preferencias.

## Cómo se prueba

- Dominio: cada estado, incluidos el límite del umbral, vence hoy, venció ayer, sin fecha y consumido (`PantryItemExpirationState_Tests`), y consistencia con lo que crea el worker (`ExpirationWarningManager_Tests`).
- Aplicación: el listado, el alta y el consumo devuelven `ExpirationState`; las advertencias de otro usuario, de un ítem consumido o desactivadas por el worker no aparecen; más de 50 devuelve 50.
- Seguridad: un anónimo es rechazado en `my-active-list`.
- Frontend: insignias, panel, panel oculto, error del panel y recarga al consumir (`pantry.component.spec.ts`).

## Límites conocidos

- Actualización: el panel muestra lo que ya generó el worker, que corre cada 60 minutos. Al editar la fecha de un ítem, la insignia se actualiza en el momento, pero el panel puede tardar hasta 60 minutos en reflejar el cambio y mientras tanto puede mostrar la advertencia anterior. Consumir o eliminar un ítem lo quita del panel de inmediato.