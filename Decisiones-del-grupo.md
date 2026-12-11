# Decisiones del grupo

Resumen de las interpretaciones y decisiones del grupo. El detalle está en la página de cada funcionalidad.

| Tema | Qué se decidió | Por qué | Detalle |
|---|---|---|---|
| Arquitectura | Monolito en capas con ABP | Es más simple de desarrollar, probar y desplegar | [Arquitectura y despliegue](Arquitectura-y-Despliegue) |
| Datos privados | Un recurso ajeno responde 404 | No revela si existe | [Seguridad y autorización](Seguridad-y-autorización) |
| Catálogo compartido | Cualquier usuario autenticado consulta y guarda; editar y borrar exige permiso de administrador | Un producto puede estar en la despensa de otros usuarios | [Seguridad y autorización](Seguridad-y-autorización) |
| Usuarios (RF-04) | Se usan las pantallas de Identity de ABP | Ya permiten listar, cambiar roles y deshabilitar | [Seguridad y autorización](Seguridad-y-autorización) |
| Perfil (RF-02) | Nombre y correo en la cuenta de ABP; la foto es una URL | Evita duplicar pantallas y subir archivos | [Perfil de usuario](Perfil-de-usuario-(RF‐02)) |
| Preferencias (RF-03) | 14 alérgenos fijos y hasta 20 ingredientes libres por usuario | Los alérgenos coinciden con las etiquetas de Open Food Facts | [Preferencias alimentarias](Preferencias-alimentarias-(RF‐03)) |
| Búsqueda (RF-05, RF-06) | Un solo campo, y se busca solo al presionar Buscar o Enter | Open Food Facts limita la cantidad de consultas | [Búsqueda e inicio](Búsqueda-e-inicio) |
| Datos faltantes (RF-09) | Se muestran como "No disponible" | No se inventan valores | [Pantalla de detalle](Pantalla-de-detalle) |
| Producto guardado (RF-08) | Uno por código de barras; si está en uso no se puede borrar | Evita duplicados y protege las despensas | [Datos externos del producto](Datos-externos-del-producto-(RF‐08)) |
| Datos externos muy largos | Ingredientes, alérgenos e imagen fuera de límite se guardan como no informados | Un dato cortado podría ocultar una coincidencia | [Datos externos del producto](Datos-externos-del-producto-(RF‐08)) |
| Advertencias por preferencias (RF-12) | Se calculan al consultar, guardar, agregar y listar, y no se persisten. Si faltan datos, el resultado es "no verificable" | Siempre reflejan las preferencias actuales. Son informativas, no un diagnóstico | [Regla de advertencias](Regla-de-advertencias-por-preferencias-(RF‐12)) |
| Vencimientos (RF-13, RF-15) | Umbral de 3 días, con la fecha de Argentina; hay una sola advertencia por ítem, que se desactiva en vez de borrarse | La tarea puede repetirse sin crear duplicados | [Vencimientos y advertencias](Vencimientos-y-advertencias-en-Mi-despensa-(RF‐13,-RF‐15)) |
| Consumidos | Quedan como historial y solo se eliminan de forma explícita | Regla de negocio 6 | [README](https://github.com/DS-4-HAFFNER-RONCONI-TOMMASI-WEIGANDT/SmartPantry#readme) |
| Notas (RF-14) | Se editan en un modal propio, también en ítems consumidos | No se mezclan con la edición de cantidad y fecha | [Notas privadas](Notas-privadas-en-Mi-despensa-(RF‐14)) |
| Métricas (HU-05) | No guardan usuario, búsqueda ni respuesta; si el registro falla, la consulta sigue | Privacidad, y las métricas no afectan al usuario | [Métricas de la integración](Métricas-de-la-integración-externa-(HU‐05)) |
| Auditoría | Fechas de creación y modificación que ABP ya guarda en cada producto | Alcanza para lo pedido, sin módulos extra | [Pantallas de administración](Pantallas-de-administración-y-auditoría-de-productos-(HU‐05)) |
| Entrega | PR directo de `main` a `prod` con revisión docente | Lo pide la guía de continuidad | [CONTRIBUTING](https://github.com/DS-4-HAFFNER-RONCONI-TOMMASI-WEIGANDT/SmartPantry/blob/main/CONTRIBUTING.md) |
