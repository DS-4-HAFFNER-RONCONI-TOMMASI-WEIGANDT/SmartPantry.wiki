# Ajuste - Pie de página en pantallas de celular

Corrige la visualización del pie de página en pantallas móviles de 375 px para garantizar que la leyenda de atribución a Open Food Facts y el aviso informativo permanezcan siempre visibles sin tapar el contenido de las vistas (Regla de negocio 1).

## Dónde está

- **Componente:** `footer.component.ts` (`angular/src/app/footer/`).

## Problema y causa

En pantallas de hasta 767 px de ancho (como móviles de 375 px), el tema LeptonX posiciona la barra inferior de forma fija (`position: fixed`) a 72 px del borde inferior sin reservar margen en el contenedor principal, provocando que el pie quedara superpuesto sobre botones y formularios en vistas como **Mis preferencias**, **Mi foto de perfil** y el detalle de producto.

## Decisiones

- **Flujo estático en pantallas pequeñas (`position: static`):** en resoluciones de hasta 767 px, el pie pasa a ubicarse al final del flujo natural del documento y apila sus textos en una sola columna; en pantallas de escritorio conserva su comportamiento habitual.
- **Estilos encapsulados en el componente:** el ajuste se aplicó exclusivamente dentro de `footer.component.ts` sin alterar hojas de estilo globales, evitando efectos secundarios sobre otras pantallas.

## Cómo se prueba

- **Prueba manual en navegador (375 px):** verificación en **Mis preferencias**, **Mi foto de perfil** y **Detalle de producto**, confirmando que el pie queda al final del contenido sin superponerse ni generar scroll horizontal.
- **Prueba manual en escritorio:** verificación de que el pie mantiene su diseño original.
- **Compilación y pruebas automatizadas:** `yarn build` y `yarn test` en verde.