There are two ways of creating automations. You can either use the `IAutomationRegistry` interface or write individual automations. This page covers the former. See [here](https://github.com/leosperry/ha-kafka-net/wiki/Automation-Types) for documentation on writing individual automations.

Use the `IAutomationRegistry` if you want to reuse automations for multiple places in your home. For example, you could write one automation to turn on lights when motion is detected or off when no motion is detected and reuse those automations for multiple sensors/lights.

See [here](https://github.com/leosperry/ha-kafka-net/blob/main/example/HaKafkaNet.ExampleApp/Automations/AutomationRegistry.cs) for an example of setting up a registry

# `IAutomationRegistry` interface
The `IAutomationRegistry` has two methods.
```
public interface IAutomationRegistry
{
    IEnumerable<IAutomation> Register(IAutomationFactory automationFactory);
    IEnumerable<IConditionalAutomation> RegisterContitionals(IAutomationFactory automationFactory);
}
```
At startup, the framework will look for all implementations and call the `Register` and `RegisterConditional` methods exactly once. Only one implementation is required, but you could have multiple if you want to structure your code by area or other strategy. The each method takes one parameter of type `IAutomationFactory` which you can use to create automations, or you can write your own `IAutomation` or `IConditionalAutomation` implementations. If you do write your own implementations, be sure to decorate them with them with the `ExcludeFromDiscoveryAttribute`. This will ensure they do not get erroneously added to your services collection at startup. If you need to inject other services into your automations that you intend to use with the registry, be sure that you first inject them into your registry so they can be available to construct other automations.

# `IAutomationFactory` interface
The `IAutomationFactory`, at the time of this writing only has two methods for constructing automations.
```
public interface IAutomationFactory
{
    IAutomation SimpleAutomation(
        IEnumerable<string> triggerEntities,
        Func<HaEntityStateChange, CancellationToken, Task> execute,
        EventTiming eventTimings = EventTiming.PostStartup);
    IAutomation ConditionalAutomation(
        IEnumerable<string> triggerEntities,
        Func<HaEntityStateChange, CancellationToken, Task<bool>> continuesToBeTrue,
        TimeSpan @for,
        Func<CancellationToken, Task> execute);
}
```
These can be used to construct automations documented [here](https://github.com/leosperry/ha-kafka-net/wiki/Automation-Types).
You can see an example of how to use them [here](https://github.com/leosperry/ha-kafka-net/blob/main/example/HaKafkaNet.ExampleApp/Automations/AutomationRegistry.cs).

It is the intention of this author to add more methods to the factory for things like motion triggered lights.

