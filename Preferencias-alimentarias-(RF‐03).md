# Preferencias alimentarias del usuario (RF-03, HU-01)

Cada usuario indica qué alérgenos e ingredientes quiere vigilar y si quiere ver alertas en pantalla. Estas preferencias son la base de las advertencias de RF-12.

## Dónde está
- **Dominio:** entidad `UserPreference` (una fila por usuario, índice único sobre `OwnerId`) y `PreferenceTextNormalizer`.
- **Constantes y errores:** `UserPreferenceConsts` y `TP04DomainErrorCodes` (Domain.Shared), con textos en `es.json` y `en.json`.
- **Base de datos:** migración `AddUserPreferences`.
- **Aplicación:** `UserPreferenceAppService` (`IUserPreferenceAppService`).
- **Frontend:** pantalla **Mis preferencias** en el menú.

## Endpoints
| Método | Endpoint | Qué hace |
|---|---|---|
| `GetMineAsync` | `GET /api/app/user-preference/mine` | Devuelve las preferencias del usuario actual. Si no tiene, devuelve los valores por defecto (alertas activadas, listas vacías) sin crear nada. |
| `UpdateMineAsync` | `PUT /api/app/user-preference/mine` | Crea o reemplaza las preferencias del usuario actual. |
| `GetAvailableAllergensAsync` | `GET /api/app/user-preference/available-allergens` | Devuelve los 14 alérgenos de `AllergenCatalog`. |

**Seguridad:** el servicio tiene `[Authorize]` (sin sesión responde 401) y ningún método recibe un Id de usuario. El dueño sale siempre de `CurrentUser`, así que nadie puede leer ni modificar las preferencias de otro (regla de negocio 3).

## Reglas y validaciones (en `UserPreference.Update`)
- Primero valida y normaliza todo, después asigna: si algo falla, no queda nada a medias.
- **Alérgenos:** solo los del catálogo (si no, `UnknownAllergen`). Sin repetidos y en el orden del catálogo.
- **Ingredientes:** se recortan, se ignoran los vacíos y se quitan los repetidos sin distinguir mayúsculas ni acentos ("Maní" y "mani" cuentan como uno).
  - Hasta **20** términos (`TooManyIngredients`) de hasta **50** caracteres (`IngredientTooLong`).
  - No pueden contener comas (`InvalidIngredient`), porque la lista se guarda como texto separado por comas, igual que `Product.AllergenTags`.
- `ShowAlerts` es `true` por defecto.

## Decisiones
- Las listas se guardan como texto separado por comas; `GetWatchedAllergens()` y `GetWatchedIngredients()` las devuelven como lista.
- El catálogo de alérgenos se llama `GetAvailableAllergensAsync`: con el nombre `GetAllergenCatalogAsync`, ABP quitaba el prefijo "GetAll" y publicaba la ruta mal (`/ergen-catalog`).