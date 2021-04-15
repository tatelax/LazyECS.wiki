Systems are used to **Create** entities, **Delete** entities, and **Add/Remove** components to entities. They also can contain your application's logic.

## Initialize

Initialize systems should be called at the start of the program (i.e. Start()/Awake()). By default, they are called in Start in the SimulationController but you could override that method in SimulationController to initialize them at a different time if you wish. This goes for all system types.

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

Update systems should be called every frame (i.e. Update()).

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

Event systems allow you to execute code only when a particular component/s is added or removed from a group. For example, you could have a system which only fires when a new PlayerComponent was added to an entity, such as when a player joins a server.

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
            });
            
            group.OnEntityAddedEvent += GroupOnOnEntityAddedEvent;
            group.OnEntityRemovedEvent += GroupOnOnEntityRemovedEvent;
            group.OnEntitySetEvent += GroupOnOnEntitySetEvent;
        }

        private void GroupOnOnEntitySetEvent(Entity entity)
        {
            Debug.Log($"Entity set! {entity.id}");
        }

        private void GroupOnOnEntityAddedEvent(Entity entity)
        {
            Debug.Log($"Entity added! {entity.id}");
        }

        private void GroupOnOnEntityRemovedEvent(Entity entity)
        {
            Debug.Log($"Entity removed! {entity.id}");
        }
    }
}
```
## Teardown

Teardown systems should be called when your program quits (i.e. OnDisable()).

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

Cleanup systems should be called after Update systems run. These systems can be used to remove entities you no longer need. It's better to remove entities during the Cleanup phase so that loops are not manipulated while being iterated.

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