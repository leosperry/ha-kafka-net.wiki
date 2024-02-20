There are two ways of creating automations. You can either use the `IAutomationRegistry` interface or write individual automations. This page covers the former. See [Automation Types](https://github.com/leosperry/ha-kafka-net/wiki/Automation-Types) for documentation on writing individual automations.

Use the `IAutomationRegistry` when you want to reuse automations for multiple places in your home or quickly create simple automations using either builder or the factory. 

See [here](https://github.com/leosperry/ha-kafka-net/blob/main/example/HaKafkaNet.ExampleApp/Automations/LightOnRegistry.cs) for an example of setting up a registry.

# IAutomationRegistry
The `IAutomationRegistry` has one method, which accepts a single parameter of type `IRegistrar`
```
public interface IAutomationRegistry
{
    void Register(IRegistrar reg);
}
```
At startup, the framework will look for all implementations and call the `Register` method exactly once. Only one implementation is required, but you could have multiple if you want to structure your code by area or other strategy. By injecting an `IAutomationFactory` and/or an `IAutomationBuilder` into your registry, you can create automations as described below. 

Alternatively, you can write your own `IAutomation` or `IConditionalAutomation` implementations and construct them in your registry. If you do write your own implementations, be sure to decorate them with them with the `ExcludeFromDiscoveryAttribute`. This will ensure they do not get erroneously added to your services collection at startup. If you need to inject other services into your automations that you intend to use with the registry, be sure that you first inject them into your registry so they can be available to construct other automations. A common object to inject into your registry for this purpose would be the `IHaServices` object.

# IRegistrar
The registrar has several methods for registering your automations with overloads for registering single or multiple automations.
```
public interface IRegistrar
{
    void Register(IAutomation automation);
    void Register(IDelayableAutomation automation);
    void Register<T>(T automation, DelayEvaluator<T> delayEvaluator)
        where T : IDelayableAutomation;

    void RegisterMultiple(IEnumerable<IAutomation> automations);
    void RegisterMultiple(IEnumerable<IDelayableAutomation> automations);

    void RegisterMultiple(params IAutomation[] automations);
    void RegisterMultiple(params IDelayableAutomation[] automations);
    
    void RegisterMultiple<T>(IEnumerable<T> automations, DelayEvaluator<T> delayEvaluator)
        where T : IDelayableAutomation;
}
```
See [Automation Types](https://github.com/leosperry/ha-kafka-net/wiki/Automation-Types) for an in depth description of each. 

All automations created with either the factory or the builder can be registered with these methods.

# IAutomationFactory interface
The `IAutomationFactory`, has 3 methods for constructing automations based on the 3 main types of automations. It also has a methods for creating prebuilt automations for controlling lights based on motion sensors, and several for sun based automations.
```
public interface IAutomationFactory
{
    IHaServices Services { get; }

    SimpleAutomation SimpleAutomation(
        IEnumerable<string> triggerEntities,
        Func<HaEntityStateChange, CancellationToken, Task> execute,
        EventTiming eventTimings = EventTiming.PostStartup);

    ConditionalAutomation ConditionalAutomation(
        IEnumerable<string> triggerEntities,
        Func<HaEntityStateChange, CancellationToken, Task<bool>> continuesToBeTrue,
        TimeSpan @for,
        Func<CancellationToken, Task> execute);

    SchedulableAutomation CreateScheduled(
        IEnumerable<string> triggerIds, 
        GetNextEventFromEntityState getNextEvent,
        Func<CancellationToken, Task> execution,
        bool shouldExecutePastEvents = false,
        bool shouldExecuteOnError = false,
        EventTiming timngs = EventTiming.PostStartup
    );

    ConditionalAutomation EntityAutoOff(string entity_id, TimeSpan timeToLeaveOn);
    ConditionalAutomation EntityAutoOff(string entity_id, int minutes);
    LightOnMotionAutomation LightOnMotion(string motionId, string lightId);
    LightOnMotionAutomation LightOnMotion(IEnumerable<string> motionId, IEnumerable<string> lightId);
    LightOffOnNoMotion LightOffOnNoMotion(string motionId, string lightId, TimeSpan duration);
    LightOffOnNoMotion LightOffOnNoMotion(IEnumerable<string> motionIds, IEnumerable<string> lightIds, TimeSpan duration);
    SunDawnAutomation SunDawnAutomation(Func<CancellationToken, Task> execution, TimeSpan? offset = null, EventTiming timings = SunAutomation.DEFAULT_SUN_EVENT_TIMINGS, bool executePast = true);
    SunRiseAutomation SunRiseAutomation(Func<CancellationToken, Task> execution, TimeSpan? offset = null, EventTiming timings = SunAutomation.DEFAULT_SUN_EVENT_TIMINGS, bool executePast = true);
    SunNoonAutomation SunSNoonAutomation(Func<CancellationToken, Task> execution, TimeSpan? offset = null, EventTiming timings = SunAutomation.DEFAULT_SUN_EVENT_TIMINGS, bool executePast = true);
    SunDuskAutomation SunDuskAutomation(Func<CancellationToken, Task> execution, TimeSpan? offset = null, EventTiming timings = SunAutomation.DEFAULT_SUN_EVENT_TIMINGS, bool executePast = true);
    SunSetAutomation SunSetAutomation(Func<CancellationToken, Task> execution, TimeSpan? offset = null, EventTiming timings = SunAutomation.DEFAULT_SUN_EVENT_TIMINGS, bool executePast = true);
    SunMidnightAutomation SunMidnightAutomation(Func<CancellationToken, Task> execution, TimeSpan? offset = null, EventTiming timings = SunAutomation.DEFAULT_SUN_EVENT_TIMINGS, bool executePast = true);
}
```

You can also write extension methods of the Automation Factory and call them in your registry. The interface includes a reference to `IHaServices` for your convenience.

# IAutomationBuilder interface
The automation builder allows for quickly creating automations using a fluent syntax. It has 4 methods for creating automations.

```
public interface IAutomationBuilder
{
    SimpleAutomationBuildingInfo CreateSimple(bool enabledAtStartup = true);
    ConditionalAutomationBuildingInfo CreateConditional(bool enabledAtStartup = true);
    SchedulableAutomationBuildingInfo CreateSchedulable(bool reschdulable = false, bool enabledAtStartup = true);
    SunAutommationBuildingInfo CreateSunAutomation(SunEventType sunEvent, bool enabledAtStartup = true);
}

```
> Note: there are a few more methods in the interface for injecting services into callbacks. That functionality is deprecated and will not be supported in future versions. It is recommended to inject the `IHaServices` or other services into your `IAutomationRegistry` and call them when creating your automations.  

There are three methods for creating automations based on the [Automation Type](https://github.com/leosperry/ha-kafka-net/wiki/Automation-Types), and one for creating [Sun based automations](https://github.com/leosperry/ha-kafka-net/wiki/Sun-Automations). 

Each of these methods will return some version of the abstract `AutomationBuildingInfo` object, which in turn has extension methods for setting up the automation. Depending on the method you call, you will have different options for setting up the automation. 

Many of the extension methods are completely optional for setting up things like meta data to display on your dashboard. These methods will have defaults. For example, if you omit the `WithName` method, it will default to the type name of the automation.

Some methods are required. 
* For simple automations, you must call `WithExecution`. 
* For conditional automations, you must call `When` and `Then`.
* For schedulable automations, you must call `GetNextScheduled` and `WithExecution`
* For sun automations, you must call, `WithExecution` 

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


