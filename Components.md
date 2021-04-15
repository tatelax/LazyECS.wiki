Components are used to store data.

_Example (A component that stores a string value):_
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

_Example (A flag component that stores no value):_
```csharp
using LazyECS.Component;

public class ExampleFlagComponent : IComponent
{
    public bool Set(object value = null)
    {
        return true;
    }

    public object Get()
    {
        return true;
    }
}
```