# Detalle completo por código y registro de llamadas (RF-05, RF-07, RF-09)

Permite consultar un producto en la API v3 de Open Food Facts a partir de su código de barras, obtener sus datos nutricionales y de composición (RF-07), informar explícitamente qué campos no fueron provistos (RF-09) y registrar cada llamada externa (HU-05).

## Dónde está

- **Contratos:** `ExternalProductLookupResultDto` y `IExternalProductLookupAppService` (`Application.Contracts`), con contratos propios desacoplados del JSON del proveedor.
- **Cliente HTTP:** `OpenFoodFactsProductCatalogClient` y `OpenFoodFactsProductResponse` (`HttpApi.Host`), encargados de consultar la API v3 y traducir la respuesta al DTO interno (priorizando ingredientes en español).
- **Aplicación:** `ExternalCatalogLookup`, `ExternalCatalogGateway` y `ExternalProductLookupAppService` (`Application`).
- **Endpoint:** `GET /api/app/external-product-lookup/by-barcode`.

**Seguridad:** `ExternalProductLookupAppService` exige `[Authorize]`. Si no hay sesión activa responde 401 y ni siquiera consulta al proveedor externo.

## Reglas y criterios

- **Formato del código de barras:** debe tener entre 8 y 14 dígitos numéricos. Si no cumple el patrón, el DTO lo rechaza antes de llamar a Open Food Facts.
- **Estados posibles:** la consulta devuelve siempre un resultado controlado (`Found`, `NotFound`, `RateLimited` o `Unavailable`) junto con `MissingFields` indicando qué propiedades no llegaron.
- **Criterio de alérgenos:**
  - Lista con etiquetas: se informan los alérgenos detectados.
  - Lista vacía cuando el producto tiene ingredientes: se devuelve lista vacía ("no se detectaron alérgenos").
  - Lista vacía sin ingredientes, o propiedad ausente: se devuelve `null` ("no informado"), ya que Open Food Facts infiere los alérgenos a partir de los ingredientes y sin ellos no se puede verificar.
- **Nutri-Score y grupo NOVA:** solo se aceptan letras de la `a` a la `e` y grupos del `1` al `4`; cualquier otro valor (como `"unknown"`) se convierte en `null`.

## Decisiones

- **La validación y normalización viven en `ExternalCatalogGateway` (Application) y no en el Host:** el cliente HTTP solo traduce el formato del proveedor; el gateway concentra la lógica de estados, normalización y medición, lo que permite probar todo con mocks sin depender de Internet.
- **El registro de llamadas no puede interrumpir la consulta:** si falla el guardado de la métrica, el servicio igual devuelve el producto al usuario.
- **Medición de latencia y simulación:** la duración se mide con `DateTime.UtcNow` antes y después de la llamada externa, y los métodos del gateway son `virtual` para poder simularlos en pruebas de otras funcionalidades.

## Cómo se prueba

- **Pruebas unitarias con mocks (`ExternalCatalogGateway_Tests`, `ExternalProductLookupAppService_Tests`):** producto completo, cada campo faltante, Nutri-Score y NOVA inválidos, alérgenos con y sin ingredientes, registro de una llamada por cada estado y respuesta exitosa aunque falle el registro.
- **Prueba manual en Swagger:**
  - `3017620422003` (Nutella): responde 200 con estado `Found` y datos completos de RF-07.
  - `0000000000000`: responde 200 con estado `NotFound` sin inventar datos.
  - `abc`: rechazado por validación del DTO sin llamar al proveedor.
  - Sin sesión: responde 401.

## Limitaciones conocidas

- Inicialmente las métricas de llamadas se escribían únicamente en el log de aplicación; la persistencia en base de datos para consultarlas desde administración se incorporó luego en `ExternalApiCallLog`.