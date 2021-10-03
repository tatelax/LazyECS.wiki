A world is a way of grouping Entities together. Rather than have a massive pool of entities, you could create different worlds each with their own entities inside. For example, you might have some entities representing user input, another world representing ai, and another world representing player scores. This increases performance because you only need to loop through entities in a given world rather than a single massive pool of entities.

Features exist inside of a world.

_Example:_
```csharp
public class MainWorld : World
{
    public override void Initialize()
    {
        base.Initialize();

        Features = new Feature[]
        {
            new TestFeature()
        };
    }
}
```