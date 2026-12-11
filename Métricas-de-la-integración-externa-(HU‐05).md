# Métricas de la integración externa (HU-05)

Cada llamada a Open Food Facts queda registrada con su operación, resultado y duración, sin datos del usuario. El administrador consulta un resumen por período para saber cómo se comporta la integración. Implementado en #35 (PR #60).

## Dónde está
- **Dominio:** entidad `ExternalApiCallLog` (hereda de `Entity<Guid>`, sin auditoría).
- **Base de datos:** migración `AddExternalApiCallLogs`, tabla `AppExternalApiCallLogs` con índice por `OccurredAt`.
- **Aplicación:** `ExternalCallRecorder` (`IExternalCallRecorder`), que registra cada llamada, e `IntegrationMetricsAppService` (`IIntegrationMetricsAppService`), que arma el resumen.
- **Permiso:** `TP04.IntegrationMetrics`, que el rol admin recibe al correr DbMigrator.
- **Frontend:** pantalla **Métricas de integración** (ver [Pantallas de administración y auditoría de productos (HU-05)](Pantallas-de-administración-y-auditoría-de-productos-(HU‐05))).

## Qué se guarda
| Dato | Valores |
|---|---|
| Operación | Consulta por código de barras o búsqueda por texto |
| Resultado | Éxito, no encontrado, límite de solicitudes, no disponible |
| Duración | Milisegundos |
| Momento | `OccurredAt`, en UTC |

No se guarda el usuario, el código ni el texto buscado, ni la respuesta del proveedor (regla de negocio 5).

## Endpoint
| Método | Endpoint | Qué hace |
|---|---|---|
| `GetSummaryAsync` | `GET /api/app/integration-metrics/summary` | Devuelve, para el rango pedido, el total de llamadas y, por operación, el total, la cantidad por resultado y la duración promedio. |

**Seguridad:** `[Authorize(TP04Permissions.IntegrationMetrics.Default)]`. Sin sesión responde 401 y un usuario sin el permiso, 403.

## Reglas y validaciones
- El rango es en UTC, con los dos extremos incluidos. Sin "hasta" se toma el momento actual; sin "desde", los 7 días anteriores.
- Máximo 90 días. "Desde" posterior a "hasta" o un rango mayor a 90 días responde 400 con un mensaje localizado.
- Las dos operaciones aparecen siempre. Si una no tuvo llamadas, su promedio es `null` (no se inventa un 0).
- La agregación se hace en la base (`GROUP BY`): nunca se traen los registros a memoria.

## Decisiones
- **Entidad sin auditoría:** las clases auditadas de ABP guardan solas `CreatorId`, que sería el usuario que hizo la búsqueda.
- **Las métricas nunca rompen la consulta del usuario:** `ExternalCallRecorder` guarda cada llamada en una unidad de trabajo propia (`requiresNew: true`). Si el guardado falla, se escribe una advertencia en el log, se pierde ese registro y la consulta sigue. No se usa `autoSave: true` dentro de la unidad de trabajo del usuario porque, si fallara, la consulta fallaría al terminar.
- **Qué no se registra:** un error inesperado (por ejemplo, un bug) no cuenta como llamada, igual que en la consulta por código (#36). Las fallas del proveedor (tiempo agotado, error de red, respuesta inválida, HTTP 429) sí se registran.
- Se usa `DateTime.UtcNow`, igual que en el resto del proyecto.
- La clase se llamaba `LoggingExternalCallRecorder` y se renombró en la revisión, porque ya no solo escribe en el log.

## Cómo se prueba
- Dominio: creación y validaciones de `ExternalApiCallLog` (`ExternalApiCallLog_Tests`).
- Aplicación: registro y tolerancia a fallas (`ExternalCallRecorder_Tests`, `ExternalCallRecorderIntegration_Tests`), resumen, rangos y validaciones (`IntegrationMetricsAppService_Tests`) y de punta a punta, de la consulta al resumen (`IntegrationMetricsEndToEnd_Tests`), también contra SQLite.
- Seguridad: anónimo 401, usuario común 403 y admin con acceso (`IntegrationMetricsAuthorization_Tests`).
- Manual: con el Host levantado, hacer una consulta por código y pedir el resumen con admin: la llamada aparece contada con su resultado.

## Límites conocidos
- Los registros no se borran: la tabla crece con cada llamada. Para el volumen del TP no es un problema, y el índice por `OccurredAt` mantiene rápida la consulta.
