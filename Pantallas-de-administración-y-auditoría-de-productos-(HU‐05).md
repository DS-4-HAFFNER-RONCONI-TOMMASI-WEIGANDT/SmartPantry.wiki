# Pantallas de administración y auditoría de productos (HU-05)

El administrador consulta, desde el menú Administración, las métricas de la integración con Open Food Facts y los productos internos con su auditoría. Las dos pantallas son solo de lectura. Implementado en #65 (PR #66).

## Dónde está
- **Frontend:** `angular/src/app/admin/integration-metrics` (**Métricas de integración**, `/admin/metrics`) y `angular/src/app/admin/products` (**Productos internos**, `/admin/products`).
- **Menú y rutas:** `route.provider.ts` y `app.routes.ts`.
- **Backend:** sin cambios. Usa `IntegrationMetricsAppService` y `ProductAppService`, que ya existían.
- Sin migración y sin cambios de contrato.

## Endpoints que usa
| Pantalla | Endpoint | Permiso |
|---|---|---|
| Métricas de integración | `GET /api/app/integration-metrics/summary` | `TP04.IntegrationMetrics` |
| Productos internos | `GET /api/app/product` | Cualquier usuario autenticado (catálogo compartido) |

**Seguridad:** cada entrada del menú tiene `requiredPolicy` (`TP04.IntegrationMetrics` y `TP04.Products.Manage`), y las rutas usan `authGuard` + `permissionGuard`, que toma el permiso de la entrada del menú. Ocultar el menú no es seguridad: el backend responde 403 a un usuario sin el permiso. Editar y borrar productos siguen protegidos con `TP04.Products.Manage`.

## Pantallas
- **Métricas de integración:** total de llamadas y, por operación (código de barras y texto), éxitos, no encontrados, límite de solicitudes, no disponibles y duración promedio. Período: últimos 7 (por defecto), 30 o 90 días. El detalle del registro está en [Métricas de la integración externa (HU-05)](Métricas-de-la-integración-externa-(HU‐05)).
- **Productos internos:** lista paginada de los productos guardados, con sus datos externos, "No disponible" para lo que falta (RF-09) y las fechas "Creado" y "Última modificación". Se puede ordenar por esas fechas. No permite editar ni borrar.
- Las dos tienen estados de carga, error con "Reintentar", vacío y resultados. Textos en es y en.

## Decisiones
- **Rango fijo de 7, 30 o 90 días** en lugar de dos calendarios: siempre respeta el máximo de 90 días del servidor y evita conversiones de zona horaria. La pantalla manda "desde" y "hasta" calculados en el mismo instante; si mandara solo "desde", el servidor completaría "hasta" unos milisegundos después y el rango de 90 días se pasaría del máximo (400).
- **Auditoría con los campos de ABP:** la especificación pide que el administrador consulte "auditoría y productos internos". `Product` hereda de `AuditedAggregateRoot` y ABP completa solo `CreationTime` y `LastModificationTime`, así que no hizo falta cambiar el backend ni la base.
- **Solo fechas, sin usuario:** `ProductDto` trae el Id (`CreatorId`, `LastModifierId`) y no el nombre; mostrarlo requería un método nuevo en el backend.
- **Sin el módulo de registros de auditoría de ABP** (`IAuditLogRepository`): no forma parte del material de la materia y supera lo que se necesita.
- **Orden en el servidor:** se manda en `sorting`, porque ordenar en Angular solo acomodaría la página visible.
- **Tarjetas en vez de tabla:** la pantalla de productos es usable a 375 px.

## Cómo se prueba
- Frontend: carga, error, vacío, cambio de período y orden (`integration-metrics.component.spec.ts`, `admin-products.component.spec.ts`).
- Seguridad: las pruebas de `IntegrationMetricsAuthorization_Tests` (403 para un usuario común) siguen valiendo, porque la pantalla usa el mismo endpoint.
- Manual: con admin, abrir las dos pantallas; editar un producto por API (`PUT /api/app/product/{id}`) y ordenar por "Modificados más recientemente": aparece primero. Con un usuario común, las entradas no aparecen y `/admin/metrics` muestra 403.

## Límites conocidos
- Se ve solo la última modificación, no el historial de cambios.
- Un producto borrado no deja rastro en la pantalla, porque el borrado es físico.
