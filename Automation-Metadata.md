The `AutomationMetaData` model is used by the framework to display information in the [UI](https://github.com/leosperry/ha-kafka-net/wiki/UI) about your automation and to track if it is enabled or not.
```csharp 
public record AutomationMetaData
{
    public bool Enabled { get; set; } = true;
    public required string Name { get; init; }
    public string? Description { get; init;}
    public Guid Id { get; init; } = Guid.NewGuid();
    public IEnumerable<string>? AdditionalEntitiesToTrack { get; set; }
    internal string? UnderlyingType { get; set; }
    internal string? Source { get; set; }
}
```
It is always optional to provide meta data. If you do not provide it, one will be created for you by default. Some of the properties are available internally to the framework only. They are used for display purposes to give you information about what they are and how the framework found them.

The first 4 properties are accessible to you. All of them are optional. Here is what they will be defaulted to
* Enabled - true
* Name - `GetType().Name`
* Description - `GetType().FullName`
* ID - `Guid.NewGuid()`

> Currently the ID is only used as a means for the UI to tell the framework which automation to enable/disable. Future versions may make this available for other functionality. If you choose to set it, make sure that all values used globally are unique. 

The `AdditionalEntitiesToTrack` property is used by the Entity Tracker if you have it enabled in your [Configuration](https://github.com/leosperry/ha-kafka-net/wiki/Configuration#entitytraker). See Also: [System Monitor](https://github.com/leosperry/ha-kafka-net/wiki/System-Monitor)

# Setting metadata on your automations
Depending on how you create your automations, there are three ways of setting metadata.
1. If you implement either the `IAutomation` or one of the `IDelayableAutomation` interfaces directly, you can define meta data by also implementing the `IMetaData` interface. An example can be found [here](https://github.com/leosperry/ha-kafka-net/blob/main/example/HaKafkaNet.ExampleApp/Automations/SimpleLightAutomation.cs).
2. `IAutomationFactory` - When creating automations using the `IAutomationFactory` you can use the `WithMeta()` extension method. An example can be found [here](https://github.com/leosperry/ha-kafka-net/blob/main/example/HaKafkaNet.ExampleApp/Automations/LightOnRegistry.cs).
3. `IAutomationBuilder` - The objects returned by the `IAutomationBuilder` have extension methods for setting metadata. Example [here](https://github.com/leosperry/ha-kafka-net/blob/main/example/HaKafkaNet.ExampleApp/Automations/LightOnRegistry.cs)





