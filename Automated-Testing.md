`V11`
> Note: Version 11 will introduce capabilities for integration testing using standard methodologies. It will support many more use cases. The `HaKafkaNet.TestHarness` NuGet package will be deprecated.

`V10`

With HaKafkaNet, tests are a first-class citizen. Depending on the method you use for creating your automations, there are two recommended approaches to automated testing.

For clarity, I will define two types of testing.
* Unit Testing - This means that your tests will test and verify the logic within a single class.
* Component Testing - These tests will test/verify behavior across multiple classes.

If you implement one of the `IAutomation`, `IConditionalAutomation`, or `ISchedulableAutmation` interfaces directly as described [here](https://github.com/leosperry/ha-kafka-net/wiki/Automation-Types), Unit Testing is recommended.

If your automations are created via the `IAutomationRegistry` interface as describe [here](https://github.com/leosperry/ha-kafka-net/wiki/Automation-Registry), component testing is the recommended approach. 

# Unit Testing
There are no restrictions for unit testing your automations. HaKafkaNet has been designed with heavy use of interfaces. Choose any testing framework you are comfortable with. 

# Component Testing - soon to be deprecated in favor of integration testing.
With automations created by either the `IAutomationFactory` or `IAutomationBuilder`, unit testing is not as straight forward. For these automations, you will be passing callbacks into the framework where they will be executed. To help aid in these types of tests, a `TestHarness` has been created for you to use. It can be pulled into your test projet via [a separate nuget package](https://www.nuget.org/packages/HaKafkaNet.TestHarness). It works by accepting your `IAutomationRegistry` instance and provides a means of giving state changes to the framework. When the state is passed in, your automations will trigger with the same automation manager used internally by the framework. You can find an example of using the `TestHarness` [here](https://github.com/leosperry/ha-kafka-net/blob/main/example/HaKafkaNet.ExampleApp.Tests/Automations/LightOnRegistryTests.cs). The nuget package has only 2 dependencies. HaKafkaNet and [Moq](https://github.com/devlooped/moq).

The `TestHarness` has several properties to help you 
```csharp 
    public Mock<IHaEntityProvider> EntityProvider { get; private set; }
    public Mock<IHaApiProvider> ApiProvider { get; private set; }
    public Mock<IHaStateCache> Cache { get; private set; }
    public Mock<IHaServices> Services { get; private set; }
    public IAutomationFactory Factory { get; private set; }
    public IAutomationBuilder Builder { get; private set; }
```
`V10`
The first 4 are [helper services](https://github.com/leosperry/ha-kafka-net/wiki/Helper-services) that you would commonly pass into your registry. The last two will return you the real implementations of the factory and the builder.

> Note: The test harness does not currently support generic automations added in Version 10.

## Setting up Mocks
The `TestHarness` constructor has an optional parameter for setting up what services will return. You can see it used in the [example tests](https://github.com/leosperry/ha-kafka-net/blob/main/example/HaKafkaNet.ExampleApp.Tests/Automations/LightOnRegistryTests.cs) where "off" is passed in. The means that by default, any calls to any of the services which return state, will send back an object with "off" as the state.

## Initialize
You must call one of the `Initialize()` overloads. Through these overloads, you can pass in any number of automations an/or registries. You can also pass in an instance of your `ISystemMonitor`. This will allow you to test complex interactions.

There are also a couple overloads for setting up generic method returns.

```csharp 
public void SetServiceGenericDefaults<T>(string state) where T : new()
public void SetServiceGenericDefaults<T>(string state, T atttributes)
```
These are designed for when you are getting entities with strongly typed attributes. For example:
```csharp 
_entityProvider.GetEntityState<SunAttributes>("sun.sun")
```

## Send State
Finally, for the "act" portion of your tests, you call one of the `SendSate()` overloads. This will cause the internal automation manager to trigger your automations exactly the same way as if they had come from the state manager which reads the Kafka Topic.

## System Monitor
If you pass in an `ISystemMonitor` to your `Initialize()` method described above, the `UnhandledException` callback will trigger just like in your production instance. For testing the other to callbacks of the monitor, the test harness has 2 methods to help you.
```csharp 
public void RaiseStateHandlerInitialized()
public void RaiseBadState(params BadEntityState[] badStates)
```

