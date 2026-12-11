# Regla de advertencias por preferencias (RF-12)

La regla está en `PreferenceWarningEvaluator` (TP04.Domain). Compara las preferencias del usuario con los datos de un producto. No se guarda nada: se calcula cada vez que se consulta.

## Estados, en este orden
1. **NoPreferences**: el usuario no vigila alérgenos ni ingredientes.
2. **Match**: un alérgeno vigilado está en los tags del producto, o un término vigilado aparece en los ingredientes. Se informa lo encontrado.
3. **NotVerifiable**: no hubo coincidencias, pero faltó el dato para verificar. Se vigilan alérgenos y el producto no los informa, o se vigilan términos y el producto no tiene ingredientes (regla de negocio 2).
4. **NoMatch**: sin coincidencias en los datos disponibles. **No significa "seguro".**

## Criterios
- Alérgenos del producto: `null` = no informado. Lista vacía = el producto tiene ingredientes y no se detectaron alérgenos.
- Los alérgenos se comparan solo con los tags de Open Food Facts ("en:milk"), no con el texto de ingredientes.
- Los ingredientes se comparan sin mayúsculas ni acentos y como palabra o frase completa: "leche" coincide con "LECHE entera", pero no con "lechuga". Los signos (comas, paréntesis, guiones) cuentan como separadores.
- Limitación conocida: no se reconocen plurales ni sinónimos. Si el usuario lo necesita, vigila las dos formas.
- Si algo coincide, el resultado es Match aunque falte otro dato.
- La advertencia es informativa y no constituye un diagnóstico (regla de negocio 1).

## Contrato
`PreferenceWarningDto` (Application.Contracts) es lo que viaja por la API: `Status`, `MatchedAllergens`, `MatchedIngredients` y `ShowAlerts` (si es `false`, la pantalla no muestra la advertencia).

## Dónde se muestra (RF-12 / HU-04)

La advertencia se agrega como `PreferenceWarning` (`PreferenceWarningDto`) en tres respuestas de la API:

| Flujo | DTO | Datos que usa |
|---|---|---|
| Consultar un producto externo | `ExternalProductLookupResultDto` | Los del proveedor (el producto puede no estar guardado). `null` si no se encontró. |
| Guardar un producto externo | `SaveExternalProductResultDto` | Los guardados del producto. `null` si no se guardó. |
| Agregar a la despensa y Mi despensa | `PantryItemDto` | Los guardados del producto. |

`PreferenceWarningCalculator` (Application) busca las preferencias del usuario actual y llama a `PreferenceWarningEvaluator` (dominio). No es un AppService: no se publica como endpoint. Lo usan los tres servicios para calcular igual.

En Angular, el componente reutilizable `shared/preference-warning` muestra la advertencia:
- **Detalle del producto:** los cuatro estados completos, con el aviso. Al abrir muestra la de la consulta; después de guardar o agregar, la calculada con los datos guardados.
- **Mi despensa (modo compacto):** en cada fila, solo "Contiene: …" o "No se puede verificar", en una línea.

## Decisiones

- **No se guardan.** Se calculan en cada consulta con las preferencias actuales del usuario, así reflejan enseguida cualquier cambio. No son un `PantryWarning` (esas son las de vencimiento, RF-15).
- **Qué datos se usan:** la consulta externa usa los del proveedor; guardar, agregar y listar usan los datos guardados del producto, que pueden diferir porque el Manager descarta lo que supera el largo de la columna.
- **Una consulta de preferencias por pedido:** en Mi despensa se cargan una vez por página y se reutilizan para cada ítem.
- **Dueño:** siempre el usuario actual (`ICurrentUser`). Sin usuario o sin preferencias → `NoPreferences`, sin error.
- **Interfaz:**
  - Todas las advertencias llevan el aviso "La advertencia es informativa y no constituye un diagnóstico" (regla de negocio 1).
  - Con "Mostrar alertas" apagado no se muestran (se siguen calculando). Las advertencias de vencimiento no dependen de esta opción.
  - Detalle del producto: los cuatro estados completos, con el aviso.
  - Mi despensa: en cada fila solo `Match` y `NotVerifiable`. **`NoMatch` no se muestra en la fila porque no es una alerta** (y nunca significa "seguro"); el detalle sí lo muestra. El aviso y el enlace a Mis preferencias van una sola vez arriba de la lista.