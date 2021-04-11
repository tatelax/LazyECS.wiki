## Create an Entity

Entities are created as part of a world. Access the world you want to create the entity in by any means you choose, such as **Dependency Injection**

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
## Create a Group

* GroupType.All - The entities in the group must contain **ALL** of the components in the array.

* GroupType.Any - The entities in the group can contain **ANY** of the components in the array.

```csharp
Group fooGroup = mainWorld.CreateGroup(GroupType.All, new []
{
	typeof(PositionComponent),
	typeof(HelloComponent)
});
```
## Check if an Entity has a Particular Component

```csharp
gameEntity.Has<PositionComponent>();
```