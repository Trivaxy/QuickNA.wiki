# Tutorial on most of QuickNA
As described in the homepage, QuickNA is a wrapper around FNA. Its architecture is a bit of an odd mix between object oriented programming and entity-component systems.

This tutorial page will teach you the majority of what QuickNA does.

QuickNA is based upon two concepts: Entities and Behaviors.
- Entities are objects that have an ID. You extend from the base Entity class to create more complex entities with fields and properties. You'll notice that entities do not update on their own.
- Behaviors are essentially methods that run every tick in your game. To make your entities do things, you must create behaviors for them, and there can be different behaviors doing different things to an entity - this lets you separate logic in your game in a clear manner (and, in the future, mix & match behaviors).

What if I want an entity that moves and can respond to keyboard input? Well, code conveys more than English in less characters.

Start off by creating a class that derives from Entity:
```cs
public class MovingEntity : Entity
{
    public Vector2 Position;
    public Vector2 Velocity;

    public MovingEntity(Vector2 position, Vector2 velocity)
    {
        Position = position;
        Velocity = velocity;
    }
}
```
MovingEntity doesn't do anything on its own. Let's create a behavior for it:
```cs
public class MovingBehavior : QueryBehavior<MovingEntity>
{
    public void Update(MovingEntity entity)
    {
        Vector2 velocityChange = default;

        if (InputBehavior.IsKeyPressed(Keys.D))
            velocityChange.X = 3;
        else if (InputBehavior.IsKeyPressed(Keys.A))
            velocityChange.X = -3;

        if (InputBehavior.IsKeyPressed(Keys.W))
            velocityChange.Y = -3;
        else if (InputBehavior.IsKeyPressed(Keys.S))
            velocityChange.Y = 3;

        entity.Velocity = velocityChange;
        entity.Position += entity.Velocity;
    }
}
```
That's practically all the code we need. Just like in ECS, Entities themselves will not do anything except store data (instead of components, just fields and properties). You can have methods on an Entity too, but naturally it is up to behaviors to call them. It's generally better to have more logic in behaviors than in entities.

`InputBehavior` is actually a built-in behavior QuickNA has that is responsible for allowing you to respond to input easily.

To make your game rely on QuickNA, you must add references to FNA and the QuickNA dlls. Once that's done, you must create the main file for your game.

Instead of inheriting from FNA's `Game` class, you must inherit from QuickNA's `QGame` class.
```cs
public class MyGame : QGame
{
    public static Vector2 ScreenSize = new Vector2(600, 700);

    // You must create a constructor that calls the base QGame constructor
    // The QGame constructor sets up the window, GraphicsDeviceManager and sets the root content directory.
    public MyGame() : base((int)ScreenSize.X, (int)ScreenSize.Y, false, true) { }

    public static void Main(string[] args)
    {
        using (MyGame game = new MyGame())
            game.Run();
    }
}
```

Your game class will be able to override 3 new methods: `RegisterBehaviors`, `RegisterRenderLayers` and `RegisterLoaders`.

Right now, `RegisterBehaviors` is relevant. We can register our earlier `MovingBehavior` like so:
```cs
public class MyGame : QGame
{
    public static Vector2 ScreenSize = new Vector2(600, 700);

    public MyGame() : base((int)ScreenSize.X, (int)ScreenSize.Y, false, true) { }

    public static void Main(string[] args)
    {
        using (MyGame game = new MyGame())
            game.Run();
    }

    protected override void RegisterBehaviors()
    {
        World.RegisterBehavior(new MovingBehavior()); // Done! MovingBehavior will run every update.
    }
}
```
QuickNA's `World` class acts as the basis for most of your game's logic. It runs all behaviors, stores all entities, has methods for spawning, killing, querying them and so on.

## Drawing
Alright, now we have a `MovingEntity` class that represents entities which move, and we defined its respective behavior alongside it. How do we actually display the entity?

QuickNA hides FNA's `SpriteBatch` from direct access by you - everything is done through `RenderLayer`s.

A `RenderLayer` is basically a canvas that can be drawn on (for those familiar with the terminology, a wrapper over render targets). RenderLayers can be ordered explicitly, so for example, you can have a RenderLayer for your game's background, one in front of it for tiles, another one for particles, etc.

Just like with behaviors, you must create RenderLayers yourself and register them when your game loads. It's actually simple... if not for the obnoxiously long constructor, but QuickNA is all about giving you control.

