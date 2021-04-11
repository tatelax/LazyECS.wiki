Systems are organized inside of features.

_Example:_
```csharp
public class TestFeature : Feature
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