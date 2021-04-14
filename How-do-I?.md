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
Group exampleGroup = mainWorld.CreateGroup(GroupType.All, new []
{
	typeof(PositionComponent),
	typeof(HelloComponent)
});
```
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
## Get all entities with a particular component

```csharp
List<Entity> entities = mainWorld.GetEntities<PlayerNameComponent>();
```
## Get all entities with a particular component with a particular value

```csharp
List<Entity> tatelaxEntities = mainWorld.GetEntities<PlayerNameComponent>("tatelax");
```