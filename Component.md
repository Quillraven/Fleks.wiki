## Defining components

A component requires the implementation of the generic `Component` interface which requires the implementation of a `type` function that returns a `ComponentType`.

A `ComponentType` is simply assigning a unique ID per type of component (**not per instance!**) which is needed by Fleks internally to optimize the performance by knowing which index of certain arrays to access. In Kotlin we can simply extend the unnamed companion object with the `ComponentType` abstract class. This allows for a fluent and intuitive API when working with entities and components. Here is an example of a position component:

```kotlin
data class Position(
    var x: Float,
    var y: Float,
) : Component<Position> {
    override fun type(): ComponentType<Position> = Position

    // this assigns the Position component a unique ID
    companion object : ComponentType<Position>()
}
```

## Removing the boilerplate with `@FleksComponent`

Every component needs the same three pieces of code: the `Component<T>` interface, the `type()` function and a companion object that is the `ComponentType<T>`. The optional [Fleks
compiler plugin](https://github.com/Quillraven/Fleks/tree/master/fleks-compiler-plugin) generats all of that for you. Just annotate the class with `@FleksComponent`:

```kotlin
@FleksComponent
data class Position(var x: Float, var y: Float)
```

The usage is identical to the manual version above. `Position` is still its own `ComponentType`, so `entity[Position]` etc. work as usual.

For a class annotated with `@FleksComponent` the plugin

1. makes the class implement `Component<Self>`,
2. adds a companion object that is a `ComponentType<Self>` if the class does
3. generates `override fun type()`, which returns the companion object.

Everything is generated at compile time. There is no reflection and no runtime dependency on the plugin, so it works for all Fleks targets, including JS/Wasm and TeaVM.

You can still add your own members:

```kotlin
@FleksComponent
class Health(var current: Float, val max: Float) {
    override fun World.onAdd(entity: Entity) {
        // lifecycle hooks work as usual
    }

    companion object {
        const val DEFAULT_MAX = 100f
        fun full() = Health(DEFAULT_MAX, DEFAULT_MAX)
    }
}
```

- A companion object that you wrote yourself becomes a `ComponentType<Self>` too and keeps all its members.
- If the companion already extends `ComponentType<Self>`, it is used as it is
- If you declare `type()` yourself, the plugin does not generate it (useful for components with multiple types, see below).
- Classes without the annotation are not touched, so you can migrate component by component.

**Limitations:** only non-generic classes are supported and it requires the K2 compiler.

### Setup

Add the plugin to the `build.gradle.kts` of the module that contains your components. Fleks itself is still required because it contains the annotation:

```kotlin
plugins {
    kotlin("jvm") version "2.4.21" // or kotlin("multiplatform")
    id("io.github.quillraven.fleks.compiler-plugin") version "0.1.3"
}

repositories {
    mavenCentral()
}

dependencies {
    implementation("io.github.quillraven.fleks:Fleks:2.16")
}
```

**IntelliJ IDEA:** in K2 mode, the IDE only loads its bundled compiler plugins by default, so the generated code is marked as an error in the editor (Gradle builds still work). To fix that, open *Help | Find Action... | Registry...*, disable `kotlin.k2.only.bundled.compiler.plugins.enabled`, restart the IDE and reload the Gradle project.

For more details, refer to the [plugin ReadMe](https://github.com/Quillraven/Fleks/blob/master/fleks-compiler-plugin/ReadMe.md).

### Alternative: Live Template

If you don't want to use the compiler plugin, a Live Template can save you some typing. In IntelliJ this is done via Settings -> Live Templates. I use e.g. the 'flekscomponent'
abbreviation in the editor to auto generate the component code:
![image](https://user-images.githubusercontent.com/93260/192156990-709e7c79-7f53-47ea-9eda-556c61aeca6f.png)

The Template text I am using is:
```kotlin
import com.github.quillraven.fleks.Component
import com.github.quillraven.fleks.ComponentType

class $FLEKS_COMPONENT$ : Component<$FLEKS_COMPONENT$> {
    override fun type() = $FLEKS_COMPONENT$

    companion object : ComponentType<$FLEKS_COMPONENT$>()
}
```

## Multiple types for the same component

It is also possible to use the same component for different purposes. E.g. let's imagine we have a Sprite component and want to distinguish between a foreground and background sprite. By implementing a more advanced `type` function we can achieve that. The example also illustrates the usage of `componentTypeOf` which is a convenience function to create a`ComponentType`:

```kotlin
data class Sprite(
    val background: Boolean,
    var path: String = "",
) : Component<Sprite> {
    override fun type(): ComponentType<Sprite> {
        return when (background) {
            true -> SpriteBackground
            else -> SpriteForeground
        }
    }

    companion object {
        val SpriteForeground = componentTypeOf<Sprite>()
        val SpriteBackground = componentTypeOf<Sprite>()
    }
}                                                                                                                                                     ```
                                                                                                                                                            ## Working with components
                                                                                                                                                            Here are examples of some base functionalities you can do with components and entities in a Fleks context (=world, system, family and family hooks):
                                                                                                                                                            ```kotlin
@FleksComponent
data class Position(var x: Float, var y: Float)

fun main() {
    val world = configureWorld { }

    // creating an entity with a position component
    val entity = world.entity {
        it += Position(3f, 4f)
    }

    // Start a Fleks context. This is only necessary if you are not within a system, family or hook.
    with(world) {
        // access and modify the position
        entity[Position].x = 5f
        // access in case you are not sure if an entity has a component or not
        entity.getOrNull(Position)?.let { position ->
            // ...
        }

        // Check if an entity has a position. There is also a 'hasNo' version.
        if (entity has Position) {
            // ...
        }
        // another way to check if a component is present
        if (Position in entity) {
            // ...
        }

        // modify an entity by removing its position component
        entity.configure {
            it -= Position
        }
    }
}
```
                                                                                                                                                            ### Helper functions outside of a Fleks context

To use the same syntax in helper functions outside a system, declare an `EntityComponentContext` as a [context parameter](https://kotlinlang.org/docs/context-parameters.html). A `World`, any system, and the `EntityCreateContext` and `EntityUpdateContext` all are such a context:
                                                       
```kotlin                                                                                                                                                   context(ctx: EntityComponentContext)
fun Entity.moveBy(dx: Float) {
    this[Position].x += dx
}

// usage
with(world) {
    entity.moveBy(2f)
}
```
                                                                                                                                                         
The available extensions are `get`, `getOrNull`, `contains`, `has`, `hasNo`, `configure`, `remove`, `isMarkedForRemoval`, `wasRemoved` and `getRef` for `Entity`, and the same set without `isMarkedForRemoval`, `wasRemoved` and `getRef` for `EntityRef`. Inside a Fleks context the regular member extensions take precedence, so there is no ambiguity.
                                                                                                                                                            ## Retiring component types
                                                                                                                                                            If component types come from code that gets unloaded at runtime (e.g. mods or hot reloading), the world would otherwise keep references to them. `retireComponentTypes` removes the given component types and tags from all entities and releases the world's references to them:

```kotlin
// all component types and tags that the world currently knows about
val types = world.componentTypesInUse()

world.retireComponentTypes(Position, Sprite.SpriteBackground)
```
                                                                                                                                                            Things to keep in mind:
- A retired type can be used again later, but a `ComponentsHolder` retrieved before must not be used anymore.
- `onRemove` of a component must not add a retired type again.
- A `Family` that uses a retired type is removed together with its hooks and must not be used anymore. Re-adding a system whose family was removed throws a `FleksSystemFamilyReclaimedException`.
- A family that a system still iterates is kept and its types stay listed by `componentTypesInUse`. A later call removes it once the system is removed.
- Calling it during a family iteration or while an entity is being created or configured throws a `FleksRetireComponentTypesException`.