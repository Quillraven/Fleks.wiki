Sometimes, it will be necessary to debug your world. In this section you are going to learn more details about the internal structure of Fleks. Because of the efficient and performant way Fleks is storing data, it is a little bit tricky to understand where to find things. Luckily with version **1.6** it got way easier with the new `snapshot` and `snapshotOf` functions of the world. Let`s have a look at those first.

When you just want to see all your entities and their components you can call the `snapshot` function of your world like so:

```kotlin
val snapshot = world.snapshot()
```

This will return a map. The keys are the entities and the values are a list of components of an entity. Here is an example that shows a snapshot with an Entity 3 that has two components, a Move and a Position component. It also shows that there are in total 102 active entities:

![image](https://user-images.githubusercontent.com/93260/184113178-10553ff9-9f01-421d-9723-e7b11a444999.png)

Similar to the `snapshot` of the entire world, you can use the `snapshotOf` function to get the information of a single entity:

```kotlin
val eSnapshot = world.snapshotOf(Entity(3))
```

This will return the components of a specific entity. Here is an example of Entity 3 from above, which shows the Move and Position component:

![image](https://user-images.githubusercontent.com/93260/184114194-76dcd765-5707-41f6-921f-c37c254a38d5.png)

Those two functions should hopefully be sufficient for most of your debugging work. It is also possible to load a specific snapshot via the `loadSnapshot` function of the world:

```kotlin
world.loadSnapshot(snapshot)
```

This will clear any entities of your world and restore the provided snapshot.

## Further details

If the functionality described above is not sufficient then here is some more details. Let`s have a look at a world with 128 entities (active and recycled):

![image](https://user-images.githubusercontent.com/93260/184114990-03d00fb7-f156-4d32-af3e-57fad9b8073d.png)

You can see that there are three services in a world:
- SystemService: responsible for creating and updating systems.
- ComponentService: responsible for maintaining ComponentMapper and components.
- EntityService: responsible for maintaining entities.





