In Home Assistant, there is a concept of a "mode" for an automation. The possible values for this mode are:
* Single
* Restart
* Queued
* Parallel

HaKafkaNet does not have think about scheduling in these terms. This article is to describe the differences. Firstly, there is no concept of Queued, or Restart. Although you could implement this functionality yourself.

## Simple Automations
For automations that implement the `IAutomation` interface directly, your automation will fire every time an associated entity has a state change. All triggering of automations in HaKafKaNet in this sense run in what Home Assistant would call "Parallel".

## Delayed Automations
All automations that implement the `IDelayableAutomation` interface, which includes both `ICondionalAutomation` and `ISchedulableAutomation` will only have 1 instance of a delay per instance of the automation. So, in a way this aligns with what Home Assistant would call "Single". However, once the automation's delay has elapsed and the execution portion of the automation is running, the automation no longer has a delay scheduled. At that point, if you have long-running tasks, they could be running in parallel.

## Final thoughts
* HaKafkanet does not take an explicit stance on parallelism other than what was described above. 
* Generally speaking, your automations could be running in parallel (excluding the delay in delayed automations)
* In your automation you could enforce Single, Restart, or Queued, but it is up to you. Each time your automation executes, it will be on a separate thread. So, you'll need to account for shared resources amongst multiple threads and possibly create your own `CancellationTokenSource`. In the case that you do need to create your own `CancellationTokenSource`, it is recommended to use the `CancellationTokenSource.CreateLinkedTokenSource(cancellationToken)` method, which will allow your tokens to also be linked to shutdown events. This is a strategy used internally in the `DelayableAutomationWrapper` to keep track of running delays.