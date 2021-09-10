The simulation controller is the single entry-point to your entire program. This makes onboarding much easier and managing your code as it scales. All of your ECS related code can be accessed from this one file.

You will only ever have 1 simulation controller. The Simulation Controller derives from MonoBehaviour. It should be added as a component to a GameObject in your scene.

Create a class, inherit from SimulationController and initialize your worlds in that class.

_Example_:

```csharp
using LazyECS;

public class MainSimulationController : SimulationController
{
    protected override void Awake()
    {
        base.Awake();

        InitializeWorlds(new IWorld[]
        {
            new MainWorld()
        });
    }
}
```

