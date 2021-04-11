Components are used to store data.

```csharp
using LazyECS;

public class FooComponent : IComponent
{
    public string Value { get; private set; }
    
    public void Set(Vector3 pos) {
        Value = pos;
    }
}
```