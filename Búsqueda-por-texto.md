# Búsqueda por texto con Search-a-licious

| | |
|---|---|
| **Issue** | #43 |
| **Pull Request** | #50 |
| **Requerimientos** | RF-06, HU-05 |
| **Responsable** | Camilo Tommasi |
| **Commits** | `f2b8d83`, `8d4a630`, `50aa6a4`, `8059c82`, `22e9711` |

## Objetivo

Permitir buscar productos de Open Food Facts por texto, con resultados paginados, manejando
el límite de solicitudes y la falta de servicio, y registrando cada llamada.

## Qué se implementó

| Capa | Archivo | Qué hace |
|---|---|---|
| Contracts | `ExternalProductTextSearchDto` | Texto de 2 a 100 caracteres y página de 1 a 50 resultados |
| Contracts | `ExternalProductSearchResultDto`, `ExternalProductSummaryDto`, `IExternalProductSearchAppService` | Resultado propio de la API |
| Application | `ExternalProductSearchAppService` | `[Authorize]`; calcula la página, convierte fallas en estados, normaliza y registra la llamada (`TextSearch`) |
| Application | `IExternalProductSearchClient` | Interfaz propia hacia el buscador |
| HttpApi.Host | `OpenFoodFactsSearchClient` | `POST /search` a Search-a-licious; 429 pasa a `RateLimited`; timeout, red, 5xx o JSON inválido pasan a `Unavailable` |

El endpoint es `POST /api/app/external-product-search/search`. La página se calcula como
`SkipCount / MaxResultCount + 1`.

## Decisiones y por qué

- **Cliente propio con su `AddHttpClient`** y la opción `OpenFoodFacts:SearchBaseUrl`,
  porque el buscador es otro servicio (otra URL base) y no la API de productos.
- **La búsqueda no se agregó al `ExternalCatalogGateway`**, para no cambiar su constructor,
  que ya usan el guardado y la despensa. Se reutilizan sus funciones de normalización.
- **El endpoint es `POST`**, porque ABP publica como `POST` los métodos que no empiezan con
  `Get` (`SearchAsync`).
- **Hallazgo en la prueba manual contra el servicio real.** La guía suponía una forma de
  respuesta que Search-a-licious no devuelve hoy:
  - `selected_images.front` llega como una lista de `{rev, imgid, sizes}` **sin dirección**,
    y por eso todas las imágenes salían en `null`.
  - `brands` llega como etiquetas con prefijo de idioma (`xx:ferrero`).
  - **Solución, solo en `OpenFoodFactsSearchClient`:** la dirección de la imagen se arma con
    el código de barras y el `imgid` (versión de 400 px, según la documentación oficial de
    Open Food Facts) y se quita el prefijo de la marca. El AppService y los contratos no
    cambiaron. Se verificó en el navegador que las direcciones armadas abren la imagen, tanto
    para códigos de 13 dígitos como de 8. Quedó en un commit aparte (`22e9711`).
- **Nutri-Score `null` en algunos resultados no es un error:** el proveedor informa
  `"unknown"` y el AppService lo convierte en `null`, que la pantalla muestra como "No
  disponible".

## Cómo se probó

- **Pruebas unitarias con mocks:** con resultados, sin resultados, límite de solicitudes,
  no disponible, cálculo de página, tope de 50, validación del texto y registro de la
  llamada. La suite pasó de 211 a **251 pruebas en verde**.
- **Suite de seguridad** (`ExternalProductSearchAuthorization_Tests`): el usuario anónimo
  es rechazado. `AppServiceAuthorization_Tests` incluye el servicio nuevo.
- **Prueba manual en Swagger contra Search-a-licious:**

| Condición | Resultado |
|---|---|
| `nutella`, página 1 | 200, `Found`, `totalCount` 385 y lista de resultados |
| `nutella`, `skipCount` 10 | 200, resultados distintos de la primera página |
| Texto `a` | 400, "El texto de búsqueda debe tener al menos 2 caracteres" |
| `maxResultCount` 100 | 400, "Se pueden pedir entre 1 y 50 resultados por página" |
| Sin sesión | 401 |
| Cada búsqueda | Línea de log `Llamada externa TextSearch: Success en 782 ms` |

Las capturas están en la sección Evidencia del PR #50.

## Limitaciones conocidas

- El caso "sin resultados", el límite de solicitudes y el proveedor caído se verifican con las
  pruebas con mocks; no se forzaron contra el servicio real.