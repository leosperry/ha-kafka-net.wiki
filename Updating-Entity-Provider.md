There are times in an automation where you want to take action based on the state of an entity that is not the triggering entity. For example:
* When motion is detected
* Based on illuminance levels
* Set light brightness

In these cases, it can be convenient to hold on to the state of an entity in memory so that you do not need to fetch it from the cache or API. Instead of calling the `IHaEntityProvider` or creating a separate automation to track the state of the second entity, inject an `IUpdatingEntityProvider` into your automation, registry, or service.

Here is a simple example to get you started:
``` csharp
using HaKafkaNet;
using System.Text.Json;

namespace HaKafkaNet.ExampleApp.Automations;

public class UpdatingEntityRegistry : IAutomationRegistry
{
    readonly IAutomationBuilder _builder;
    readonly IHaApiProvider _api;
    readonly IHaEntity<float?, JsonElement> _illuminationSensor;

    public UpdatingEntityRegistry(IUpdatingEntityProvider updatingEntityProvider, 
        IAutomationBuilder builder, IHaApiProvider api)
    {
        this._builder = builder;
        this._api = api;

        this._illuminationSensor = updatingEntityProvider.GetFloatEntity("sensor.illumination_sensor");
    }

    public void Register(IRegistrar reg)
    {
        reg.Register(_builder.CreateSimple()
            .WithName("Turn On Light")
            .WithTriggers("binary_sensor.motion_sensor")
            .WithExecution(async (sc, ct) => {
                if (sc.ToOnOff().New.IsOn() && _illuminationSensor.State < 100)
                {
                    await _api.TurnOn("light.my_light");
                }
            })
            .Build());
    }
}
```

## Caution
Two notes of caution about entities returned by the `IUpdatingEntityProvider`:
* They will remain in memory for the lifetime of the application. 
* They have blocking operations to update automatically in a thread safe way. 

Therefore, restraint should be used. It is not recommended to use updating entities for all entities in your installation. 

To relieve potential side-affects, the following are also true about updating entities.
* Only one instance of an updating entity per ID will be constructed
* Updates, while blocking, are performed on a separate thread during message handling.
* Updates to entities are completed prior to running any automation they may trigger.


