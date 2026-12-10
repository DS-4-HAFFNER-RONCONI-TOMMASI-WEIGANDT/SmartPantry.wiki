Implementado en #65 (PR #66).

**Qué ve el administrador.** Dos pantallas en el menú Administración, solo de lectura:
- **Métricas de integración** (`/admin/metrics`): llamadas a Open Food Facts por operación (código de barras y texto), con total, encontrados, no encontrados, límite de solicitudes, proveedor no disponible y duración promedio. Usa el resumen de [Métricas de la integración externa (HU-05)](Métricas-de-la-integración-externa-(HU‐05)).
- **Productos internos** (`/admin/products`): lista paginada de los productos guardados, con sus datos externos y "No disponible" para lo que falta (RF-09). No permite editar ni borrar.

**Permisos.** Cada entrada del menú tiene `requiredPolicy` (`TP04.IntegrationMetrics` y `TP04.Products.Manage`), y las rutas usan `authGuard` + `permissionGuard`, que toma el permiso de la entrada del menú. Ocultar el menú no es seguridad: el backend responde 403 a un usuario sin el permiso. El listado de productos sigue disponible por API para cualquier usuario autenticado (catálogo compartido); editar y borrar siguen protegidos con `TP04.Products.Manage`.

**Rango de las métricas.** Se elige entre opciones fijas: últimos 7 (por defecto), 30 o 90 días, en lugar de dos calendarios "Desde/Hasta". Así siempre se respeta el máximo de 90 días del servidor y se evitan conversiones de zona horaria. La pantalla manda "desde" y "hasta" calculados en el mismo instante; si mandara solo "desde", el servidor completaría "hasta" unos milisegundos después, el rango de 90 días se pasaría del máximo y respondería 400.

**Auditoría de productos internos.** La especificación dice que el administrador "consulta métricas de integración, auditoría y productos internos". Como auditoría se usan los campos que ABP ya guarda en cada entidad: `Product` hereda de `AuditedAggregateRoot` y ABP completa solo `CreationTime` y `LastModificationTime` (los configura `ConfigureByConvention()`). Cada producto muestra "Creado" y "Última modificación", y la lista se puede ordenar por esas fechas. El orden se manda al servidor en `sorting`, porque ordenar en Angular solo acomodaría la página visible.

**Por qué así**
- Los datos ya existían: no hizo falta cambiar el backend, los contratos ni la base.
- Se muestran solo las fechas: `ProductDto` trae el Id del usuario (`CreatorId`, `LastModifierId`) y no su nombre, y resolverlo requería un método nuevo en el backend.
- No se usa el módulo de registros de auditoría de ABP (`IAuditLogRepository`): no forma parte del material de la materia y supera lo que se necesita.

**Limitaciones**
- Se ve solo la última modificación, no el historial de cambios.
- Un producto borrado no deja rastro en la pantalla, porque el borrado es físico.

**Diseño.** Los productos se muestran como tarjetas y no como tabla, para que la pantalla sea usable a 375 px. Las dos pantallas tienen los estados de carga, error con "Reintentar", vacío y resultados.

**Cómo verificarlo.** Con admin, abrir Administración → Métricas de integración y Productos internos; editar un producto por API (`PUT /api/app/product/{id}`) y ordenar por "Modificados más recientemente": aparece primero. Con un usuario común, las entradas no aparecen y `GET /api/app/integration-metrics/summary` responde 403. Las pruebas están en `integration-metrics.component.spec.ts` y `admin-products.component.spec.ts`.