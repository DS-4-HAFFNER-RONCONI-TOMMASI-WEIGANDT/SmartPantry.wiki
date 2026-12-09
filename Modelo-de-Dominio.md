Operaciones principales del sistema:

Registrar un nuevo producto en el catálogo base.

Agregar un ítem específico a una despensa.

Registrar el consumo (disminuir cantidad) de un ítem en la despensa.

Consultar los ítems próximos a vencer.

Eliminar una despensa completa del usuario.

Guardar un producto desde el catálogo externo (Open Food Facts).

Clasificar el estado de vencimiento de un ítem (sin fecha, ok, por vencer, vencido).

Consultar las advertencias de vencimiento activas del usuario.

## Diagrama Conceptual de Clases

```mermaid
classDiagram
    %% Límite visual para el Aggregate de la Despensa
    namespace PantryAggregate {
        class Pantry {
            <<AggregateRoot>>
            +Guid Id
            +String Name
            +Guid OwnerId
        }
        
        class PantryItem {
            <<Entity>>
            +Guid Id
            +DateTime ExpirationDate
        }
        
        class Quantity {
            <<ValueObject>>
            +Decimal Value
            +String Unit
        }
    }

    %% Límite visual para el Aggregate del Producto (Catálogo)
    namespace ProductAggregate {
        class Product {
            <<AggregateRoot>>
            +Guid Id
            +String Barcode
            +String Name
            +String Brand
        }
    }

    %% Servicios y Repositorios
    class PantryAppService {
        <<ApplicationService>>
    }
    
    class PantryRepository {
        <<Repository>>
    }
    
    class ProductRepository {
        <<Repository>>
    }

    %% Relaciones entre las clases de dominio
    Pantry "1" *-- "*" PantryItem : contiene
    PantryItem "1" *-- "1" Quantity : tiene
    PantryItem "*" --> "1" Product : referencia a
```
Se identificó un Domain Service, ProductManager, que garantiza que no existan dos productos con el mismo código de barras. Esta regla requiere consultar el repositorio, por lo que no puede residir en el Aggregate Product.

## Invariantes
1. El valor numérico de una cantidad no puede ser negativo.
2. Un ítem activo no puede estar duplicado dentro de la misma despensa si tiene exactamente el mismo producto y la misma fecha de vencimiento; sus cantidades deben sumarse.
3. Solamente el usuario propietario puede modificar los ítems de su despensa.
4. No puede haber dos productos con el mismo código de barras.







