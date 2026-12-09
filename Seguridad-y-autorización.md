# Seguridad y autorización

Cómo se controla el acceso en SmartPantry: qué permisos existen, quién puede hacer qué y cómo se prueba.

## Reglas generales

- Todo servicio de aplicación propio lleva `[Authorize]`: un anónimo es rechazado.
- Las operaciones de administrador exigen un permiso (`[Authorize(TP04Permissions.X)]` o las propiedades `XPolicyName` de `CrudAppService`).
- Ocultar un botón o poner un guard en Angular no es seguridad: el backend siempre controla.

## Permisos de administración

| Permiso | Para qué |
|---|---|
| `TP04.Products.Manage` | Editar y borrar productos internos |
| `TP04.IntegrationMetrics` | Ver las métricas de la integración externa (HU-05) |
| `TP04.AuditLogs` | Ver la auditoría |

Están definidos en `TP04Permissions` y registrados en `TP04PermissionDefinitionProvider`, con su texto en español e inglés. El rol `admin` los recibe al correr DbMigrator.

## Catálogo de productos compartido

- Cualquier usuario autenticado puede consultar, listar y crear un producto, o guardarlo desde el catálogo externo.
- Editar y borrar requiere `TP04.Products.Manage`, porque un producto puede estar en la despensa de otros usuarios.
- Un producto en uso en alguna despensa no se puede borrar (ver la página de Datos externos).

## Datos privados

Ítems de la despensa, preferencias, advertencias y foto de perfil pertenecen a un único usuario (regla de negocio 3):

- El dueño sale siempre de `CurrentUser`: ningún método acepta un `UserId` u `OwnerId` enviado por el cliente.
- Un recurso ajeno o inexistente responde 404 en todas las operaciones, para no revelar si existe.

## Métodos heredados de CrudAppService

`ProductAppService` hereda `GetAsync`, `GetListAsync` y `DeleteAsync` de `CrudAppService`. Cuando el servicio se llama sin pasar por HTTP (por ejemplo, desde una prueba), el interceptor de autorización de ABP no aplica el `[Authorize]` de la clase a esos métodos heredados, porque se declaran en la clase base. Por HTTP sí estaban protegidos, por eso el problema no se veía.

Decisión: se sobrescriben los tres métodos llamando a `base`, y `UpdatePolicyName` y `DeletePolicyName` usan `TP04.Products.Manage`. En `DeleteAsync` se exige primero el permiso y después se comprueba si el producto está en uso, para que un usuario sin permiso reciba 403 y no pueda averiguar si el producto está en una despensa.

## Respuesta de la API sin sesión

Las rutas bajo `/api` responden 401 si no hay sesión y 403 si falta permiso, en lugar de redirigir a la página de login. Para el resto de las rutas (páginas de login y cuenta de ABP), la redirección es la normal.

## Cómo se prueba

La suite normal usa `AlwaysAllowAuthorizationService`, así que no comprueba `[Authorize]` ni permisos. Por eso existe una suite aparte, en `EntityFrameworkCore/Security`:

- `SecurityTestModule` restaura la autorización real de ABP.
- `SecurityTestPrincipals` ofrece los usuarios de prueba `Anonymous()`, `User()` y `Admin()`.

| Condición | Resultado esperado |
|---|---|
| Anónimo en cualquier método de `ProductAppService` | Rechazado (`AbpAuthorizationException`) |
| Anónimo en `PantryItemAppService.GetListAsync` | Rechazado |
| Anónimo en preferencias, búsqueda por texto y guardar desde el externo | Rechazado |
| Usuario común: crear, consultar y listar productos | Permitido |
| Usuario común: editar o borrar un producto | Rechazado |
| Usuario común sin permiso: borrar un producto en uso | Rechazado por permiso, no por "en uso" |
| Admin con `Products.Manage`: editar y borrar | Permitido |
| Usuario común: listar su despensa | Permitido |