# Búsqueda por texto con Search-a-licious (RF-06, HU-05)

Permite buscar productos de Open Food Facts por texto libre con resultados paginados, controlando el límite de solicitudes, la indisponibilidad del servicio y registrando cada llamada externa.

## Dónde está

- **Contratos:** `ExternalProductTextSearchDto` (texto de 2 a 100 caracteres y tamaño de página de 1 a 50), `ExternalProductSearchResultDto`, `ExternalProductSummaryDto` e `IExternalProductSearchAppService` (`Application.Contracts`).
- **Aplicación:** `ExternalProductSearchAppService` e `IExternalProductSearchClient` (`Application`).
- **Cliente HTTP:** `OpenFoodFactsSearchClient` (`HttpApi.Host`), que envía `POST /search` a Search-a-licious y traduce HTTP 429 a `RateLimited` y errores de red, timeout, 5xx o JSON inválido a `Unavailable`.
- **Endpoint:** `POST /api/app/external-product-search/search`.

**Seguridad:** `ExternalProductSearchAppService` lleva `[Authorize]`; las solicitudes anónimas reciben 401 sin contactar al proveedor.

## Reglas y criterios

- **Paginación:** la página solicitada al proveedor se calcula como `SkipCount / MaxResultCount + 1`.
- **Normalización de resultados:** reutiliza las funciones de normalización de datos externos (Nutri-Score `"unknown"` se convierte a `null` para mostrarse como "No disponible").
- **Registro de llamadas:** cada búsqueda registra una entrada con operación `TextSearch`, estado resultante y duración en milisegundos.

## Decisiones

- **Cliente HTTP separado con su propia configuración (`OpenFoodFacts:SearchBaseUrl`):** Search-a-licious corre en una URL base distinta a la API de productos v3, por lo que se registra con su propio `AddHttpClient`.
- **Separado de `ExternalCatalogGateway`:** para no alterar la firma del constructor del gateway ya utilizado por guardado y despensa, el servicio de búsqueda invoca directamente `IExternalProductSearchClient` y reutiliza las funciones de normalización.
- **Método HTTP `POST`:** ABP publica como `POST` los métodos de servicio cuyo nombre no comienza con `Get` (`SearchAsync`).
- **Adaptación al formato real de Search-a-licious:** al probar contra el servicio real se detectó que `selected_images.front` llega como una lista de `{ rev, imgid, sizes }` sin URL directa y que `brands` incluye prefijo de idioma (`xx:ferrero`). `OpenFoodFactsSearchClient` construye la URL de imagen de 400 px a partir del código de barras y el `imgid` (según la especificación de Open Food Facts, tanto para códigos de 8 como de 13 dígitos) y limpia el prefijo de marca sin alterar los contratos públicos.

## Cómo se prueba

- **Pruebas unitarias con mocks (`ExternalProductSearchAppService_Tests`):** búsqueda con resultados, sin resultados, límite de solicitudes, servicio no disponible, cálculo de página, tope de 50 resultados, validación de longitud de texto y registro de la llamada.
- **Pruebas de seguridad (`ExternalProductSearchAuthorization_Tests` y `AppServiceAuthorization_Tests`):** verificación de rechazo a usuarios anónimos (401).
- **Prueba manual en Swagger contra Search-a-licious:**
  - `nutella` (página 1 y `skipCount` 10): responde 200 con `Found` y páginas distintas.
  - Texto `"a"` o `maxResultCount` 100: responde 400 por validación del DTO.
  - Sin sesión: responde 401.

## Limitaciones conocidas

- Los escenarios sin resultados, límite de solicitudes (429) y caída del proveedor se verifican mediante pruebas unitarias con mocks, ya que no se fuerzan contra el servicio público en producción.