Entities, Systems, and Features exist inside of a world.

__Example:__
```csharp
public class MainWorld : World
{
    public override void Init()
    {
        features = new Feature[]
        {
            new TestFeature()
        };
    }
}
```