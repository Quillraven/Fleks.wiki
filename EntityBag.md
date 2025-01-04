A bag is a common data structure in ECS world which is, in simple terms, a dynamic array. Fleks provides an `EntityBag` interface and a `MutableEntityBag` implementation. A [family](https://github.com/Quillraven/Fleks/wiki/Family) stores its entities internally also in a `MutableEntityBag` which can be accessed via `family.entities`.

The `EntityBag` provides a lot of common Kotlin collection functionality like iteration, filtering, mapping, association, etc..

Since Fleks 2.11 there is also an `EntityBagIterator` class that provides more convenience for iterating (back and forth and also in a loop) over a bag.
