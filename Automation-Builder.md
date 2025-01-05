`V11.1.3`

The automation builder provides methods for quickly writing automations. To use the automation builder, inject an `IAutomationBuilder` or `IStartupHelpers` (which has a `Builder` property) into any `IAutomationRegistry`. Here is a brief example.

``` csharp
    public void Register(IRegistrar reg)
    {
        var simpleAutomation = _builder.CreateSimple()
            .WithTriggers("switch.my_switch")
            .WithName("This is my simple automation")
            .WithExecution(async (stateChange, cancellationToken) => {
                // do work
                return;
            })
            .Build();

        reg.Register(simpleAutomation);
    }
```

The builder has several methods and overloads for creating Simple, Conditional, Schedulable, and Sun automations. 

When using a generic method, the state change passed to your `WithExecution` method will match appropriately. Each of these methods will return some version of the abstract `AutomationBuildingInfo` object, which in turn has extension methods for setting up the automation. Depending on the method you call, you will have different options for setting up the automation. 


``` csharp
public interface IAutomationBuilder
{
    SimpleAutomationBuildingInfo CreateSimple(bool enabledAtStartup = true);
    TypedAutomationBuildingInfo<Tstate, Tatt> CreateSimple<Tstate, Tatt>(bool enabledAtStartup = true);
    TypedAutomationBuildingInfo<Tstate, JsonElement> CreateSimple<Tstate>(bool enabledAtStartup = true) 
        => CreateSimple<Tstate, JsonElement>(enabledAtStartup);

    ConditionalAutomationBuildingInfo CreateConditional(bool enabledAtStartup = true);
    TypedConditionalBuildingInfo<Tstate, Tatt> CreateConditional<Tstate, Tatt>(bool enabledAtStartup = true);
    TypedConditionalBuildingInfo<Tstate, JsonElement> CreateConditional<Tstate>(bool enabledAtStartup = true) 
        => CreateConditional<Tstate, JsonElement>(enabledAtStartup);

    SchedulableAutomationBuildingInfo CreateSchedulable(bool reschdulable = false, bool enabledAtStartup = true);
    TypedSchedulableAutomationBuildingInfo<Tstate, Tatt> CreateSchedulable<Tstate, Tatt>(bool reschdulable = false, bool enabledAtStartup = true);
    TypedSchedulableAutomationBuildingInfo<Tstate, JsonElement> CreateSchedulable<Tstate>(bool reschdulable = false, bool enabledAtStartup = true) 
        => CreateSchedulable<Tstate, JsonElement>(reschdulable, enabledAtStartup);

    SunAutommationBuildingInfo CreateSunAutomation(SunEventType sunEvent, bool enabledAtStartup = true);
}
```
> See [Automation Types](https://github.com/leosperry/ha-kafka-net/wiki/Automation-Types) for detailed descriptions of each type.

There are also a handful of [prebuilt automations](https://github.com/leosperry/ha-kafka-net/blob/main/src/HaKafkaNet/Implementations/AutomationBuilder/PrebuiltExtensions.cs) you can create with the automation builder. Use these as inspiration for writing your own reusable automations. 



At a minimum, to create an automation with the builder, 
* Call one of the `Create` methods
* Specify one or more triggers
* Specify the execution
* Call `Build()`

> Note: depending on the `Create` method called, there may be other requirements. For example, any conditional automation requires you call the `When` method and one of the `For` methods to specify the duration.

Here is an example of creating a strongly-typed and durable automation.
``` csharp
        var typedDurable = _builder.CreateSchedulable<OnOff>()
            .WithTriggers("input_boolean.my_motion_sensor")
            .WithName("Turn off the lights when no one is around")
            .WithDescription("an optional description")
            .While(sc => sc.IsOff())
            .ForMinutes(30)            
            .WithExecution(ct => _services.Api.TurnOffByLabel("my_label", ct))
            .MakeDurable()
            .Build();
```
Notice that `ToOnOff()` did not need to be called because the state change is already typed appropriately.

## Methods
Below is a list of methods that extend various automation info objects returned by the builder. See [Automation Types](https://github.com/leosperry/ha-kafka-net/wiki/Automation-Types) for details of each type.

### Methods for all automation types
* Build - constructs the automation with all user specified settings. Must be called to use with the `IAutomationRegistrar` 
* WithName - sets the name of the automation. If you do not specify a name, one will be created for you.
* WithDescription - sets the optional description
* WithMode - sets the [mode](https://github.com/leosperry/ha-kafka-net/wiki/Parallelism-and-threads-in-automations) of the automation
* MakeActive - sets an automation to [active](https://github.com/leosperry/ha-kafka-net/wiki/Passive-vs-Active-automations)
* WithAdditionalEntitiesToTrack - Sets additional entities to track. See [System Monitor](https://github.com/leosperry/ha-kafka-net/wiki/System-Monitor) for more details.
* WithTimings - Sets the [timings](https://github.com/leosperry/ha-kafka-net/wiki/Event-Timings) of an automation. Note this will override `MakeDurable` and vice versa
* TriggerOnBadState - allows your automation to trigger if the state is "unknown" or "unavailable"

### Methods for any Delayable Automation (Schedulable or Delayable)
* For, ForMinutes, ForHours - specifies when a delayable automation should execute after the When/While returns true
* ShouldContinueOnError - Tells the framework what to return from `ContinuesToBeTrue` if an unhandled exception is thrown by user code.
* ShouldExecutePastEvents - Sets [ShouldExecutePastEvents](https://github.com/leosperry/ha-kafka-net/wiki/Automation-Types#shouldexecutepastevents) 

### Methods for Schedulable Automations
* While - Takes a lambda that returns a `bool` and accepts a `HaEntityStateChange` and `CancellationToken`. Indicates if the automation should be scheduled.
* GetNextScheduled - You should only use this method if not using the `While` and `For` methods. See [documentation](https://github.com/leosperry/ha-kafka-net/wiki/Automation-Types#getnextscheduled) for details.
* SetReschedulable - Sets [`IsReschedulable`](https://github.com/leosperry/ha-kafka-net/wiki/Automation-Types#isreschedulable)
* MakeDurable - makes an automation [durable](https://github.com/leosperry/ha-kafka-net/wiki/Durable-Automations)

### Methods for Conditional Automations
* When - Takes a lambda that returns a `bool` and accepts a `HaEntityStateChange` and `CancellationToken`. Indicates if the automation should be scheduled.