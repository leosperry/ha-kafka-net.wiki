`V11.1.3`

When it comes to automations, there are a myriad ways you may want to schedule them. Often, your automations will respond to state changes immediately, and so the schedule is "run right now". However, things are not always so straight forward. This page covers the things you should consider when scheduling automations.

# Pre-startup
This is a brief precautionary topic. HaKafkaNet allows you to respond to events that occurred before startup via reading Kafka topics. If you are handling pre-startup events, extra care is needed. For example, you can tell the automation to run X number of minutes after a state change, and quite often this is what you want; it is the basis of [durable](https://github.com/leosperry/ha-kafka-net/wiki/Durable-Automations) automations. However, you could end up with unexpected flickering of lights or other devices if you have too many durable automations affecting the same devices.

# Regular schedules
Sometimes you may want to run automations on a regular schedule, for example: every day at 7am. HaKafkaNet does not schedule things directly; it responds to Home Assistant states, and Home Assistant offers helper entities for tracking time, specifically the "Schedule", "Times of the Day Sensor", and "Date and/or Time" helpers. Per the [best practices](https://github.com/leosperry/ha-kafka-net/wiki/Best-Practices#thoughtful-design) you should use these helpers to make schedules. This also means that you can manage schedules via Home Assistant dashboards.
 
> Note: the "Date and/or time" helper does not fire state changes at the appointed time. It acts more like a variable. HaKafkaNet typically responds to state changes, but the "Date and/or Time" helper does not change. When using one of these helpers, you must set the automation to be [Active](https://github.com/leosperry/ha-kafka-net/wiki/Passive-vs-Active-automations).

# Delayed
HaKafkaNet offers you 2 ways to schedule automations directly via either the `IConditionalAutomation` or the `ISchedulableAutomation` interfaces. For both of these cases, internally it uses a simple `Task.Delay()` mechanism. At most, you will have one instance of a delay per instance of your automation.

# Time Delayed
You may want to do things like automatically alert on a speaker if the back door has been open for more than 10 seconds. For these scenarios, use the `IConditionalAutomation`.
> Note: The `IConditionalAutomation` interface does not create [durable](https://github.com/leosperry/ha-kafka-net/wiki/Durable-Automations) automations, and is best for short, non-critical automations.

# Scheduled
The `ISchedulableAutomation` interface allows you to schedule things to happen at specific times. This is the best option for things like:
* turn off a light after it has been on for a while
* alert you when the garage has been open for an hour
* calendar integrations
* take action every x days

All [durable](https://github.com/leosperry/ha-kafka-net/wiki/Durable-Automations) automations are of this type.

# Other scenarios.
If none of the above options work for you, you could implement the `IDelayableAutomation` interface. This is the interface that both conditional and schedulable automations implement. It does come with it's own pitfalls. In this case, you can implement the abstract `DelayableAutomationBase` class.

You could also to implement the `IAutomation` interface directly. You have the most freedom with this option, but none of the complexities of scheduling will be handled for you.

Finally, you could use an external library such as _Hang Fire_, _Quartz.net_ or _Coravel_, but integrating them with a Home Assistant dashboard would take significant effort.



