# Modelo de dominio

Operaciones principales del sistema:

Registrar un nuevo producto en el catálogo base.

Guardar un producto desde el catálogo externo (Open Food Facts).

Agregar un ítem específico a la despensa del usuario.

Registrar el consumo de un ítem (marcarlo como consumido).

Guardar o quitar la nota privada de un ítem.

Consultar los ítems próximos a vencer.

Clasificar el estado de vencimiento de un ítem (sin fecha, ok, por vencer, vencido).

Consultar las advertencias de vencimiento activas del usuario.

Consultar las métricas de la integración externa (administrador).

## Diagrama Conceptual de Clases

La despensa de un usuario es el conjunto de sus ítems (`PantryItem.OwnerId`); no hay una clase `Pantry`. Los Aggregates se referencian por Id, no por objeto.

```mermaid
classDiagram
    class PantryItem {
        <<AggregateRoot>>
        +Guid Id
        +Guid OwnerId
        +Guid ProductId
        +PantryItemStatus Status
        +DateOnly ExpirationDate
        +decimal Quantity
        +string Unit
        +string Note
    }

    class PantryWarning {
        <<AggregateRoot>>
        +Guid Id
        +Guid PantryItemId
        +Guid OwnerId
        +PantryWarningType Type
        +DateOnly ExpirationDate
        +bool IsExpired
        +bool IsActive
    }

    class Product {
        <<AggregateRoot>>
        +Guid Id
        +string Barcode
        +string Name
        +string Brand
        +string ImageUrl
        +string Categories
        +string IngredientsText
        +string AllergenTags
        +string NutriScore
        +int NovaGroup
        +DateTime ExternalDataUpdatedAt
    }

    class UserPreference {
        <<AggregateRoot>>
        +Guid Id
        +Guid OwnerId
        +string WatchedAllergens
        +string WatchedIngredients
        +bool ShowAlerts
        +string ProfilePhotoUrl
    }

    %% Sin relaciones a propósito: no guarda usuario, producto ni texto buscado (regla de negocio 5)
    class ExternalApiCallLog {
        <<Entity>>
        +Guid Id
        +DateTime OccurredAt
        +ExternalCallOperation Operation
        +ExternalCallOutcome Outcome
        +int DurationMs
    }

    class ProductManager {
        <<DomainService>>
    }
    class ExpirationWarningManager {
        <<DomainService>>
    }
    class PreferenceWarningEvaluator {
        <<DomainService>>
    }

    PantryItem "*" --> "1" Product : referencia por ProductId
    PantryWarning "*" --> "1" PantryItem : referencia por PantryItemId
    ProductManager ..> Product
    ExpirationWarningManager ..> PantryItem
    ExpirationWarningManager ..> PantryWarning
    PreferenceWarningEvaluator ..> UserPreference
    PreferenceWarningEvaluator ..> Product
```

Se identificaron tres Domain Services:

- **ProductManager** garantiza que no existan dos productos con el mismo código de barras. Esta regla requiere consultar el repositorio, por lo que no puede residir en el Aggregate Product.
- **ExpirationWarningManager** decide qué advertencias de vencimiento hay que crear a partir de los ítems de la despensa (lo usa el worker).
- **PreferenceWarningEvaluator** compara las preferencias de un usuario con los datos de un producto. No guarda nada: se calcula en cada consulta.

`ExternalApiCallLog` es una entidad aislada: registra cada llamada a Open Food Facts (operación, resultado, duración y momento) sin referencias a usuarios ni productos, para cumplir la regla de negocio 5. La escribe `ExternalCallRecorder` y la lee el resumen de métricas del administrador. Hereda de `Entity<Guid>` y no de `AuditedAggregateRoot` para que ABP no guarde automáticamente quién hizo la búsqueda.

## Invariantes
1. El valor numérico de una cantidad no puede ser negativo.
2. Un ítem activo no puede estar duplicado para el mismo usuario si tiene exactamente el mismo producto y la misma fecha de vencimiento; sus cantidades deben sumarse.
3. Solamente el usuario propietario puede modificar los ítems de su despensa.
4. No puede haber dos productos con el mismo código de barras.



