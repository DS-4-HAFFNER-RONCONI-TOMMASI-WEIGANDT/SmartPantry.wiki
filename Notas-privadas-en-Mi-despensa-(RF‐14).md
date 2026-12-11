# Notas privadas en Mi despensa (RF-14, HU-06)

Esta página documenta cómo funcionan las notas privadas sobre los ítems de **Mi despensa** y las decisiones de diseño adoptadas para cumplir con **RF-14** (Historia de usuario **HU-06**) y la **Regla de negocio 3**.

## Dónde está

- **Dominio:** campo `Note` de `PantryItem` y método `SetNote(...)`; el límite está en `PantryItemConsts.MaxNoteLength`.
- **Contratos:** `UpdatePantryItemNoteDto` y el método `UpdateNoteAsync` de la interfaz del servicio.
- **Aplicación:** `PantryItemAppService.UpdateNoteAsync`.
- **Base de datos:** migración `AddPantryItemNote` (columna `Note`, opcional, hasta 500 caracteres).
- **Frontend:** acción "Nota" / "Editar nota" y modal propio en Mi despensa.

## Qué se guarda

Cada ítem de despensa (`PantryItem`) incorpora el campo opcional `Note` (`string?`, nullable) con una longitud máxima definida por `PantryItemConsts.MaxNoteLength` (500 caracteres).

- Al crearse el ítem (`CreateAsync`), la nota inicia en `null`.
- La nota se normaliza al guardarse: se recortan espacios laterales (`Trim()`) y, si el texto queda vacío o solo contiene espacios, se persiste como `null`.
- Si supera el límite de `MaxNoteLength`, la validación del DTO (`UpdatePantryItemNoteDto`) rechaza la entrada antes de llegar al dominio. Como respaldo, `SetNote` también valida y lanza `ArgumentException`.

## Operación y contrato (`PUT /api/app/pantry-item/{id}/note`)

1. El cliente envía el identificador del ítem y el DTO `UpdatePantryItemNoteDto` con el texto de la nota (`Note`).
2. `PantryItemAppService.UpdateNoteAsync` exige usuario autenticado (`[Authorize]`; sin sesión responde 401).
3. Si el ítem no existe o pertenece a otro usuario (`item.OwnerId != CurrentUser.GetId()`), responde `EntityNotFoundException` (HTTP 404), igual que el resto de las operaciones de Mi despensa. Así no se revela si el ítem existe y se cumple la **Regla de negocio 3** de aislamiento por usuario.
4. La actualización se ejecuta mediante el método de dominio `item.SetNote(...)` y devuelve el `PantryItemDetailsDto` actualizado.

## Decisiones de interfaz y usabilidad

- **Separación de flujos de edición:** La nota privada se gestiona desde una acción dedicada (*"Nota"* / *"Editar nota"*) mediante un modal propio, separada del modal de edición de cantidad y fecha de vencimiento (RF-11) para evitar sobrescribir datos por error y permitir dejar notas en ítems ya consumidos.
- **Vista compacta y vista completa:** En el listado de **Mi despensa**, si el ítem tiene nota, se muestra la insignia *"Con nota"* para no deformar la tarjeta ni generar desborde horizontal en móvil (375 px). El texto completo se ve y se edita en el modal, con contador de caracteres.
- **Sin acoplamiento a otras advertencias:** La nota es estrictamente personal y no altera el cálculo de vencimientos (RF-13 / RF-15) ni la evaluación de preferencias alimentarias (RF-12).

## Cómo se prueba

- **Dominio (`PantryItem_Tests`):** Asignación válida, recorte de espacios, conversión de cadena vacía o espacios a `null`, y rechazo cuando supera `MaxNoteLength`.
- **Aplicación (`PantryItemAppService_Tests`):** Guardar, editar y borrar (limpiar) una nota propia; y 404 al intentar modificar la nota de un ítem de otro usuario o inexistente.
- **Seguridad:** un usuario anónimo es rechazado (401) en `UpdateNoteAsync`.
- **Frontend Angular (`pantry.component.spec.ts` / modal de nota):** Apertura del modal con el valor actual, validación de longitud máxima sin llamar al servidor, guardado exitoso y conservación del texto ingresado si el servidor devuelve error.