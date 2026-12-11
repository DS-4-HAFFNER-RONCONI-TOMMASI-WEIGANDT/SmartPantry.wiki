# SmartPantry - Documentación del Proyecto

¡Bienvenidos a la Wiki oficial de **SmartPantry**! Este espacio documenta el diseño conceptual, la arquitectura, el modelo de dominio y las decisiones de diseño de las funcionalidades del Trabajo Práctico Integrador de la materia Desarrollo de Software (UTN FRCU).

## Diseño general y arquitectura

- [Modelo de dominio](Modelo-de-Dominio): Operaciones principales, diagrama conceptual de clases, Aggregates e invariantes.
- [Arquitectura y despliegue](Arquitectura-y-Despliegue): Descripción del monolito en capas (ABP Application Layered), diagrama de componentes y diagrama de despliegue.
- [Seguridad y autorización](Seguridad-y-autorización): Permisos de administración, catálogo compartido, datos privados, administración de usuarios (RF-04), pruebas con autorización real y cobertura.
- [Decisiones del grupo](Decisiones-del-grupo): Resumen de las decisiones e interpretaciones, con enlace al detalle de cada una.

## Decisiones funcionales (por requerimiento)

- [Perfil de usuario (RF-02)](Perfil-de-usuario-(RF‐02)): Nombre y correo en la pantalla de cuenta de ABP, y foto de perfil por URL.
- [Preferencias alimentarias (RF-03)](Preferencias-alimentarias-(RF‐03)): Alérgenos e ingredientes que vigila cada usuario, reglas de validación y endpoints.
- [Datos externos del producto (RF-08)](Datos-externos-del-producto-(RF‐08)): Cómo se guardan en el catálogo interno los productos de Open Food Facts, qué datos se conservan y las decisiones de diseño.
- [Regla de advertencias por preferencias (RF-12)](Regla-de-advertencias-por-preferencias-(RF‐12)): Cómo se decide si un producto coincide con las preferencias, estados posibles y criterios.
- [Vencimientos y advertencias en Mi despensa (RF-13, RF-15)](Vencimientos-y-advertencias-en-Mi-despensa-(RF‐13,-RF‐15)): Estado de vencimiento de cada ítem, panel de advertencias del worker y límites de actualización.
- [Notas privadas en Mi despensa (RF-14)](Notas-privadas-en-Mi-despensa-(RF‐14)): Notas personales por ítem de despensa con edición dedicada, aislamiento por usuario y límite de 500 caracteres.
- [Métricas de la integración externa (HU-05)](Métricas-de-la-integración-externa-(HU‐05)): Qué se registra de cada llamada a Open Food Facts (sin datos del usuario), por qué las métricas no pueden romper la consulta y el resumen para el administrador.
- [Pantallas de administración y auditoría de productos (HU-05)](Pantallas-de-administración-y-auditoría-de-productos-(HU‐05)): Métricas y productos internos para el administrador, rango de fechas y auditoría con los campos de ABP (solo fechas).

## Catálogo externo (Open Food Facts)

- [Catálogo externo](Catálogo-externo): Índice de la integración con Open Food Facts, con el Issue y el PR de cada parte.
- [Detalle por código](Detalle-por-código): Consulta por código de barras, detalle completo del producto y registro de cada llamada (RF-05, RF-07, RF-09).
- [Pantalla de detalle](Pantalla-de-detalle): Pantalla del producto externo, datos faltantes como "No disponible" y leyenda de la fuente (RF-07, RF-09).
- [Búsqueda por texto](Búsqueda-por-texto): Búsqueda paginada por nombre con Search-a-licious (RF-06).
- [Búsqueda e inicio](Búsqueda-e-inicio): Pantalla de búsqueda con un solo campo para código o texto, y página de inicio (RF-05, RF-06).
- [Ajuste - Pie en celulares](Ajuste---Pie-en-celulares): Corrección del pie que tapaba el contenido en pantallas de 375 px.
