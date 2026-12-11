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
| Anónimo en la consulta externa por código de barras | Rechazado, sin llamar al proveedor |
| Usuario común: consultar por código de barras | Permitido |
| Anónimo o usuario común: listar usuarios (RF-04) | Rechazado |
| Admin con el permiso de usuarios: listar usuarios (RF-04) | Permitido |

## Administración de usuarios (RF-04)

Implementado en #67. Se usan las pantallas y el servicio de Identity de ABP, que ya permiten listar usuarios, cambiar roles y deshabilitar cuentas. No se escribió código propio para no repetir lo que el framework resuelve.

- **Automático:** `IdentityUserAuthorization_Tests` comprueba que solo el administrador obtiene la lista de usuarios.
- **Manual:** una cuenta deshabilitada no puede iniciar sesión. Un usuario común no ve el menú Administración y recibe 403 en `GET /api/identity/users`.

## Cobertura de pruebas

La guía pide 70 % de líneas con pruebas unitarias. Medición del #67:

| Medición | Cobertura | Líneas cubiertas / válidas |
|---|---|---|
| Unitarias | 76,3 % | 1039 / 1362 |
| Total (unitarias + integración) | 96,8 % | 1318 / 1362 |

**Qué se cuenta**
- **Unitarias:** `TP04.Domain.Tests` y `TP04.Application.Tests`. No usan base de datos: los repositorios se simulan con NSubstitute.
- **Integración:** `TP04.EntityFrameworkCore.Tests`, con SQLite. Suman solo al total.

**Qué se mide.** El código propio de `TP04.Domain` y `TP04.Application`. `CodeCoverage.runsettings` excluye DTOs, migraciones, código generado, configuración y arranque, y Books/Authors, que son el ejemplo de la plantilla de ABP.

**Qué se prueba solo con integración y por qué**
- **`IntegrationMetricsAppService`:** casi toda su lógica es una consulta que agrupa, cuenta y promedia. Lo importante es que Entity Framework la traduzca bien a SQL, y eso un mock no lo comprueba. Además, la consulta devuelve un tipo anónimo, difícil de simular.
- **Listado de `PantryItemAppService`:** une ítems con productos, ordena y pagina en la base, también con un tipo anónimo. El resto de las operaciones sí tiene pruebas unitarias.
- **`ProductAppService`, `UserPreferenceAppService` y `PantryWarningAppService`:** ya tenían pruebas con SQLite. No se repitieron como unitarias porque se había superado el 70 %.

**Limitación.** `ExpirationWarningWorker` no tiene cobertura porque está desactivado en las pruebas. La regla que ejecuta está en `ExpirationWarningManager`, que sí está probada.
