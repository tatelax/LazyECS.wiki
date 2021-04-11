# Concepts

| Entitas | LazyECS |
| ------------- | ------------- |
| Context | World |
| Feature | Feature |
| ExecuteSystem | UpdateSystem |
| InitializeSystem | InitializeSystem |
| CleanupSystem | CleanupSystem |
| TeardownSystem | TeardownSystem|
| ReactiveSystem | None* |
| VisualDebugger | WorldDebugger |

\* Instead, create an Execute system with a group. In the Execute() method, loop through the group of Entities. This is similar to how Entitas works behind the scenes.