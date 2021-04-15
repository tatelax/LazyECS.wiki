Components are used to store data. All components have a __Set__ method and a __Get__ method. How you implement that is entirely up to you.

_Example (A component that stores a string value):_
```csharp
using LazyECS;

public class FooComponent : IComponent
{
    public string Value { get; private set; }
    
    public bool Set(object pos) {
        Value = (Vector3)pos;
        return true;
    }

    public object Get() => Value;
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