There are two ways of creating automations. You can either use the [`IAutomationRegistry`](https://github.com/leosperry/ha-kafka-net/wiki/Automation-Registry) interface or write individual automations. This page covers the later of those two methods. When writing individual automations, simply create a class and implement one of the interface options below.

Currently, there are 2 main automation types:
# 1. `IAutomation`
This is the primary interface used to trigger all calls into your automations. It exposes 3 members.
```
public interface IAutomation
{
    virtual EventTiming EventTimings { get => EventTiming.PostStartup; }
    IEnumerable<string> TriggerEntityIds();
    Task Execute(HaEntityStateChange stateChange, CancellationToken cancellationToken);
}
```
You can add as many implementations of `IAutomation` as you need. All of them will be discovered at startup and will be registered as a singleton into the DI container. If you would like to have multiple instances of your automation, you must decorate your class with the `ExcludeFromDiscoveryAttribute` and register them via an `IAutomationRegistry`. Please see the topic on the right of this page for more information.
## `EventTimings`
By default, this is set to `EventTiming.PostStartup`. This means that when your application starts, your automation will not handle any state changes from before application startup. Internally, HaKafkaNet reviews all messages to ensure the latest state changes are reflected in the cache. You can also get access to these messages by implementing the `EventTimings` property in your automation. 

The `EventTiming` enumeration has several values for you to choose from. The most common value aside from `PostStartup` that you may use is `PreStartupPostLastCached`. This means that if event was not previously put into the cache, and it happened before your application started, the state change will be sent to your automation. In other words, if it was not previously handled by the famework, you will be notified. This could be beneficial for scenarios where you need to capture every envent. For example, if you have an automation that runs at sunset, and your application was down at sunset, upon restart, you can handle that event.

See [here](https://github.com/leosperry/ha-kafka-net/blob/main/example/HaKafkaNet.ExampleApp/Automations/AutomationWithPreStartup.cs) for an example of how to consume pre-startup events.

## `TriggerEntityIds`
All state changes for all entities with an ID that matches any of the ID's returned by this method will cause the `Execute` method of your automation to run, assuming the event timing matches as described above. This method will be called one time for each automation at start up.
## `Execute`
Finally, assuming the above conditions are true, the `Execute` method will be called with a `HaEntityStateChange` model and a `CancelationToken`. The state change object has 3 properties: `EntityId`, `Old`, and `New`. The Old and New properties represent the state of an entity at different points in time. The `New` property will always represent the current message being handled by the framework, and the `Old` will always represent what was previously stored in the cache. 
# 2. `IConditionalAutomation`
The conditional automation is intended to ensure a state remains constant for a duration of time before it is executed. The same rules for discovery at start up apply to `IConditionalAutomation` as do `IAutomation`. In other words, if you want to contruct multiple instances, you should decorate with the `ExcludeFromDiscoveryAttribute`. The interface exposes 4 members:
```
public interface IConditionalAutomation
{
    IEnumerable<string> TriggerEntityIds();
    Task<bool> ContinuesToBeTrue(HaEntityStateChange haEntityStateChange, CancellationToken cancellationToken);
    TimeSpan For{ get; }
    Task Execute(CancellationToken cancellationToken);
}
```
At the moment `IConditionalAutomation` does not handle pre-startup events. The `TriggerEntityIds()` method behaves exactly like in `IAutomation`. You interpret this interface as follows : 

If conditions continue to be X for Y amount of time, execute Z.
## `ContinuesToBeTrue`
Internally, HaKafkaNet wraps your `IConditionalAutomation` as an `IAutomation`. Whereas in the `IAutomation`, the `Execute` method was called for all state changes, in the `IConditionalAutomation` the `ContinuesToBeTrue` method is called. If the method ever returns false, the delayed execution is canceled.
## `For`
This represents the amount of time to delay execution after the first time that `ContinuesToBeTrue` does return true.
## `Execute`
When the `Execute` method is called, it happens at some amount of time after a state change occurred and there could have been multiple state changes during that time. Therefore, there is no single state change that relates to the execution and no `HaEntityStateChange` object is passed in. After this method executes, your automation will be in a state as if `ContinuesToBeTrue` had returned false. This means that as long as the condition remains true your automation could execute on an interval of the `For` time plus the time between state changes. If you do not want this behavior, it is recommended to internally track when `Execute` was called to have subsequent calls to `ContinuesToBeTrue` return false until some other condition occurs. (e.g. Motion was detected again or a light turned on)

See [here](https://github.com/leosperry/ha-kafka-net/blob/main/example/HaKafkaNet.ExampleApp/Automations/ConditionalAutomationExample.cs) for an example of using `IConditionalAutomation`
