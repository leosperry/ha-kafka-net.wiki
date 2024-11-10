`V10.1`

There are times in an automation where you want to take action based on the state of an entity that is not the triggering entity. For example:
* When motion is detected
* Based on illuminance levels
* Set light brightness

In these cases, it can be convenient to hold on to the state of an entity in memory so that you do not need to fetch it from the cache or API. Instead of calling the `IHaEntityProvider` or creating a separate automation to track the state of the second entity, inject an `IUpdatingEntityProvider` into your automation, registry, or service.

It has several methods to retrieve strongly typed entities
``` csharp
public interface IUpdatingEntityProvider
{
    IUpdatingEntity<string, JsonElement> GetEntity(string entityId);

    IUpdatingEntity<Tstate, JsonElement> GetEntity<Tstate>(string entityId) where Tstate: class;
    IUpdatingEntity<Tstate, Tatt?> GetEntity<Tstate, Tatt>(string entityId)
        where Tstate : class
        where Tatt : class;
    
    IUpdatingEntity<Tstate?, JsonElement> GetValueTypeEntity<Tstate>(string entityId) where Tstate: struct;
    IUpdatingEntity<Tstate?, Tatt?> GetValueTypeEntity<Tstate, Tatt>(string entityId)
        where Tstate: struct
        where Tatt : class;
        
    IUpdatingEntity<Tstate, JsonElement> GetEnumEntity<Tstate>(string entityId)
        where Tstate: System.Enum;
    IUpdatingEntity<Tstate, Tatt?> GetEnumEntity<Tstate, Tatt>(string entityId)
        where Tstate: System.Enum
        where Tatt : class;   
}
```

> Note: Unlike other methods for getting access to entities, the `IUpdatingEntityProvider` is a bit more restrictive in the types you can specify. This is to help you account for entities entering into a bad state. See [Type Conversion](https://github.com/leosperry/ha-kafka-net/wiki/Updating-Entity-Provider/_edit#type-conversion) below. When not using one of the extension methods, the `GetValueTypeEntity()` method is likely what you will use most often.

# Extension Methods
Similarly to [Entity Provider Extension Methods](https://github.com/leosperry/ha-kafka-net/wiki/Entity-Provider-Extension-Methods) there are several extension methods provided to make it easier to get a typed version of the entity. 

# Snapshot
Because you have no control over when an updating entity gets updated, strange behavior could occur if it updates during execution of your automation. To prevent this kind of non-obvious behavior, updating entities have a `Snapshot()` method that captures the state at a moment in time.
> Note, the `Snapshot()` method could throw an exception if the entity is in a bad state. See [Type Conversion](https://github.com/leosperry/ha-kafka-net/wiki/Updating-Entity-Provider/_edit#type-conversion) below.

# Example
Here is a simple example to get you started:
``` csharp
using HaKafkaNet;
using System.Text.Json;

namespace HaKafkaNet.ExampleApp.Automations;

public class UpdatingEntityRegistry : IAutomationRegistry
{
    readonly IAutomationBuilder _builder;
    readonly IHaApiProvider _api;
    readonly IUpdatingEntity<float?, JsonElement> _illuminationSensor;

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
                if (sc.ToOnOff().New.IsOn() && _illuminationSensor.Snapshot().State < 100)
                {
                    await _api.TurnOn("light.my_light");
                }
            })
            .Build());
    }
}
```
The above example uses the `Snapshot()` method for completeness. In this example it is not required because the state is only being accessed once. However, if you are accessing properties of the updating entity more than once, use of the `Snapshot()` method is advised.

## Caution
Two notes of caution about entities returned by the `IUpdatingEntityProvider`:
* They will remain in memory for the lifetime of the application. 
* They have blocking operations to update automatically in a thread safe way. 

Therefore, restraint should be used. It is not recommended to use updating entities for all entities in your installation. 

To relieve potential side-affects, the following are also true about updating entities.
* Only one instance of an updating entity per ID will be constructed
* Updates, while blocking, are performed on a separate thread during message handling.
* Updates to entities are completed prior to running any automation they may trigger.



# Type Conversion
Type conversion for updating entities is handled differently from helper methods and strongly typed automations. The reason is that type conversion can fail if the entity becomes "unavailable" or if there is a breaking change in either Home Assistant or an integration you have enabled. Updates to this kind of entity happen on a thread outside the context of your code and therefore not visible to you. 

This is why the `IUpdatingEntityProvider` is a bit more restrictive in available types. Instead of always throwing an exception, most methods return types that are nullable, and the `State` property will be set to null instead. The one exception to this is for enums. For built-in types, this is ok because they expose both "Unknown" and "Unavailable" values.

>When creating custom enums to be used for the `State` property, it is recommended to have the first two values be "Unknown" and "Unavailable", otherwise exceptions can occur. 

Internally, the updating entity catches these failures. It tracks failures for both the `State` and `Attributes` properties separately. 
* Attempting to access the `State` property for an entity with a non-nullable value type will throw an exception if type conversion failed.
* Attempting to access the `Attributes` property if type conversion failed will throw an exception.

Calling the `Snapshot()` method for entities with either of the above true will also throw the same exception.


