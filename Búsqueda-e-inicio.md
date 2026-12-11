# Pantalla de búsqueda y página de inicio

| | |
|---|---|
| **Issue** | #57 |
| **Pull Request** | #63 |
| **Requerimientos** | RF-05, RF-06 |
| **Responsable** | Camilo Tommasi |
| **Commits** | `a9b81dc`, `bde3003`, `c9bf3ef`, `455fb55` (más la integración con `main`) |

## Objetivo

Que el usuario busque productos por código o por texto desde una sola pantalla, y que la
aplicación tenga una página de inicio propia de SmartPantry.

## Qué se implementó

- **Pantalla** `/products/search` (con `authGuard`) y entrada de menú "Buscar productos"
  después de Inicio.
- **Un solo campo:** con 8 a 14 dígitos abre el detalle del producto por código (pantalla del
  #38); con cualquier otro texto hace una búsqueda paginada con `ListService`.
- **Busca solo al apretar Buscar o Enter**, nunca con cada tecla, y no llama al servidor con
  texto vacío o de menos de 2 caracteres.
- **Estados:** inicial, carga, error con Reintentar, vacío, resultados, límite de solicitudes
  y no disponible.
- **Cada resultado** muestra imagen (o "Sin imagen"), nombre (o "Nombre no disponible"), marca
  y Nutri-Score; al hacer clic abre el detalle.
- **Página de inicio** propia, con dos accesos (Buscar productos y Mi despensa).
  `AppName` pasa a "SmartPantry" y `Menu:Home` a "Inicio".

## Decisiones y por qué

- **Ajuste en el contrato de la búsqueda por texto (#43) (`a9b81dc`).** Al regenerar los proxies, TypeScript
  rechazaba el DTO de la búsqueda (error TS2430). `ExternalProductTextSearchDto` vuelve a
  declarar `MaxResultCount` para limitarlo de 1 a 50, y el generador de proxies marca como
  opcional (`?`) todo campo sin `[Required]`, mientras que la clase base de ABP en Angular
  lo exige. Se agregó `[Required]` a esa propiedad. No cambia la validación del servidor:
  el valor por defecto sigue siendo 10 y el rango, de 1 a 50. Se resolvió en este Issue
  porque es el que regenera los proxies.
- **Proxies en un commit aparte** (`bde3003`), porque no se editan a mano.
- **Paginado limitado a los primeros 1000 resultados:** Search-a-licious puede informar
  miles y Open Food Facts limita las búsquedas.
- **Orden del menú:** Mi despensa pasa de 2 a 3 para que "Buscar productos" quede segundo.
  Preferencias y Foto de perfil siguen en 4 y 5, sin números repetidos.
- **Se integró `main` antes de abrir el PR** (había cambios de otras funcionalidades en `es.json`,
  `en.json` y `generate-proxy.json`) y se regeneraron los proxies para que incluyan la
  búsqueda junto con los servicios de las demás funcionalidades.

## Cómo se probó

- **Pruebas del componente con el proxy simulado: 22.** Cada estado, código contra texto,
  sin llamadas con texto vacío, corto ni con cada tecla, paginación, una búsqueda nueva
  vuelve a la página 1 y navegación al detalle.
- `yarn build`, `yarn test` y `dotnet build` en verde.
- **Prueba manual en el navegador:**

| Condición | Resultado |
|---|---|
| 13 dígitos | Abre el detalle por código |
| "dulce de leche" | Lista paginada con imagen, nombre, marca y Nutri-Score |
| "a" o vacío | Mensaje de validación, sin llamar al servidor |
| "zzzzqqqq" | "No se encontraron productos" |
| Escribir sin apretar Enter | Sin llamadas al servidor |
| 375 px de ancho | Sin scroll horizontal |

Las capturas están en la sección Evidencia del PR.