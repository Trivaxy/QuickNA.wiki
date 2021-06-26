# Entities
QuickNA's concept of entities are very simple. Any "thing" in your game is an entity, whether it be the player, a UI button, the title screen, and so on. Each entity has a numeric ID that uniquely identifies it. You don't have to worry about IDs yourself; only the `World` cares about them.

QuickNA has a base `Entity` class that you must derive from in order to create new definitions for entities, and there is no restriction on what you can put into them. The major thing you'll notice is that the `Entity` class has no `Update` function of the sorts - which is why Behaviors exist.

Entities can be spawned using `World.SpawnEntity` and removed with `World.KillEntity`. You can kill all entities with `World.KillAllEntities`.

If you need to a collection of all entities that derive from a certain type or implement a certain interface, you can query them using `World.QueryEntities<T>`, where `T` is the class/interface an entity derives from. For example:
```cs
foreach (ArrowEntity arrow in World.QueryEntities<ArrowEntity>())
{
    // do something with arrow
}
```
If you need to be extra specific, there is an extra overload that allows you to query entities that derive from 2 classes/interfaces.
```cs
foreach ((ArrowEntity arrow, IFlammable flammable) in World.QueryEntities<ArrowEntity, IFlammable>())
{
    // arrow and flammable both point to the same instance, you can do something with them
}
```
Do keep in mind that you most likely don't need to query entities yourself this way unless you need to - `QueryBehavior` is a behavior that queries entities for you every tick and allows you to update them as needed, and it is preferred.