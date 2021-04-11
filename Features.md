Systems are organized inside of features. They allow you to group your systems together to help your codebase scale as more functionality is added. This is their only functional purpose.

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