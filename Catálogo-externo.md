# Catálogo externo (Open Food Facts)

Este frente reúne todo lo que consulta Open Food Facts: buscar un producto por código de
barras, buscarlo por texto, ver su detalle y registrar cada llamada al proveedor.

**Responsable:** Camilo Tommasi (@CamiloTommasi)

| Informe | Issue | Pull Request | Requerimientos |
|---|---|---|---|
| [[Detalle por código]] | #36 | #37 | RF-05, RF-07, RF-09, HU-05 |
| [[Pantalla de detalle]] | #38 | #41 | RF-07, RF-09, regla 1 |
| [[Búsqueda por texto]] | #43 | #50 | RF-06, HU-05 |
| [[Búsqueda e inicio]] | #57 | RF-05, RF-06 |
| [[Ajuste - Pie en celulares]] | #55 | #56 | Regla 1 (usabilidad en celulares) |

## Cómo colaboran las piezas

```
Pantalla Angular (búsqueda / detalle)
   │  usa el proxy generado por ABP (sin HttpClient a mano)
   ▼
API de ABP
   GET  /api/app/external-product-lookup/by-barcode
   POST /api/app/external-product-search/search
   ▼
AppService (Application): [Authorize], coordina y arma el DTO
   ▼
ExternalCatalogGateway (Application): mide la llamada, traduce fallas, normaliza, registra
   ▼
Interfaz propia (IExternalProductCatalogClient / IExternalProductSearchClient)
   ▼
Cliente HTTP (HttpApi.Host): habla con Open Food Facts y traduce su JSON
```

La capa Application no conoce a Open Food Facts: solo conoce una interfaz propia. Si el
proveedor cambia, se cambia solo el cliente HTTP.

## Decisiones comunes del frente

- **Datos ausentes (RF-09):** el servidor devuelve `null` y la pantalla muestra "No disponible".
  Nunca se inventa un valor.
- **Fallas del proveedor:** nunca llegan como error 500. El AppService las convierte en un
  estado: `Found`, `NotFound`, `RateLimited` o `Unavailable`.
- **Registro de llamadas (HU-05):** se registra la operación, el resultado y la duración de
  cada llamada, sin datos del usuario.
- **Sin migraciones:** el frente no guarda nada en la base de datos.