`V11.1.3`

This page details everything that happens when you call `StartHaKafkaNet()`. The following is a step by step of startup activities with expected behavior. During startup a collection of `IInitializationError` is created to hold onto any and all errors where possible. In the text below, if you see "error is saved" it means that it was added to this collection.

If you need asynchronous operations to happen at startup, implement the `IInitializeOnStartup` interface in your registries and/or automations.

## StartHaKafkaNet() method details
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
    - The manager will call all of your registries' `Register` method.
    - If a `Register` method throws an exception, the error is saved and the automations that are actually registered will depend on when the exception was thrown. Any automations registered with the `IRegistrar` prior to the exception being throw will be enabled.
    - Automation Keys are assigned
  - Any automation that implements the `IInitializeOnStartup` interface will have its `Initialize` method called. If any errors occur, they will be saved.
  - Immediately following initialization, if the automation `IsActive`, it will be [activated](https://github.com/leosperry/ha-kafka-net/wiki/Passive-vs-Active-automations).
* Finally, if any errors occurred, HaKafkaNet will attempt to notify you.
  - If no `ISystemMonitor` has been implemented, a persistent notification will be sent to Home Assistant.
  - Otherwise, all instances (you should have only 1) of `ISystemMonitor` will have their `InitializationFailure` method called.
  - If any instance of an `ISystemMonitor` does not implement the `InitializationFailure` or any throw an exception while handling the errors, a persistent notification will be sent to Home Assistant.
  - In no instance of an `ISystemMonitor` that implements the `InitializationFailure` throws an error, then no notification will be sent to Home Assistant.
* Setup the HaKafkaNet dashboard
  - Establishes API endpoints using FastEndpoints. For use with calls from preconfigured automations in [`hakafkanet.yaml`](https://github.com/leosperry/ha-kafka-net/blob/main/infrastructure/hakafkanet.yaml)
  -  Note: you can create your own Endpoints following FastEndpoints documentation
* Start KafkaFlow
  - This is where the State Handler is finally initialized, and automations begin running.