This is where `RegisterRenderLayers` becomes relevant. Let's make one layer for our moving entities and register it.
```cs
public class MyGame : QGame
{
    public static Vector2 ScreenSize = new Vector2(600, 700);
    public static RenderLayer MainLayer; // Our RenderLayer

    public MyGame() : base((int)ScreenSize.X, (int)ScreenSize.Y, false, true) { }

    public static void Main(string[] args)
    {
        using (MyGame game = new MyGame())
            game.Run();
    }

    protected override void RegisterBehaviors()
    {
        World.RegisterBehavior(new MovingBehavior());
    }

    protected override void RegisterRenderLayers()
    {
        MainLayer = new RenderLayer(
                SpriteSortMode.Deferred,
                BlendState.AlphaBlend,
                SamplerState.PointClamp,
                DepthStencilState.Default,
                null,
                null,
                null,
                Matrix.Identity,
                Color.Black,
                1200,
                800,
                GraphicsDevice
                );

        RenderRegistry.RegisterLayer("Main", MainLayer); // Done! Our layer is now functional
    }
}
```
You'll notice we pass in a name, `"Main"`, when we register our RenderLayer. That name is the unique name to register it with, and it is used when registering RenderLayers after or before other layers, for example, we can register a tile layer behind the main layer like so:
```cs
RenderRegistry.RegisterLayerBehind("Tiles", TileLayer, "Main");
```
There is also a respective `RegisterLayerAfter` method.

**Make sure to store a reference to your RenderLayers somewhere.** The RenderRegistry will not expose registered layers.

Now that we have a RenderLayer, we need to load the sprite for our moving entities. For this demonstration I'll just use a 70x70 white square titled `Square.png` within the `Content` directory next to our game executable.

## Loading content
QuickNA comes with a simple asset loading system you can leverage. The loading system is based on objects called Loaders, which listen to specific file extensions in your content directory, and spit out an asset for each matched file.

For example, QuickNA automatically registers a loader that loads `Texture2D` objects from `.png` files and stores them. This means that our `Square.png` is already being automatically loaded by QuickNA, but how do we access it? The answer is `Assets<T>`. It is a generic class which stores items of the type `T`, allowing you to retrieve them by key, and to add new assets to it. QuickNA automatically loads all png files into `Assets<Texture2D>`, with each entry having its file name without the extension as a key.

In other words, we can get our texture using `Assets<Texture2D>.Get("Square")`. Neat, right? It required basically no effort on our part. There's even a built in loader that loads all `.wav` files into `Assets<SoundEffect>`.

P.S. The loading system is extensible. You can define and register your own loaders, but that's something we'll cover later.

P.P.S The loading system in QuickNA supports hot asset reloading! If you modify `Square.png` on disk while the game is running, the loading system detects the change and reloads the texture, so the changes immediately appear.

## Drawing
Drawing is super simple. `Entity` contains one overridable method, `Draw`, which we will use. 

Let's move back to our `MovingEntity` class and make it draw:
```cs
public class MovingEntity : Entity
{
    public Vector2 Position;
    public Vector2 Velocity;

    public MovingEntity(Vector2 position, Vector2 velocity)
    {
        Position = position;
        Velocity = velocity;
    }

    public override void Draw()
    {
        MyGame.MainLayer.Render(Assets<Texture2D>.Get("Square"), Position, null, Color.White, 0f, Vector2.Zero, 1f, SpriteEffects.None);
    }
}
```

# Testing it out
All we need to do now is to actually spawn in a `MovingEntity` into the world. We'll be a bit lazy here, and spawn it directly in `RegisterBehaviors`, but in practice you'd create a standalone behavior to handle your game's startup.

Move back to `MyGame.RegisterBehaviors` and add this code at the end:
```cs
World.SpawnEntity(new MovingEntity(ScreenSize / 2f, Vector2.Zero)); // Spawn a MovingEntity at the center of the window
```

And now, if you launch your game, you can see our little square moving around responding to keyboard input:

[![e0qqnbyEnKd22e21c6f5b5f4af.gif](https://s6.gifyu.com/images/e0qqnbyEnKd22e21c6f5b5f4af.gif)](https://gifyu.com/image/ASsg)

That's pretty much the majority of QuickNA in one page. There's other things to cover, but the source is well documented if you need anything. There'll probably be other pages soon.