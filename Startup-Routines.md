# Note: version 9.2 and above
# Note: this document is a work in progress

This page details everything that happens when you call `StartHaKafkaNet()`. The following is a step by step of startup activities with expected behavior. During startup a collection of `IInitializationError` is created to hold onto any and all errors where possible. In the text below, if you see "error is saved" it means that it was added to this collection.

* If Configured, adds the KafkaFlow Dashboard
* Attempt to wire up NLog for [tracing](https://github.com/leosperry/ha-kafka-net/wiki/Tracing)
  - If NLog is not configured, you will see a warning in the console
* Initialize User Code - This method employs a lot of defensive strategies
  - Verify Prerequisites - If either of the following are missing, HaKafkaNet cannot start. You will be alerted on the console.
    - Checks for valid Home Assistant Connection information
    - Checks for provided `IDistributedCache`
  - Implementations of `ISystemMonitor` are wired to the internal `ISystemObserver`
    - Any exceptions throw by a constructor of a monitor here will cause the application to not start.
  - Registries are initialized
    - If a registry constructor throws and exception, the error is saved. No automations from any registry will be able to execute.
    - If a registry implements `IInitializeOnStartup`, its `Initialize` method is called. If an error happens here, it is saved. Your automations will be able to execute.
  - The internally `IAutomationManager` is constructed which depends on any `IAutomation` created by discovery (not in a registry).
    - If any discovery automations throw an error in their constructor, construction of the `IAutomationmanager` fails, and no automations will be able to execute.
  - The `IAutomationManager` is initialized.
    - At this point all of your `IAutomationRegistry` will have their `Register` method called.
      

---------------------------------------------------------------- 
ignore below this line for now 

and all automations that implement `IInitializeOnStartup` will have their `Initialize` method called.






* Setup the HaKafkaNet dashboard
  - Establishes API endpoints using FastEndpoints. For use with calls from preconfigured automations in [`hakafkanet.yaml`](https://github.com/leosperry/ha-kafka-net/blob/main/infrastructure/hakafkanet.yaml)
  -  Note: you can create your own Endpoints following FastEndpoints documentation
* Start KafkaFlow
  - This is where the State Handler is finally initialized, and automations begin running.







* Invalid Home Assistant connection information will cause app to not start
* Throwing an exception in a registry constructor will cause no automations to be wired