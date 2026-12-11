# Detalle completo por código y registro de llamadas

| | |
|---|---|
| **Issue** | #36 |
| **Pull Request** | #37 |
| **Requerimientos** | RF-05, RF-07, RF-09, HU-05 |
| **Responsable** | Camilo Tommasi |
| **Commits** | `3ed8882`, `88224d7`, `749bcff` |

## Objetivo

La consulta por código de barras (TP07) solo traía nombre, marca e imagen. Este Issue la
completa con los datos de RF-07 (categorías, ingredientes, alérgenos, Nutri-Score y NOVA),
informa cada dato faltante (RF-09) y registra cada llamada a Open Food Facts.

## Qué se implementó

| Capa | Archivo | Qué hace |
|---|---|---|
| HttpApi.Host | `OpenFoodFactsProductCatalogClient`, `OpenFoodFactsProductResponse` | Pide los campos a la API v3 y traduce el JSON al DTO interno. Prefiere los ingredientes en español |
| Application | `ExternalCatalogLookup`, `ExternalCatalogGateway` | Llama al cliente, convierte las fallas en estados, normaliza los datos y registra la llamada |
| Application | `ExternalProductLookupAppService` | Autoriza (`[Authorize]`), usa el gateway y arma el DTO con `MissingFields` |
| Contracts | `ExternalProductLookupResultDto` | Resultado propio de la API (no es el JSON del proveedor) |

## Decisiones y por qué

- **Criterio de alérgenos.** Lista con etiquetas: se informa. Lista vacía y el producto
  tiene ingredientes: lista vacía, es decir "no se detectaron alérgenos". Lista vacía sin
  ingredientes, o ausente: `null`, es decir "no informado". Open Food Facts calcula los
  alérgenos a partir de los ingredientes, por eso sin ingredientes no se puede afirmar nada.
- **La validación vive en el gateway** (Nutri-Score solo de la a a la e, NOVA solo de 1 a 4;
  lo demás queda en `null`). Así se puede probar con mocks, sin Internet. El cliente HTTP
  solo traduce el formato del proveedor.
- **El gateway está en Application y no en el Host**, porque mide, decide estados y
  normaliza: eso es lógica de la aplicación.
- **Si el registro de la llamada falla, la consulta igual responde.** El registro no puede
  tumbar una consulta del usuario.
- **Duración** medida con `DateTime.UtcNow` antes y después de la llamada.
- Los métodos del gateway son `virtual` para poder simularlo en las pruebas de otras funcionalidades.

## Cómo se probó

- **Pruebas unitarias con mocks** (`ExternalCatalogGateway_Tests`,
  `ExternalProductLookupAppService_Tests`): producto completo, cada campo faltante,
  Nutri-Score y NOVA inválidos, alérgenos con y sin ingredientes, una llamada registrada por
  estado y consulta que responde aunque falle el registro. La suite pasó de 180 a **211
  pruebas en verde**.
- **Prueba manual en Swagger:**

| Condición | Resultado |
|---|---|
| `3017620422003` (Nutella) | 200, `Found`, con los datos de RF-07 |
| `0000000000000` | 200, `NotFound`, sin datos |
| `abc` | Rechazado por el patrón del DTO (8 a 14 dígitos); no se llama al proveedor |
| Sin sesión | 401 |
| Cada consulta | Línea de log `Llamada externa BarcodeLookup: Success en 256 ms` |

Las capturas están en la sección Evidencia del PR #37.

## Limitaciones conocidas

- Las métricas se escriben en el log. Guardarlas en base de datos se hizo después, en #35.