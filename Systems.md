Systems are used to **Create** entities, **Delete** entities, and **Add/Remove** components to entities. They also can contain your application's logic.

## Initialize

Initialize systems are called at the start of the program (i.e. Start()/Awake()). By default, they are called in Start in the SimulationController but you could override that method in SimulationController to initialize them at a different time if you wish. This goes for all system types.

_Example:_
```csharp
using LazyECS;
using UnityEngine;

public class FooInitializeSystem : IInitializeSystem
{
    public void Initialize()
    {
        Debug.Log("Initialized!");
    }
}
```

## Update

Update systems are called every frame (by default in Unity's Update() loop).

_Example:_
```csharp
using LazyECS;
using UnityEngine;

public class FooUpdateSystem : IUpdateSystem
{    
    public void Update()
    {
        Debug.Log("Update!");
    }
}
```
## Event

Event systems are a sort of "catchall" system type which Lazy ECS will only construct. It won't call any functions inside your class. Generally, this is used when you want to create a Group and have an event subscriber for when that group changed, hence the name Event System. For example, you could have a group which only fires when a new PlayerComponent was added to an entity, such as when a player joins a server.

_Example:_
```csharp
using System;
using System.Collections.Generic;
using LazyECS;
using LazyECS.Entity;
using UnityEngine;

namespace Systems.Client
{
    public class ExampleEventSystem : IEventSystem
    {
        public ExampleEventSystem(IWorld world)
        {
            Group group = world.CreateGroup(GroupType.All, new HashSet<Type>
            {
                typeof(ExampleComponent)
            }, EventType.Added, OnEntityUpdate);
        }

        private void OnEntityUpdate(EventType _eventType, Entity _playerEntity, Type _component) {
            Debug.Log("An entity was added to our group!");
        }
    }
}
```
## Teardown

Teardown systems are called when your program quits (by default in OnDisable()).

_Example:_
```csharp
using LazyECS;
using UnityEngine;

public class FooTeardownSystem : ITeardownSystem
{
    public void Teardown()
    {
        Debug.Log("I tore down!");
    }
}
```

## Cleanup

Cleanup systems are called after Update systems run. These systems can be used to remove entities you no longer need. It's better to remove entities during the Cleanup phase so that loops are not manipulated while being iterated.

_Example:_
```csharp
using LazyECS;
using UnityEngine;

public class FooCleanupSystem : ICleanupSystem
{   
    public void Cleanup()
    {
        Debug.Log("I cleaned up!");
    }
}
```