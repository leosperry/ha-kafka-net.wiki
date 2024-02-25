One of the advantages HaKafkaNet has over other integrations is that, because it uses Kafka, you can be assured that, at startup, your application can be aware of states for all Home Assistant entities. Additionally, for delayed or scheduled automations, it can even handle missed events and make sure states of entities are set appropriately. It does this by reading a compacted topic from the beginning. This also means that it can lead to some interesting interactions where your automations are concerned. This page will outline all the various edge cases you may encounter.

It is important to understand how the `EventTiming` enumeration is used to handle events in relation to your automations. Each state change will be associated with exactly one value from the enumeration. Your automations can listen for any combination of values.

By default, most automations only listen to events where the timing is set to `EventTiming.PostStartup`. So, for example, when you have an automation to turn on a light based on a motion/presence sensor, the light will only turn on at the moment motion is detected. Events in this scenario that happened before startup will not be handled.

You can however set the `EventTimings` property of your automations to any value. For example, the `SunAutomation` abstract class defines a constant which is used as default for all [sun based automations](https://github.com/leosperry/ha-kafka-net/wiki/Sun-Automations):
```csharp 
    public const EventTiming DEFAULT_SUN_EVENT_TIMINGS = 
        EventTiming.PostStartup | EventTiming.PreStartupSameAsLastCached | 
        EventTiming.PreStartupPostLastCached | EventTiming.PreStartupNotCached;
```

This is done to aid you in making sure any sun-based automations are appropriately scheduled. Let's say for example that you had an automation scheduled to turn on a light at sunset. However, you stopped your application just before sunset and restarted it just after. In this case, if your automation was set to `EventTiming.PostStartup`, it would miss the event and light would remain off. By listening for pre-startup events, your automation can ensure that the light is appropriately turned on.

> Note: If your application was down for more than 12 hours, and Kafka topic compaction has not run, there could be events of multiple related events stored in the Kafka topic that your application could attempt to handle. e.g. Sunrise and Sunset, or solar Noon and solar Midnight. In which case, given the above example, a light may turn on then off or vice versa.

Here is the `EventTiming` enumeration as defined by the framework.
```csharp 
[Flags]
public enum EventTiming
{
    /// <summary>
    /// There is no corresponding cache entry for the state currently being handled
    /// </summary>
    PreStartupNotCached =           0b000001,
    /// <summary>
    /// State currently being handled happened before the most recent cach entry
    /// </summary>
    PreStartupPreLastCached =       0b000010,
    /// <summary>
    /// State currently being handled matches the most recent cache entry
    /// </summary>
    PreStartupSameAsLastCached =    0b000100,
    /// <summary>
    /// State currently being handled does not match the most recent cache entry, but occurred simultaneously with the cached entry
    /// (extreme edge case)
    /// </summary>
    PreStartupSameTimeLastCached =  0b001000,
    /// <summary>
    /// State currently being handled happened after the most recent cach entry
    /// </summary>
    PreStartupPostLastCached =      0b010000,
    /// <summary>
    /// Event happened after startup (may or may not be cached)
    /// </summary>
    PostStartup =                   0b100000,
    /// <summary>
    /// Primarily used for schedulable events that need to survive restarts 
    /// </summary>
    Durable =                       0b110101,
    /// <summary>
    /// When IAutomation.EventTiming is set to this value, all events will be passed to the IAutomation
    /// </summary>
    All =                           0b111111
}
```
## Druable
The durable entry is intended for schedulable automations to be [durable](https://github.com/leosperry/ha-kafka-net/wiki/Durable-Automations) (survive restarts).



