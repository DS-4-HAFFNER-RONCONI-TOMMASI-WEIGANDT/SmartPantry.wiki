Operaciones principales del sistema:

Registrar un nuevo producto en el catálogo base.

Agregar un ítem específico a una despensa.

Registrar el consumo (disminuir cantidad) de un ítem en la despensa.

Consultar los ítems próximos a vencer.

Eliminar una despensa completa del usuario.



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







