# Datos externos del producto (RF-08)

Esta página documenta cómo se guardan en el catálogo interno los productos que se encuentran en Open Food Facts, y las decisiones de diseño que se tomaron.

## Qué se guarda

Además de código de barras, nombre y marca, cada producto puede guardar estos datos externos (todos opcionales):

| Dato | Cómo se guarda |
|---|---|
| Imagen | URL (`ImageUrl`) |
| Categorías | Texto con valores separados por coma; la API las devuelve como lista |
| Ingredientes | Texto (`IngredientsText`) |
| Alérgenos | Etiquetas canónicas (por ejemplo `en:gluten`) separadas por coma; la API las devuelve como lista |
| Nutri-Score | Letra |
| Grupo NOVA | Número del 1 al 4 |
| Fecha de actualización | `ExternalDataUpdatedAt`: cuándo se tomaron los datos del proveedor |

`Product.UpdateExternalData(...)` valida todos los datos antes de asignar ninguno, y `Product.GetAllergenTags()` devuelve las etiquetas como lista.

## Cómo se guarda un producto (`POST /api/app/product/save-from-external`)

1. El cliente manda **solo el código de barras** (8 a 14 dígitos). Los datos los trae el servidor desde Open Food Facts, así que el usuario no puede inventar datos del producto.
2. El servicio consulta al proveedor a través de `ExternalCatalogGateway`, nunca con el cliente HTTP directamente. Ahí quedan concentradas la medición de la llamada y el manejo de fallas.
3. Según el resultado:
   - `Found`: se guarda o se actualiza el producto y la respuesta trae `product` y `alreadyExisted`.
   - `NotFound`, `RateLimited` o `Unavailable`: la respuesta trae el estado con `product: null` y **no se guarda nada**. Es un resultado controlado (código 200), nunca un error 500.
4. La regla de negocio vive en `ProductManager.SaveFromExternalAsync` (capa de dominio); el servicio de aplicación solo coordina y mapea.

## Decisiones

- **Un código de barras, un producto.** Nunca hay dos registros con el mismo código (regla de negocio 4). Guardar el mismo código dos veces deja un solo registro y devuelve `alreadyExisted: true`. El código se recorta antes de guardar, así que un código con espacios tampoco crea un duplicado. El índice único de la base queda como respaldo.
- **Se guarda con el código que pidió el usuario** (sin espacios), no con el que devuelve el proveedor, porque es el que identifica al producto en el catálogo interno.
- **Si el producto ya existía,** solo se actualizan sus datos externos. Su nombre y su marca se conservan (pueden haber sido cargados a mano).
- **Nombre faltante:** el nombre es obligatorio. Si el proveedor no lo informa, se usa el código de barras como nombre visible. No se inventa ningún nombre.
- **Valores inválidos del proveedor se guardan como vacíos (`null`):** Nutri-Score `unknown`, grupo NOVA fuera del rango 1 a 4, y lista de alérgenos vacía cuando el producto no tiene ingredientes informados (en ese caso no se puede afirmar que no tenga alérgenos, y queda como "no verificable"). Lo mismo pasa con ingredientes, alérgenos e imagen que superan su largo máximo (ver Límites conocidos).
- **Permisos:** guardar un producto externo lo puede hacer cualquier usuario autenticado, porque el catálogo es compartido (mismo permiso que crear un producto a mano). Un anónimo es rechazado y ni siquiera se consulta al proveedor. Editar y borrar productos exige el permiso de administración `TP04.Products.Manage`, porque un producto puede estar en la despensa de otros usuarios.

## Un producto en uso no se puede borrar

Si un producto está en la despensa de algún usuario, no se puede borrar. Antes, la base de datos lo rechazaba con una clave foránea y la API devolvía un error 500; ahora `ProductManager` lo valida antes y responde con una excepción de negocio (`TP04:Product:InUse`) con su mensaje en español e inglés. Un producto que no está en ninguna despensa se borra normalmente.

## Cómo se prueba

- Dominio: validación de los datos externos (válidos e inválidos) y las etiquetas de alérgenos.
- Aplicación, con el cliente de Open Food Facts simulado (sin Internet): cada estado (`Found`, `NotFound`, `RateLimited`, `Unavailable`), guardar dos veces, código con espacios, producto ya existente, nombre faltante, validación del código y valores inválidos del proveedor.
- Datos fuera de límite: ingredientes, alérgenos e imagen demasiado largos se guardan como no informados (cada uno por separado y los tres a la vez), un producto ya guardado conserva sus datos válidos, y la advertencia de preferencias da "no verificable".
- Integración con SQLite: guardar y recuperar, un solo registro al guardar dos veces el mismo código, y borrar un producto en uso (rechazado) o sin uso (permitido).
- Seguridad: un anónimo es rechazado y un usuario común puede guardar.

## Límites conocidos

- **Datos largos del proveedor:** al guardar, el nombre se recorta a 150 caracteres (si se cortó, termina en "…"), la marca a 100, y las categorías se recortan por categoría entera hasta 2000 caracteres. No se parte un emoji al recortar. Si el producto ya existía, nombre y marca no se tocan y solo se ajustan las categorías.
- **Ingredientes, alérgenos e imagen fuera de límite:** no se recortan (ingredientes 10000 caracteres, alérgenos 1000 unidos con coma, URL de imagen 2048), porque un dato cortado podría hacer que la advertencia de preferencias diga "sin coincidencias" por error. Si el proveedor supera el límite, el dato se guarda como no informado (`null`) y el producto se guarda igual. La advertencia da "no verificable". Si el producto ya estaba guardado, se conserva el dato anterior.

## Guardar y agregar desde el detalle externo (RF-08, RF-10)

- En el detalle de un producto de Open Food Facts hay dos acciones: **"Guardar producto"** y **"Agregar a mi despensa"**.
- **"Agregar a mi despensa"** abre un modal reutilizable (`products/add-to-pantry`) con cantidad, unidad y vencimiento opcionales, reutilizando las mismas validaciones que la edición de Mi despensa (`pantry-item.validators.ts`).
- Si el producto todavía no estaba guardado en el catálogo interno, el modal lo guarda primero (`saveFromExternal`) y después crea el ítem (`PantryItemService.create`): un ítem de despensa siempre apunta a un producto guardado (RF-10).
- Si el proveedor no devuelve el producto (no encontrado, límite de consultas o servicio no disponible), se avisa el motivo mediante una notificación y no se crea ningún ítem.
- Después de agregar el ítem, la pantalla muestra el enlace **"Ver Mi despensa"** (`/pantry`), ya que `ToasterService` de ABP no admite enlaces dentro de la notificación.
- Si el proveedor no informa el nombre del producto, el título del modal muestra el código de barras sin inventar valores (RF-09).