# Seguridad y autorización

Cómo se controla el acceso en SmartPantry: qué permisos existen, quién puede hacer qué y cómo se prueba.

## Reglas generales

- Todo servicio de aplicación propio lleva `[Authorize]`: un anónimo es rechazado.
- Las operaciones de administrador exigen un permiso (`[Authorize(TP04Permissions.X)]` o las propiedades `XPolicyName` de `CrudAppService`).
- Ocultar un botón o poner un guard en Angular no es seguridad: el backend siempre controla.

## Permisos de administración

| Permiso | Para qué |
|---|---|
| `TP04.Products.Manage` | Editar y borrar productos internos, y ver la pantalla de productos internos |
| `TP04.IntegrationMetrics` | Ver las métricas de la integración externa (HU-05) |
| `TP04.AuditLogs` | Definido, sin uso por ahora: la auditoría de productos internos (fechas de creación y última modificación) se ve con `Products.Manage` |

Están definidos en `TP04Permissions` y registrados en `TP04PermissionDefinitionProvider`, con su texto en español e inglés. El rol `admin` los recibe al correr DbMigrator.

## Pantallas de administración

Las entradas del menú Administración (Métricas de integración y Productos internos) llevan `requiredPolicy` y sus rutas usan `authGuard` y `permissionGuard`. Eso solo oculta el menú: la seguridad real está en el backend, que responde 401 sin sesión y 403 sin el permiso (por ejemplo, `GET /api/app/integration-metrics/summary` para un usuario común).

## Catálogo de productos compartido

- Cualquier usuario autenticado puede consultar, listar y crear un producto, o guardarlo desde el catálogo externo.
- Editar y borrar requiere `TP04.Products.Manage`, porque un producto puede estar en la despensa de otros usuarios.
- Un producto en uso en alguna despensa no se puede borrar (ver la página de Datos externos).

## Datos privados

Ítems de la despensa (y su nota), preferencias, advertencias y foto de perfil pertenecen a un único usuario (regla de negocio 3):

- El dueño sale siempre de `CurrentUser`: ningún método acepta un `UserId` u `OwnerId` enviado por el cliente.
- Un recurso ajeno o inexistente responde 404 en todas las operaciones, para no revelar si existe.

## Métodos heredados de CrudAppService

`ProductAppService` hereda `GetAsync`, `GetListAsync` y `DeleteAsync` de `CrudAppService`. Cuando el servicio se llama sin pasar por HTTP (por ejemplo, desde una prueba), el interceptor de autorización de ABP no aplica el `[Authorize]` de la clase a esos métodos