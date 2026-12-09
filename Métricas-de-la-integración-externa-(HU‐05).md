Implementado en #35 (PR #60).

**Qué se guarda.** Cada llamada al catálogo externo (Open Food Facts) se guarda en la tabla `AppExternalApiCallLogs` con cuatro datos: operación (búsqueda por código o por texto), resultado (éxito, no encontrado, límite de solicitudes, no disponible), duración en milisegundos y momento (UTC). No se guarda el usuario, el código ni el texto buscado, ni la respuesta del proveedor (regla de negocio 5). La tabla la crea la migración `AddExternalApiCallLogs`, con un índice por `OccurredAt`.

**Entidad sin auditoría.** `ExternalApiCallLog` hereda de `Entity<Guid>` y no de `AuditedAggregateRoot` como el resto de las entidades. Las clases auditadas de ABP guardan automáticamente `CreatorId`, que sería el usuario que hizo la búsqueda.

**Las métricas nunca rompen la consulta del usuario.** El registro (`ExternalCallRecorder`, que implementa `IExternalCallRecorder`) guarda cada llamada en una unidad de trabajo propia (`requiresNew: true`). Si el guardado falla, se escribe una advertencia en el log, se pierde ese registro y la consulta sigue normalmente. No se usa `autoSave: true` dentro de la unidad de trabajo del usuario porque, si fallara, la entidad quedaría pendiente y la consulta fallaría al terminar. La clase se llamaba `LoggingExternalCallRecorder` y se renombró en la revisión, porque ya no solo escribe en el log.

**Resumen para el administrador.** `GET /api/app/integration-metrics/summary`, protegido con el permiso `TP04.IntegrationMetrics`, que el rol admin recibe al correr DbMigrator. Sin sesión responde 401 y un usuario sin el permiso, 403.
- Rango en UTC, con los dos extremos incluidos. Sin "hasta" se toma el momento actual; sin "desde", los 7 días anteriores.
- Máximo 90 días. "Desde" posterior a "hasta" o un rango mayor a 90 días responde 400 con un mensaje localizado.
- Por operación: total, cantidad por resultado y duración promedio. Las dos operaciones aparecen siempre; si una no tuvo llamadas, su promedio es `null` (no se inventa un 0).
- La agregación se hace en la base (`GROUP BY`): nunca se traen los registros a memoria.
- Se usa `DateTime.UtcNow`, igual que en el resto del proyecto (`ProductManager` y el worker de vencimientos).

**Qué no se registra.** Un error inesperado (por ejemplo, un bug) no se registra como llamada, según lo definido para la consulta por código en #36. Las fallas del proveedor (tiempo agotado, error de red, respuesta inválida, HTTP 429) sí se registran.

**Cómo verificarlo.** Con el Host levantado, hacer una consulta por código (`GET /api/app/external-product-lookup/by-barcode`) y después pedir el resumen con admin: la llamada aparece contada con su resultado. Las pruebas están en `IntegrationMetricsAppService_Tests`, `ExternalCallRecorder_Tests`, `IntegrationMetricsEndToEnd_Tests` y `Security/IntegrationMetricsAuthorization_Tests`.