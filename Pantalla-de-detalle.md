# Pantalla de detalle de producto externo y leyenda

| | |
|---|---|
| **Issue** | #38 |
| **Pull Request** | #41 |
| **Requerimientos** | RF-07, RF-09, regla de negocio 1 |
| **Responsable** | Camilo Tommasi |
| **Commits** | `2239213`, `923992d` |

## Objetivo

Mostrar el detalle completo de un producto de Open Food Facts por código, con los datos
faltantes como "No disponible", la fuente de los datos y el aviso de que la información no
es consejo médico.

## Qué se implementó

- **Ruta** `/products/external/:barcode`, protegida con `authGuard`.
- **Componente** `ExternalProductDetailComponent` (standalone): nombre, marca, imagen,
  categorías, ingredientes, alérgenos traducidos, Nutri-Score y NOVA con insignia de color.
- **`product-labels.ts`:** lista de los 14 alérgenos para armar la clave de texto
  `Allergen:*` y validación de Nutri-Score y NOVA para las insignias.
- **Estados:** carga, no encontrado, límite de solicitudes, no disponible (con Reintentar),
  error y código inválido (sin llamar al servidor).
- **Pie de la aplicación:** reemplaza los enlaces de LeptonX por la leyenda de Open Food
  Facts y el aviso médico, en todas las pantallas.
- **Textos** en español e inglés (22 claves nuevas).
- **Dos contenedores vacíos y señalizados** (`detail-actions-slot` y `detail-warning-slot`)
  para que el guardado, la despensa y las advertencias agreguen sus botones y su advertencia sin tocar el resto.

## Decisiones y por qué

- **Los datos faltantes se muestran como "No disponible"** y nunca con un valor inventado
  (RF-09). El servidor informa qué campos faltan en `MissingFields`.
- **`skipHandleError: true`**, porque la pantalla muestra su propio error con botón
  Reintentar en lugar del mensaje genérico de ABP.
- **Se usan los proxies generados por ABP**, sin `HttpClient` a mano.
- **`switchMap` en la consulta**, para descartar respuestas viejas si se reintenta.

## Cómo se probó

- **Pruebas del componente con el proxy simulado: 14.** Datos completos, faltantes como "No
  disponible", alérgenos, no encontrado, límite, no disponible con reintento, error, código
  inválido sin llamar al servidor, leyenda y botón Volver. `yarn build` y `yarn test`
  (35 de 35) en verde.
- **Prueba manual en el navegador:**

| Condición | Resultado |
|---|---|
| `3017620422003` (Nutella) | Detalle completo con insignias de Nutri-Score y NOVA |
| `7790895000997` (Coca-Cola) | Grupo NOVA: "No disponible" |
| `0000000000000` | Mensaje de no encontrado |
| `abc` | Aviso de código inválido, sin llamar al servidor |
| 375 px de ancho | Sin scroll horizontal |
| Cambio a inglés | Todos los textos de la pantalla y del pie cambian |

Las capturas están en la sección Evidencia del PR #41.

## Limitaciones conocidas

- Con el servidor apagado, ABP no llega a cargar la aplicación, así que el estado de error
  con Reintentar se verifica con las pruebas automáticas.
- A 375 px el pie quedaba fijo y tapaba contenido. Se corrigió en [[Ajuste - Pie en celulares]].