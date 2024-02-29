When it comes to automations, there are a myriad ways you may want to schedule them. A lot of the time, your automations will respond to state changes immediately, and so little extra effort is needed. The schedule is "run right now". However, things are not always so straight forward. This page covers most of things you should consider when scheduling automations.

# Pre-startup
This is a brief precautionary topic. HaKafkaNet allows you to respond to events that occurred before starting via reading Kafka topics. When evaluating how your automations are scheduled, keep in mind that, if you are handling pre-startup events, extra care is needed. For example, if you told the automation to run X number of minutes after the state change, and you told your automation to handle pre-startup events, you may end up with unexpected flickering of lights or other devices.

# Regular schedules
HaKafka was built specifically to handle state changes. Sometimes you may want to run automations on a regular schedule, for example: every day at 7am. HaKafkaNet does not handle this scenario directly; it responds to state changes. For this kind of schedule you have a few options. First, Home Assistant offers a few helper entities, specifically the "Schedule" helper and the "Times of the Day Sensor". You can set up these helpers in Home Assistant, and they will fire state changes that you can respond to.
> Note: Future versions may add regularly scheduled automations. Requirements for such a system are being determined. 
 
> Note: the "Date and/or time" helper does not fire state changes at the appointed time. It acts more like a variable. Because it is set for a specific time and/or date, and does not change by itself, it won't change at the scheduled time, and therefore does not trigger a state change, which means it is not usually suitable for triggering automations. You can of course read the value of one of these helpers through the API. If the time and/or date of the sensor does change for any reason, then it will trigger a state change.

Alternatively, if you want to handle schedules completely in code, consider using one of the many scheduling libraries out there such as [Coravel](https://docs.coravel.net/Scheduler/). If you choose that route, you can still inject the `IHaServices` interface from HaKafkaNet in your scheduled tasks.

Another option is to take advantage of the fact that the `sun.sun` entity in Home Assistant sends state changes periodically throughout the day. You won't know exactly when it will run, but it will run several times throughout the day/night. You can then use this state change to check another value, _e.g. a "Date and/or time" helper_ and schedule something.

# Delayed
HaKafkaNet offers you 2 ways to schedule automations directly via either the `IConditionalAutomation` or the `ISchedulableAutomation` interfaces. For both of these cases, internally it uses a simple `Task.Delay()` mechanism. At most, automations like this will have 1 instance of a delay per instance of your automation.
> Note: Per Microsoft documentation, the `Task.Delay()` method can only be delayed for a maximum of just over 49 days. Hopefully, that shouldn't be an issue for you. In cases like that, I would recommend using one of the helper entities above. If it is for a calendar integration, where events could be more spread out, you could potentially have something that runs on a schedule to check for events. 

# Time Delayed
Often you want to do things like automatically turn off a light when it has been on for X minutes. For these scenarios, use the `IConditionalAutomation`.
> Note: The `IConditionalAutomation` interface does not create [durable](https://github.com/leosperry/ha-kafka-net/wiki/Durable-Automations) automations, and is best for short, non-critical automations.

# Specific Time
When a state change contains information about when to schedule something, use the `ISchedulableAutomation` interface. 
> Note: You can use this automation type to make delayed automations [durable](https://github.com/leosperry/ha-kafka-net/wiki/Durable-Automations) by using the `LastUpdatedDate` property of an entity's state. The pre-built durable automations use this tactic.

# Other scenarios.
If none of the above options work for you, you could implement the `IDelayableAutomation` interface. This is the interface that both conditional and schedulable automations implement. It does come with it's own pitfalls. In this case, you can implement the abstract `DelayableAutomationBase` class. In order to register an automation of this type, you'll also need to provide a `DelayEvaluator<T>` to the Register method of the `IRegistrar` in your `IAutomationRegistry`

Finally, your last option is to implement the `IAutomation` interface directly. You have the most freedom with this option, but none of the complexities of scheduling will be handled for you.


