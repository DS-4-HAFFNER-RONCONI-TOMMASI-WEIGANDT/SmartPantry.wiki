# Pantalla de detalle de producto externo y leyenda (RF-07, RF-09)

Presenta en la interfaz web el detalle completo de un producto consultado por código de barras en Open Food Facts, comunicando cada dato faltante como "No disponible" (RF-09) y mostrando de forma permanente la fuente de los datos y el aviso de que no constituyen consejo médico.

## Dónde está

- **Ruta y componente:** `/products/external/:barcode` (`ExternalProductDetailComponent`, standalone, protegida con `authGuard`).
- **Etiquetas e insignias:** `product-labels.ts`, que mapea los 14 alérgenos a claves de localización `Allergen:*` y valida Nutri-Score y grupo NOVA para sus insignias visuales.
- **Pie de página:** `footer.component.ts`, que reemplaza los enlaces por defecto de LeptonX por la leyenda de atribución a Open Food Facts y el aviso informativo en todas las pantallas.
- **Localización:** 22 claves nuevas en `es.json` y `en.json`.

## Reglas y comportamiento en pantalla

- **Datos completos y faltantes:** muestra nombre, marca, imagen, categorías, ingredientes, alérgenos traducidos, Nutri-Score y grupo NOVA. Cuando `MissingFields` indica que falta un dato, se muestra explícitamente **"No disponible"** sin inventar valores (RF-09).
- **Estados de interfaz:** distingue carga, producto encontrado, no encontrado, límite de solicitudes superado, servicio no disponible (con botón **Reintentar**), error inesperado y código de barras inválido (validado en cliente sin llamar al servidor).
- **Contenedores extensibles:** incluye dos contenedores señalizados (`detail-actions-slot` y `detail-warning-slot`) para acoplar las acciones de guardar/agregar a despensa (RF-08, RF-10) y las advertencias de preferencias alimentarias (RF-12) sin modificar la estructura base de la vista.

## Decisiones

- **Manejo propio de errores (`skipHandleError: true`):** la pantalla captura los errores de red o disponibilidad para ofrecer una vista dedicada con botón **Reintentar** en lugar del diálogo genérico de ABP.
- **Uso exclusivo de proxies generados:** todas las consultas se realizan mediante los servicios generados por ABP, sin llamadas manuales con `HttpClient`.
- **Cancelación de solicitudes previas (`switchMap`):** al reintentar o cambiar de código de barras, se descartan respuestas pendientes de consultas anteriores.

## Cómo se prueba

- **Pruebas unitarias del componente (`external-product-detail.component.spec.ts`):** 14 casos simulando el proxy (datos completos, campos faltantes como "No disponible", traducción de alérgenos, no encontrado, límite de consultas, no disponible con reintento, error, código inválido sin llamada al servidor, leyenda y navegación de regreso).
- **Prueba manual en navegador:**
  - `3017620422003` (Nutella): detalle completo con insignias de Nutri-Score y NOVA.
  - `7790895000997` (Coca-Cola): grupo NOVA mostrado como "No disponible".
  - `0000000000000`: mensaje de producto no encontrado.
  - `abc`: aviso de código inválido sin llamada al backend.
  - Cambio de idioma a inglés y vista móvil a 375 px sin scroll horizontal.

## Limitaciones conocidas

- Con el backend apagado, ABP no llega a inicializar la aplicación Angular, por lo que el estado de indisponibilidad con botón **Reintentar** se verifica mediante las pruebas automatizadas con el proxy simulado.
- En pantallas de 375 px el pie fijo de LeptonX superponía contenido; se resolvió en [Ajuste - Pie en celulares](Ajuste---Pie-en-celulares).