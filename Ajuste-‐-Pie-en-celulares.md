# Ajuste - Pie de página en pantallas de celular

| | |
|---|---|
| **Issue** | #55 |
| **Pull Request** | #56 |
| **Requerimientos** | Regla de negocio 1 (leyenda visible en todas las pantallas) |
| **Responsable** | Camilo Tommasi |
| **Commit** | `624e37f` |

## Problema

El pie de la aplicación (agregado en #38) tapaba el contenido de todas las pantallas en
celulares de 375 px. Lo detectó un compañero en Mis preferencias y en Mi foto de perfil.

## Causa

El tema LeptonX deja la barra inferior fija (`position: fixed`) y flotando a 72 px del borde
en pantallas de hasta 767 px, y el contenido no reserva espacio para ella.

## Solución y por qué

En esos anchos el pie pasa a formar parte de la página (`position: static`), queda al final
del contenido y apila sus textos en una columna. En pantallas más anchas no cambia.

Se resolvió con estilos del propio componente del pie (`footer.component.ts`) y **no** con
estilos globales, para no pisar trabajo de otras funcionalidades.

## Cómo se probó

- Prueba manual a 375 px en Mis preferencias, Mi foto de perfil y el detalle de producto: el
  pie queda al final y no tapa contenido.
- Prueba manual en pantalla ancha: sin cambios.
- `yarn build` y `yarn test` en verde.