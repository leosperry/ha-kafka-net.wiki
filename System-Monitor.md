Version 2.1 ships with a new set of features to help you monitor your instance. All you need to do to use these features is add a class to your project that implements the 'ISystemMonitor` interface. It is recommended to only have one implementation.

```
public interface ISystemMonitor
{
    Task BadEntityStateDiscovered(IEnumerable<BadEntityState> badStates);
    Task StateHandlerInitialized();
    Task UnhandledException(AutomationMetaData automationMetaData, Exception exception);
}
```
Each of the above methods will be called by the framework at the appropriate time. You can inject `IHaServices` into your implementation for sending alerts or notifying you on any channel you choose.

# BadEntityStateDiscovered
If you have the `EntityTracker` enabled in your [Configuration](https://github.com/leosperry/ha-kafka-net/wiki/Configuration), this method will be called when an entity becomes nonresponsive. All entities that are used as triggers for all of your enabled automations and any entities defined by any enabled automation's [AutomationMetaData](https://github.com/leosperry/ha-kafka-net/wiki/Automation-Metadata) will be checked on the interval you specify in your configuration.

# StateHandlerInitialized
During a restart, it can take up to a minute for the Kafkaflow consumers to become active. This method will be called once in the lifetime of your applicaiton when the State Handler becomes active.

# UnhandledException
When an automation triggers and does not handle an exception, this method will be called with metadata associated with the automation and the exception that was thrown. Even if you do not specify metadata, your automation will be wrapped in an automation wrapper which will have information for you to inspect.
> Note: at the time of this writing, for conditional automations, only uncaught exceptions from the `ContinuesToBeTrue` method will be reported.
