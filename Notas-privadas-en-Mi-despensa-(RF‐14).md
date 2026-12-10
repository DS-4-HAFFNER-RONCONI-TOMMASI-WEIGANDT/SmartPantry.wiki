Esta página documenta cómo funcionan las notas privadas sobre los ítems de **Mi despensa** y las decisiones de diseño adoptadas para cumplir con **RF-14** (Historia de usuario **HU-06**) y la **Regla de negocio 3**.

## Qué se guarda

Cada ítem de despensa (`PantryItem`) incorpora el campo opcional `Note` (`string?`, nullable) con una longitud máxima definida por `PantryItemConsts.MaxNoteLength` (500 caracteres).

- Al crearse el ítem (`CreateAsync`), la nota inicia en `null`.
- La nota se normaliza al guardarse: se recortan espacios laterales (`Trim()`) y, si el texto queda vacío o solo contiene espacios, se persiste como `null`.
- Si supera el límite de `MaxNoteLength`, el dominio lanza `ArgumentException` y la validación del DTO (`UpdatePantryItemNoteDto`) rechaza la entrada antes de llegar a la base de datos.

## Operación y contrato (`PUT /api/app/pantry-item/{id}/note`)

1. El cliente envía el identificador del ítem y el DTO `UpdatePantryItemNoteDto` con el texto de la nota (`Note`).
2. `PantryItemAppService.UpdateNoteAsync` exige usuario autenticado (`[Authorize]`) y verifica que el ítem exista.
3. Si el ítem pertenece a otro usuario (`item.OwnerUserId != CurrentUser.GetId()`), la operación responde con `AbpAuthorizationException` (HTTP 403), cumpliendo la **Regla de negocio 3** de aislamiento por usuario.
4. La actualización se ejecuta mediante el método de dominio `item.SetNote(...)` y devuelve el `PantryItemDetailsDto` actualizado.

## Decisiones de interfaz y usabilidad

- **Separación de flujos de edición:** La nota privada se gestiona desde una acción dedicada (*"Nota"* / *"Editar nota"*) mediante un modal propio, separada del modal de edición de cantidad y fecha de vencimiento (RF-11) para evitar sobrescribir datos por error y permitir dejar notas en ítems ya consumidos.
- **Vista compacta y vista completa:** En el listado de **Mi despensa**, si el ítem tiene nota, se muestra una vista previa truncada para no deformar la tabla ni generar desborde horizontal en móvil (375 px), y al abrir el modal se visualiza y edita el texto completo con contador de caracteres.
- **Sin acoplamiento a otras advertencias:** La nota es estrictamente personal y no altera el cálculo de vencimientos (RF-13 / RF-15) ni la evaluación de preferencias alimentarias (RF-12).

## Cómo se prueba

- **Dominio (`PantryItem_Tests`):** Asignación válida, recorte de espacios, conversión de cadena vacía o espacios a `null`, y rechazo cuando supera `MaxNoteLength`.
- **Aplicación y Seguridad (`PantryItemAppService_Tests`):** Guardar, editar y borrar (limpiar) una nota propia; rechazo anónimo (401) y rechazo al intentar modificar la nota de un ítem perteneciente a otro usuario (403).
- **Frontend Angular (`pantry.component.spec.ts` / modal de nota):** Apertura del modal con el valor actual, validación de longitud máxima sin llamar al servidor, guardado exitoso y conservación del texto ingresado si el servidor devuelve error.