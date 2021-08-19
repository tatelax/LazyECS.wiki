## Create an Entity

Entities are created as part of a world. Worlds can be accessed from your SimulationController singleton. You could also use dependency injection if you choose.

```csharp
Entity newEntity = MainSimulationController.Instance.Worlds[0].CreateEntity();
```
## Add a Component to an Entity

```csharp
newEntity.Add<PositionComponent>();
```
## Remove a Component from an Entity

```csharp
newEntity.Remove<PositionComponent>();
```
## Get a Component's Value
The exact syntax is up to how you decide to write your component class. The "Value" property exists in the PositionComponent class I wrote in this example.
```csharp
Vector3 pos = newEntity.Get<PositionComponent>().Value;
```
## Create a Group

* GroupType.All - The entities in the group must contain **ALL** of the components in the array.

* GroupType.Any - The entities in the group can contain **ANY** of the components in the array.

```csharp
Group exampleGroup = mainWorld.CreateGroup(GroupType.All, new HashSet<Type>
{
	typeof(PositionComponent),
	typeof(HelloComponent)
}, EventType.All, OnEntityUpdate);
```

* EventType.Added - Fire callback when component is **added** that matches the filters

* EventType.Set - Fire callback when component is **set** that matches the filters

* EventType.Removed - Fire callback when component is **removed** that matches the filters

* EventType.All- Fire callback when any of the above 3 happen

_Note_, there is an optional boolean parameter that allows you to skip checking for existing entities when the group is created. This can help increase performance if a group is created at runtime at some point and you don't wish to look at all of the existing entities, only the ones created after the group is created. By default, a group is always up to date with entities in a given world regardless of if they were created after or before the group was created.

## Iterate Entities in a Group
```csharp
foreach(Entity entity in exampleGroup.Entities)
{
    Debug.Log(entity);
}
```
## Check if an Entity has a Particular Component

```csharp
bool hasComponent = newEntity.Has<PositionComponent>();
```
## Get a world

```csharp
PlayerWorld playerWorld = (PlayerWorld)MainController.Instance.GetWorld<PlayerWorld>();
```
## Get a world's ID

```csharp
int playerWorldId = MainController.Instance.GetWorldId(PlayerWorld);
```
## Get all entities in a world

```csharp
List<Entity> playerWorldEntities = playerWorld.GetEntities();
```
## Get all entities in a world with a particular component

```csharp
List<Entity> entities = mainWorld.GetEntities<PlayerNameComponent>();
```
## Get all entities in a world with a particular component with a particular value

```csharp
List<Entity> tatelaxEntities = mainWorld.GetEntities<PlayerNameComponent>("tatelax");
```