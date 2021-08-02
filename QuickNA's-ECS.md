QuickNA comes with a built-in Entity Component System (ECS) you can leverage to quickly design and build games.

If you don't know what an ECS is, read [this page](https://github.com/Trivaxy/QuickNA/wiki/Entity-Component-Systems), then come back here.

This page documents how to use QuickNA's ECS (+ extra technical info about how it works).

# Playground
A playground is an object that holds entities, stores their components and groups them up for you - it's the heart of QuickNA's ECS. You can have as many playgrounds as you want, but QuickNA comes with a ready playground instance inside your main class that extends from `QGame`. 

# Entity
Entity is a struct that holds two things: the ID of the entity, and the ID of the playground the entity resides in. You cannot create entities on your own; you must ask a playground to create an entity for you using `Playground.NewEntity();`, which returns an entity ready to be used.

QuickNA treats any struct as a valid component. You can add components to entities using `Entity.Add`. If you add a component to an entity while it already contains a component of the same type, the original component is replaced with the new instance you pass in.
```cs
struct Position { public float X; public float Y; }
struct Velocity { public float X; public float Y; }
struct Rotation { public float Radians; }

Entity entity = Playground.NewEntity();
entity.Add(new Position() { X = 5, Y = 9 });
entity.Add(new Velocity() { X = -2, Y = 0 });
entity.Add(new Rotation() { Radians = 3.14f });

// or perhaps you like this syntax better
entity.Add<Position>(new() { X = 5, Y = 9 });
entity.Add<Velocity>(new() { X = -2, Y = 0 });
entity.Add<Rotation>(new() { Radians = 3.14f });
```

You can retrieve components in entities using `Entity.Get`.
```cs
// Using ref makes you able to modify the component, as a reference to it is returned
ref Position pos = ref entity.Get<Position>();

// No ref returns a copy of the component, meaning the original won't be changed
Velocity vel = entity.Get<Velocity>();

pos.X += vel.X;
pos.Y += vel.Y;
```

You can remove components from an entity using `Entity.Remove`.
```cs
entity.Remove<Rotation>();
```

You can check if an entity has a component using `Entity.Has`.
```cs
bool hasVelocity = entity.Has<Velocity>();
```

If you want to discard an entity, use `entity.Destroy`.
```cs
entity.Destroy(); // bye bye!
```

**Note**: In QuickNA, despawning an entity will free its components and its ID, making their slots reusable by another entity later on. This is never something that should concern you unless you're querying over every single entity and ignoring their components, as destroyed entities (that have not been re-used yet) will still be delivered by the query as entities with no components.

# GameSystem and Dispatcher
GameSystem is an abstract class you extend in order to create your own systems. Using `GameSystem`, you can implement your game logic.

GameSystems have a `Query` method that returns a set of entities that have the components you request. They also come with a `Playground` property that dictates what playground they belong to, which you can use to spawn entities from within the system.

```cs
public class MoveSystem : GameSystem
{
	protected internal override void Run()
	{
		foreach (Entity entity in Query<Position, Velocity>)
		{
			ref Position pos = ref entity.Get<Position>();
			Velocity vel = entity.Get<Velocity>();

			pos.X += vel.X;
			pos.Y += vel.Y;
		}
        }
}
```

You can use the generic `Query` with up to 4 component types. If you need more, you'll need to `Query` and pass in an `EntityDescription`.
```cs
public class BigSystem : GameSystem
{
    private static EntityDescription targetDescription = new EntityDescription()
        .With<Position>()
        .With<Rotation>()
        .With<Scale>()
        .With<Collider>()
        .With<Parent>();

    protected internal override Run()
    {
        foreach (Entity entity in Query(targetDescription))
        {
            // ...
        }
    }
}
```

To make your systems actually run, you must add them to a Dispatcher. Dispatchers handle running all your systems in the order that they were registered, and dispatchers must also be tied to a playground. QuickNA comes with a default dispatcher next to the default playground that you can register systems to, and it is also dispatched every game update on your behalf.
```cs
dispatcher.Add(new CollisionSystem());
dispatcher.Add(new MoveSystem());
dispatcher.Add(new GameOverSystem());
dispatcher.Dispatch(); // Dispatchers call systems in order! CollisionSystem is ran first, then MoveSystem, then GameOverSystem
```

You can set systems to only run once when the dispatcher starts up using `Dispatcher.AddStartup`. The default dispatcher runs startup systems on your behalf. Startup systems, like normal systems, also run in the order they were registered.
```cs
dispatcher.AddStartup(new StatsInitializationSystem());
dispatcher.AddStartup(new ServerStartSystem());
dispatcher.AddStartup(new LevelSetupSystem());
```

# Internals
You don't need to read this part, but if you're a nerd, it gives some insight on how QuickNA's ECS works.

(todo lol)