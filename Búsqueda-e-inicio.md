# Pantalla de búsqueda y página de inicio (RF-05, RF-06)

Unifica la búsqueda de productos externos por código de barras o por texto libre en una única pantalla y reemplaza la plantilla inicial de ABP por una página de inicio propia de SmartPantry.

## Dónde está

- **Pantalla de búsqueda:** ruta `/products/search` (`ProductSearchComponent`), protegida con `authGuard` y accesible desde el menú lateral como **"Buscar productos"**.
- **Página de inicio:** `HomeComponent`, con accesos directos a **Buscar productos** y **Mi despensa**, configurando `AppName` como `"SmartPantry"` y `Menu:Home` como `"Inicio"`.

## Reglas y comportamiento en pantalla

- **Campo único inteligente:** si el usuario ingresa entre 8 y 14 dígitos numéricos, navega directamente al detalle por código (`/products/external/:barcode`); si ingresa cualquier otro texto válido (al menos 2 caracteres), ejecuta la búsqueda paginada mediante `ListService`.
- **Disparo explícito de búsqueda:** la consulta se ejecuta únicamente al presionar **Buscar** o la tecla `Enter` (nunca con cada pulsación de tecla) y bloquea textos vacíos o menores a 2 caracteres sin llamar al backend.
- **Estados de interfaz:** maneja estado inicial, carga, error con botón **Reintentar**, sin resultados, lista paginada de resultados, límite de solicitudes superado y servicio no disponible.
- **Tarjeta de resultado:** muestra imagen (o `"Sin imagen"`), nombre (o `"Nombre no disponible"`), marca y Nutri-Score; al hacer clic abre el detalle del producto.

## Decisiones

- **Límite de paginación a los primeros 1000 resultados:** Search-a-licious puede reportar miles de coincidencias, pero Open Food Facts restringe el paginado profundo.
- **Atributo `[Required]` en `MaxResultCount` del DTO de búsqueda:** al regenerar los proxies de Angular, el generador de ABP marcaba como opcional (`?`) cualquier propiedad sin `[Required]`, provocando incompatibilidad de tipos con `PagedResultRequestDto` en TypeScript (TS2430). Se agregó `[Required]` manteniendo el valor por defecto en 10 y el rango de 1 a 50.
- **Orden del menú principal:** **Buscar productos** se ubicó en segunda posición (debajo de **Inicio**), desplazando **Mi despensa** a la tercera posición y manteniendo **Mis preferencias** y **Mi foto de perfil** en cuarta y quinta sin colisiones de orden.

## Cómo se prueba

- **Pruebas unitarias del componente (`product-search.component.spec.ts`):** 22 casos con proxy simulado verificando detección de código vs. texto, bloqueo de consultas vacías o cortas, ausencia de llamadas al escribir sin confirmar, paginación, reinicio a página 1 en nueva búsqueda y navegación al detalle.
- **Prueba manual en navegador:**
  - Código de 13 dígitos: redirige al detalle por código.
  - `"dulce de leche"`: muestra resultados paginados con imagen, nombre, marca y Nutri-Score.
  - `"a"`, vacío o escribir sin `Enter`: valida en pantalla sin peticiones HTTP.
  - `"zzzzqqqq"`: muestra el estado sin resultados.
  - Vista móvil a 375 px sin desborde horizontal.