Systems are organized inside of features.

_Example:_
```csharp
public class FooFeature : Feature
{
    public override void Setup()
    {
        Systems = new LazyECS.Systems()
            .Add(new TestInitializeSystem())
            .Add(new TestUpdateSystem())
            .Add(new TestTeardownSystem())
            .Add(new TestCleanupSystem());
    }
}
```