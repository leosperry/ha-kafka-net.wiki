The `IHaServices` is a convenient way to get access to Home Assistant functionality. It can be injected into your automations or `IAutomationRegistry` implementations.
```
public interface IHaServices
{
    public IHaApiProvider Api { get; }
    public IHaStateCache Cache { get; }
    public IHaEntityProvider EntityProvider { get; }
}
```

## `IHaStateCache`
The cache is used by the framework in a Kafka message to cache all states reported by Home Assistant. Often times in your automations, you want them triggered by one entity and inspect the data of another. For example, you may want to trigger on a motion sensor, but inspect a light to see if it is on or check its current brightness. It has two methods for retrieving entity states.
```
public interface IHaStateCache
{
    Task<HaEntityState?> Get(string id, CancellationToken cancellationToken = default);
    Task<HaEntityState<T>?> Get<T>(string id, CancellationToken cancellationToken = default);
}
```
State objects in Home assistant have both a `State` property and an `Attributes` property for determining an entity's state. Often times, you can simply inspect the `State` property such as discovering if a contact sensor is open or closed. For those cases you can call the first method. The object returned to you will have its attribute types as a `JsonElement`. You could inspect the JSON, but another method is provided so that you don't need to.

If you need to inspect the `Attributes` property for information, such as determining the brightness or RGB levels of a light, call the second method with a stronly typed model type. It will deserialize the Atttributes element into your model.

See [here](https://github.com/leosperry/ha-kafka-net/blob/main/example/HaKafkaNet.ExampleApp/Automations/SimpleLightAutomation.cs) for an example.

## `IHaApiProvider`
The 'IHaApiProvider` gives you access to the RESTful api exposed by Home assistant. It has:
* Two methods for retrieving entity state like the `IHaState` cache does that work very similar. 
* One `CallService` method for calling any service exposed by home assistant
* Several specialty methods which internally call the `CallService` method. These can be very helpful for doing things like setting RGB values of lights.

See examples [here](https://github.com/leosperry/ha-kafka-net/blob/main/example/HaKafkaNet.ExampleApp/Automations/ConditionalAutomationExample.cs) and [here](https://github.com/leosperry/ha-kafka-net/blob/main/example/HaKafkaNet.ExampleApp/Automations/SimpleLightAutomation.cs)

## `IHaEntityProvider`
The `IHaEntityProvider` wraps both the cache and the API. First, it will attempt to retrieve an entity state from the cache. If the entity was not in the cache or the cache threw an exception, it will fall back to calling the API.

Here is a scenario where you would want to use `IHaEntityProvider` instead of the cache.
* You have an entity that is constantly reporting state and is very noisy.
* To remedy the extra load, in your Home Assistant `configuration.yml` where you set up the Kafka integration, you filter the entity out.
* Occasionally, you need to get the state of the entity for an automation.
In the case described above, you could use the `IHaApiProvider` or the `IHaEntityProvider` to retrieve the state.
```
public interface IHaEntityProvider
{
    Task<HaEntityState?> GetEntityState(string entity_id, CancellationToken cancellationToken = default);
    Task<HaEntityState<T>?> GetEntityState<T>(string entity_id, CancellationToken cancellationToken = default);
}
```
