QuickNA uses something called an Entity-Component-System, usually abbreviated as ECS.

ECS is an architecture frequently used in gamedev in place of something like object-oriented programming, where ECS favors composition over inheritance. It achieves this by separating data from behavior.

The first part of an ECS is entities. An entity is a thing in your game, and there's no restrictions on what it can be. Entities themselves are just unique identifiers, and you can store components in them.

Which brings us to the second part of an ECS: Components, which are simply data. You can add, remove and modify components in entities as you see fit.

```
+------------+    +------------+    +------------+
|   entity   |    |   entity   |    |   entity   |
--------------    --------------    --------------
|  Position  |    |   Health   |    |  UIButton  |
|  Velocity  |    |   Player   |    |  Position  |
+------------+    |    EXP     |    |  Draggable |
                  |  Position  |    +------------+
                  |  Velocity  |
                  +------------+

```
The last part of an ECS are Systems, which are methods or pieces of code that will query over all entities that have specific components, and then do something with them. Imagine that you want some entities to be able to move - you make a `Position` component and a `Velocity` component, where each just stores an `X` and `Y` value. You then proceed to spawn in some entities and add these two components to them. To finish things up, you create a system that queries over all entities that have a `Position` and `Velocity` component and then adds the velocity to the position.