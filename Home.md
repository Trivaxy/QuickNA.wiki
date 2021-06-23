# Tutorial on most of QuickNA
As described in the homepage, QuickNA is a wrapper around FNA. Its architecture is a bit of an odd mix between object oriented programming and entity-component systems.

QuickNA is based upon two concepts: Entities and Behaviors.
- Entities are objects that have an ID. You extend from the base Entity class to create more complex entities with fields and properties. You'll notice that entities do not update on their own.
- Behaviors are essentially methods that run every tick in your game. To make your entities do things, you must create behaviors for them, and there can be different behaviors doing different things to an entity - this lets you separate logic in your game in a clear manner (and, in the future, mix & match behaviors).


 