The core of Fleks is the `World` which is the container for entities, components, systems and families. It is the object that you
need to update your systems.

To create a world simply call:

```Kotlin
val world = world {}
```

A world without any **system** doesn't make sense and that's why there is a lambda argument for the `world` DSL function
to configure it accordingly:

- Use `entityCapacity` to set the expected maximum amount of entities. The default value is 512. The purpose of this
  property is to initialize internal collections and arrays with a proper size for your game to avoid a lot
  of `Array.copy` calls in the background which are slow.
- Use `injectables` to register injectables to your world that can be accessed anywhere within a Fleks context or from outside via a `World` instance.
- Use `components` to register `ComponentHook`s.
- Use `families` to register `FamilyHook`s to your world.
- Use `systems` to add a system to your world. The order in which they are added is the order in which they are called
  when calling `world.update`. This block must come last in case you are using `ComponentHook`s or `FamilyHook`s (see below).

Here is an example that creates a world for 1000 entities with two systems, a ComponentHook for a Box2dComponent and one injectable:

```Kotlin
val w = world(entityCapacity = 1000) {
    injectables {
        add(b2dWorld)
    }

    components {
        onAdd(Box2dComponent) { entity, b2dCmp ->

        }
        onRemove(Box2dComponent) { entity, b2dCmp ->

        }
    }
	
    systems {
        add(MoveSystem())
        add(PhysicSystem())
    }
}
```