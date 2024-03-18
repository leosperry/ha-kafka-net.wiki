> Note: Version 5 updates to this documentation coming soon.

Version 2 of HaKafkaNet ships with a minimal UI. The UI is not intended for creating automations. It is intended to show you information about your system and allow you to quickly enable/disable automations.

Here is a screenshot of the dashboard when using the [example app](https://github.com/leosperry/ha-kafka-net/tree/main/example/HaKafkaNet.ExampleApp).

![Image of dashboard](https://raw.githubusercontent.com/leosperry/ha-kafka-net/main/images/HaKafkaNetDashboard.png)
 
When you use the [nuget package](https://www.nuget.org/packages/HaKafkaNet/), you will see some files in your solution explorer which are not editable in a folder labled `www`. Future versions may obscure these files.

The UI has several pieces of information for you to inspect.
* A link to the Kafkaflow Admin dashboard in the upper right corner. This will give you information about the Kafka handlers running against your Kafka instance.
* Information about if the State Handler is initialized. Sometimes, when restarting your application, it can take a minute for Kafkaflow to initialize. If you notice after a restart that events are not being handled, it is likely that this will display false. Refreshing the page until this displays true will tell you when events are being handled.
* A list of all automation discovered by the framework.

The grid displaying your automations has the following columns
* Enabled - a switch to enable/disable the automation
* Name - The name specified by you or the name of the type your automation is, if not specified
* Description - The description specified by you, otherwise the Full Name of the type.
* Type - The type of your automation. If you do not specify a name, these 2 columns will display the same information.
* Source - The source of the automation. If you implemented the `IAutomation` or `IConditionalAutomation` and did not decorate it with the `ExludeFromDiscovery` attribute, the framework will initialize a singleton instance of your automation and display "Discovered" in this column. Otherwise, it will display the name of the registry from where the automation was registered.
Trigger IDs - a list of entity IDs as returned by the `TriggerEntityIds` property of the automation.

You can find information about how to set metadata of your automations [here](https://github.com/leosperry/ha-kafka-net/wiki/Automation-Metadata).







