### This page is only up to date for V2. Updates coming soon.
Please see [Release Notes](https://github.com/leosperry/ha-kafka-net/releases/tag/v3.0.0) for upgrading your V2 instance.

There are two ways of creating automations. You can either use the `IAutomationRegistry` interface or write individual automations. This page covers the former. See [here](https://github.com/leosperry/ha-kafka-net/wiki/Automation-Types) for documentation on writing individual automations.

Use the `IAutomationRegistry` if you want to reuse automations for multiple places in your home or quickly create simple automations. For example, you could write one automation to turn on lights when motion is detected or off when no motion is detected and reuse those automations for multiple sensors/lights.

See [here](https://github.com/leosperry/ha-kafka-net/blob/main/example/HaKafkaNet.ExampleApp/Automations/AutomationRegistry.cs) for an example of setting up a registry

# `IAutomationRegistry` interface
The `IAutomationRegistry` has two methods.
```
public interface IAutomationRegistry
{
    IEnumerable<IAutomation> Register();
    IEnumerable<IConditionalAutomation> RegisterContitionals();
}
```
At startup, the framework will look for all implementations and call the `Register` and `RegisterConditional` methods exactly once. Only one implementation is required, but you could have multiple if you want to structure your code by area or other strategy. By injecting an `IAutomationFactory` and/or an `IAutomationBuilder` into your registry, you can create automations as described below. 

Alternatively, you can write your own `IAutomation` or `IConditionalAutomation` implementations and construct them in your registry. If you do write your own implementations, be sure to decorate them with them with the `ExcludeFromDiscoveryAttribute`. This will ensure they do not get erroneously added to your services collection at startup. If you need to inject other services into your automations that you intend to use with the registry, be sure that you first inject them into your registry so they can be available to construct other automations. A common object to inject into your registry for this purpose would be the `IHaServices` object.

# `IAutomationFactory` interface
The `IAutomationFactory`, has two methods for constructing automations where you can specify their behavior, and it has a few methods for creating prebuilt automations for controlling lights based on motion sensors.
```
public interface IAutomationFactory
{
    IHaServices Services { get; }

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
These can be used to construct [automations]((https://github.com/leosperry/ha-kafka-net/wiki/Automation-Types)).
You can see an example of how to use them [here](https://github.com/leosperry/ha-kafka-net/blob/main/example/HaKafkaNet.ExampleApp/Automations/LightOnRegistry.cs).

You could also write extension methods of the Automation Factory and call them in your registry. The interface includes a reference to `IHaServices` for your convenience.

# `IAutomationBuilder` interface
The automation builder allow for quickly creating automations using a fluent syntax. It has 4 methods for creating automations.

```
public interface IAutomationBuilder
{
    SimpleAutomationBuildingInfo CreateSimple(bool enabledAtStartup = true);
    SimpleAutomationWithServicesBuildingInfo CreateSimpleWithServices(bool enabledAtStartup = true);
    ConditionalAutomationBuildingInfo CreateConditional(bool enabledAtStartup = true);
    ConditionalAutomationWithServicesBuildingInfo CreateConditionalWithServices(bool enabledAtStartup = true);
}

```
Two are for creating simple `IAutomation` and two are for creating `IConditionalAutomation`. Those types are described [here](https://github.com/leosperry/ha-kafka-net/wiki/Automation-Types). For each type there two methods: 1 with services and 1 without. The difference being that you can choose to have the `IHaServices` injected into the call back methods or not. If you inject the `IHaServices` or other interfaces into your registry yourself, you can call the methods without services injected. It's a subtle difference, but it may make your code more readable.

Each of these methods will return some version of a `AutomationBuildingInfo` object, which in turn has extension methods for setting up the automation. Depending on the method you call, you will have different options for setting up the automation. 

Many of the extension methods are completely optional for setting up things like meta data to display on your dashboard. These methods will have defaults. For example, if you omit the `WithName` method, it will default to the type name of the automation.

Some methods are required. For simple automations, you must call `WithExecution`. For conditional automations, you must call `When` and `Then`.

For all automations created with the builder, you must call the `Build` method which will construct your automation with all the options you provided.

Here's just one example of how you could use a builder.
```
    _builder.CreateConditional(false)
        .WithName("Office Light Off When No Motion")
        .WithDescription("from builder")
        .WithTriggers(OFFICE_MOTION)
        .When(stateChange => stateChange.New.State == "off")
        .ForMinutes(5)
        .Then(ct => _services.Api.LightTurnOff(OFFICE_LIGHT, ct))
        .Build();
```
In this example the `IHaServices` object named `_services` had been injected into the constructor.


