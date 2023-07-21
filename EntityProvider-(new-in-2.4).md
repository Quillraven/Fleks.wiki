`EntityProvider` is a new interface that got introduced in version 2.4 of Fleks. It provides a way to define your own ID creation for entities. This can be useful e.g. in network games where you want to synchronize and manage entity IDs across multiple clients.

Per default Fleks provides a recycling `EntityProvider` implementation which reuses entities that get removed from the world. This implementation gets automatically used if no other provider is specified. If you want to specify your own provider then you need to set it via the `entityProvider` function inside the `configureWorld` DSL block:

```kotlin
lass CustomEntityProvider(
    override val world: World
) : EntityProvider {
    // implementation omitted
}

fun main() {
    configureWorld {
        entityProvider { CustomEntityProvider(this) }
    }
}
```