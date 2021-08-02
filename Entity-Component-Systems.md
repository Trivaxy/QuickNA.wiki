(If you know what an ECS is, you can skip this page and read [this one](https://github.com/Trivaxy/QuickNA/wiki/QuickNA's-ECS))

In game development, there's a lot of different architectures you can go with that dictate how your game is structured. One of the most common is OOP, or object-oriented programming. For some games, OOP is very intuitive as game objects can extend other game objects to form an "is a" relationship. It's natural to say that an `Arrow` is a `Projectile`, which is in turn an `Entity`.

As your game grows and the amount of behaviors entities can exhibit in your game increases, you might notice that OOP starts falling a bit short. While this is usually circumventable by being smart about how you construct your inheritance tree, it's important you balance the time between developing your game and making sure the code behind it is sustainable.


Suppose you want to implement a ball that bounces - simple, we can make a `BouncingBall` that extends from `Ball` (let's just assume it exists) and make it reverse directions appropriately when it hits something. Now let's say we want an `AntiGravity` ball that is not affected by gravity, but we also want it to be bouncy. Do we modify `BouncingBall` and add an `AntiGravity` field? Actually, let's just add `AntiGravity` to the base `Ball` class. Ah, but what if we make more kinds of balls in the future that are antigravity, but are affected in different ways? Maybe one simply floats and doesn't respond to gravity, while the other rapidly accelerates away from the gravity source? Do we now need an extra field in `Ball` for that distinction? Wait a minute, why are we putting this stuff in `Ball` in the first place? Don't they belong in `Entity`? Oh jeez, my entity class is getting bloated!

We asked 5 questions in the span of one paragraph about how to implement our bouncing anti-gravity balls. You can likely end up with a nice-looking solution if you spend some time thinking, but this is a good time to showcase what an Entity Component System (abbreviated as ECS) is.

In an Entity Component System, entities can be anything in your game without restriction. Entities store components in them, which are absolutely nothing more than just data. Systems are methods or code that operate on entities that have specific components.

ECS can provide you with (in my opinion) a nicer solution to the issues we have above with implementing our balls. The code shown here uses QuickNA's ECS, but the principles demonstrated apply universally to other ECS frameworks.

First, we create an empty entity. Since it's empty, it's nothing more than just an identifier that uniquely identifies it.
```cs
Entity ball = Playground.NewEntity();
```
`Playground` is a class where all the ECS stuff happens - they store entities, their components, group them up and let you iterate them efficiently. You can create playgrounds yourself but QuickNA provides a universal playground for convenience.

Our entity currently looks like this:
```cs
+------------------+
|  entity (ID: 0)  |
+------------------+
|                  |
+------------------+
```
Not very interesting. Let's add things to it.

Stuff that can be somewhere in the world as well as move around in it can have a `Position` component and a `Velocity` component. 
```cs
// Components are nothing more than just data. QuickNA demands that all components are structs.

struct Position
{
    public float X;
    public float Y;

    public Position(float x, float y)
    {
        X = x;
        Y = y;
    }
}

struct Velocity
{
    public float X;
    public float Y;

    public Velocity(float x, float y)
    {
         X = x;
         Y = y;
    }
}
```
Let's add 2 instances of these components to our entity:
```cs
ball.Add(new Position(10, 10));
ball.Add(new Velocity(5, 0));
```
Our entity now looks like this:
```cs
+------------------+
|  entity (ID: 0)  |
+------------------+
| Position(10, 10) |
|  Velocity(5, 0)  |
+------------------+
```
All we have to do now is make a system that actually moves entities that have a position and a velocity. We extend from the `GameSystem` class to do this.
```cs
public class MoveSystem : GameSystem
{
    protected override internal void Run()
    {
        // Look for entities that have a position and velocity, and add the velocity to the position
        foreach (Entity entity in Playground.Query<Position, Velocity>())
        {
            ref Position position = ref entity.Get<Position>();
            ref Velocity velocity = ref entity.Get<Velocity>();
           
            position.X += velocity.X;
            position.Y += velocity.Y;
        }
    }
}
```
That's it! Any entity that has a `Position` and `Velocity` component will now move. What about gravity? Let's make a new component for it that stores how strong the gravitational effect is. Let's also make an extra component called `AntiGravity` that states the entity should move away from the ground.
```cs
struct GravityForce
{
    public float Strength;
    
    public GravityForce(float strength) => Strength = strength;
}

struct AntiGravity { }
```
You'll notice `AntiGravity` is empty, and you'd probably be offput by it which is understandable, structs are supposed to store data! But in ECS, having empty "marker" components like this one is actually commonplace.

Let's add those components to our entity/ball:
```cs
ball.Add(new GravityForce(3));
ball.Add(new AntiGravity());
```
To make gravity do something, we can either modify our `MoveSystem`, or create a new `GravitySystem`. If we were to change our `MoveSystem`, we can check if each queried entity has a `GravityForce` component, and add it to the velocity if it is:
```cs
foreach (Entity entity in Playground.Query<Position, Velocity>())
{
     ref Position position = ref entity.Get<Position>();
     ref Velocity velocity = ref entity.Get<Velocity>();
           
     position.X += velocity.X;
     position.Y += velocity.Y;

     if (entity.Has<GravityForce>())
     {
         GravityForce gravity = entity.Get<GravityForce>();
         if (entity.Has<AntiGravity>())
             velocity.Y -= gravity.Strength;
         else
             velocity.Y += gravity.Strength;
     }
}
```
The above works completely fine. However, in ECS, one of the main goals is to decouple things as much as possible - so it's generally preferred to instead make the gravity handling its own system instead of the above code:
```cs
public class GravitySystem : GameSystem
{
    protected override internal void Run()
    {
        // Look for entities that have a velocity and a gravity force
        foreach (Entity entity in Playground.Query<Velocity, GravityForce>())
        {
            ref Velocity velocity = ref entity.Get<Velocity>(); // ref allows us to modify the component
            GravityForce gravity = entity.Get<GravityForce>();  // no ref gives us a copy of the component
            
            if (entity.Has<AntiGravity>())
                velocity.Y -= gravity.Strength;
            else
                velocity.Y += gravity.Strength;
        }
    }
}
```
You should be seeing a pattern by now. In ECS, you add components to entities, and systems affect entities that have certain components. This is actually another feature of ECS: Composition over Inheritance - an entity isn't defined by what it "is" like in OOP, it's defined by what makes it up (the components). Another cool thing about ECS is that it heavily promotes reusability, as you can mix and match different components to make entities do different things. By having many diverse components, you make implementing new things in your game much easier in the long run.

Our ball looks like this at the end:
```cs
+------------------+
|  entity (ID: 0)  |
+------------------+
| Position(10, 10) |
|  Velocity(5, 0)  |
|  GravityForce(3) |
|   AntiGravity    |
+------------------+
```
Don't want the ball to move? Remove its `Velocity`. Want a ball to be bouncy? Add a `Bounciness` Component. Maybe you'll like this approach better than spending more time in an OOP context figuring out where fields, classes and methods go.