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