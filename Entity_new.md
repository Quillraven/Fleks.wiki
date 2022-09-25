To create and add entities to a world use the `entity` function of the world. Let's create an entity with a `PositionComponent` and `SpriteComponent`:

```Kotlin
data class Position(
    var x: Float,
    var y: Float,
) : Component<Position> {
    override fun type() = Position

    companion object : ComponentType<Position>()
}

data class Sprite(
    var texturePath:String
) : Component<Sprite> {
    override fun type() = Sprite

    companion object : ComponentType<Sprite>()
}

fun main() {
    val world = world {}

    val entity: Entity = world.entity {
        it += Position(5f, 5f)
        it += Sprite("texture.png")
    }
}
```

There might be situations where you need to execute a specific code when a component gets added or removed from an entity.
This can be done via a `ComponentHook` in Fleks. It is a function that gets executed within the context of the `World` of the entity that gets a specific component added or removed. Refer to the [World wiki](https://github.com/Quillraven/Fleks/wiki/World_new) for details on how to register a `ComponentHook`.

Here is an example of a hook that reacts on add/remove of a `Box2dComponent` and destroys the [body](https://libgdx.com/wiki/extensions/physics/box2d#objectsbodies)
when the component gets removed from an entity:

```Kotlin
class Box2dComponent : Component<Box2dComponent> {
    lateinit var body: Body

    override fun type() = Box2dComponent

    companion object : ComponentType<Box2dComponent>() {
        val onAdd: ComponentHook<Box2dComponent> = { entity, b2dCmp ->
            b2dCmp.body = b2dWorld.createBody( /* body creation code omitted */)
            b2dCmp.body.userData = entity
        }

        val onRemove: ComponentHook<Box2dComponent> = { entity, b2dCmp ->
            b2dCmp.body.world.destroyBody(b2dCmp.body)
            b2dCmp.body.userData = null
        }
    }
}

fun main() {
    val b2dWorld = com.badlogic.gdx.physics.box2d.World()
    val world = world {
        injectables {
            add(b2dWorld)
        }

        components {
            // register hooks
            onAdd(Box2dComponent, Box2dComponent.onAdd)
            onRemove(Box2dComponent, Box2dComponent.onRemove)
        }
    }
}
```