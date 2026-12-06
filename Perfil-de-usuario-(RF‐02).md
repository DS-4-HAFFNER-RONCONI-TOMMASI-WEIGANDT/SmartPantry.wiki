# Perfil de usuario (RF-02)

El usuario tiene un perfil con nombre visible, correo y una foto opcional.

## Nombre visible y correo
Se usan los datos personales de la pantalla de cuenta de ABP (`/account/manage`, menú de usuario → **Mi cuenta**). Ahí se cambian usuario, nombre, apellido, correo y teléfono, y también la contraseña. No se duplica en pantallas propias: la pantalla **Mi foto de perfil** tiene un enlace a ella.

## Foto de perfil
Es la **URL de una imagen publicada en Internet**: no se suben archivos (decisión del grupo para simplificar).

### Dónde está
- **Dominio:** se guarda en `UserPreference.ProfilePhotoUrl`, la misma fila de las preferencias alimentarias (una por usuario). No hizo falta migración: la columna ya existía.
- **Errores:** `TP04:UserPreference:InvalidProfilePhotoUrl` y `TP04:UserPreference:ProfilePhotoUrlTooLong`, con textos en `es.json` y `en.json`.
- **Aplicación:** `UserPreferenceAppService`.
- **Frontend:** pantalla **Mi foto de perfil** (`/profile/photo`) en el menú.

### Endpoints
| Método | Endpoint | Qué hace |
|---|---|---|
| `GetMyPhotoAsync` | `GET /api/app/user-preference/my-photo` | Devuelve `{ photoUrl }` del usuario actual, o `null` si no tiene foto. No crea nada. |
| `UpdateMyPhotoAsync` | `PUT /api/app/user-preference/my-photo` | Cambia o quita (vacía) la foto del usuario actual. Si no tenía fila, la crea con las preferencias por defecto. |

**Seguridad:** `[Authorize]` (sin sesión responde 401). Ningún método recibe un Id: el dueño sale de `CurrentUser`, así que nadie puede ver ni cambiar la foto de otro (regla de negocio 3).

### Reglas (en `UserPreference.SetProfilePhotoUrl`)
- Vacía, `null` o solo espacios: se quita la foto.
- Si no, se recorta y tiene que ser una **URL absoluta `http` o `https`** de hasta **500** caracteres.
- Se valida con `Uri.TryCreate` y se comprueba el esquema. Así se rechazan `javascript:`, `data:`, `file:`, `ftp:`, rutas relativas y direcciones sin esquema (Desarrollo seguro: la URL se usa como imagen).
- Primero valida y después asigna: si la URL es inválida, se conserva la foto anterior.
- Cambiar la foto no toca las preferencias, y cambiar las preferencias no borra la foto.

### Pantalla
- Campo para la URL, vista previa, **Quitar foto** y **Descartar cambios**.
- Repite las reglas del servidor para avisar antes de guardar; el servidor vuelve a validar siempre.
- Si la imagen no carga (dirección rota o servidor externo caído), muestra un ícono genérico y un aviso.

### Decisiones
- `GetMyPhotoAsync` devuelve un objeto (`ProfilePhotoDto`) y no un `string`, para que "sin foto" viaje como `{ photoUrl: null }` y no como una respuesta vacía.
- Riesgo aceptado: la imagen está en un servidor externo que elige el usuario y puede dejar de existir. Por eso existe el ícono genérico.