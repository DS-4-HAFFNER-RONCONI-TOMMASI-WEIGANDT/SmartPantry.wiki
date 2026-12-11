# Catálogo externo (Open Food Facts)

Integración de SmartPantry con las APIs públicas de Open Food Facts para consultar productos por código de barras y buscar por texto libre, manteniendo desacoplados los contratos propios del sistema y manejando datos faltantes o fallas del proveedor (RF-05, RF-06, RF-07, RF-09 y HU-05).

## Páginas que documentan cada parte

- [Detalle por código](Detalle-por-código): Consulta por código de barras en Product Opener API v3, normalización de datos y registro de llamadas externas (RF-05, RF-07, RF-09, HU-05).
- [Pantalla de detalle](Pantalla-de-detalle): Visualización en Angular del producto externo, tratamiento de campos faltantes como "No disponible" y leyenda informativa (RF-07, RF-09).
- [Búsqueda por texto](Búsqueda-por-texto): Búsqueda paginada por nombre mediante Search-a-licious y registro de llamadas externas (RF-06, HU-05).
- [Búsqueda e inicio](Búsqueda-e-inicio): Pantalla unificada de búsqueda por código o texto y página de inicio de SmartPantry (RF-05, RF-06).
- [Ajuste - Pie en celulares](Ajuste---Pie-en-celulares): Corrección visual del pie de página en pantallas móviles de 375 px para mantener siempre visible la leyenda.