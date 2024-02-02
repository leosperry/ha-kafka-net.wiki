Version 2 of HaKafkaNet ships with a minimal UI. The UI is not intended for creating automations. It is intended to show you information about your system and allow you to quickly enable/disable automations.

Here is a screenshot of the dashboard when using the [example app](https://github.com/leosperry/ha-kafka-net/tree/main/example/HaKafkaNet.ExampleApp).

![Image of dashboard](https://raw.githubusercontent.com/leosperry/ha-kafka-net/main/images/HaKafkaNetDashboard.png)
 
When you use the [nuget package](https://www.nuget.org/packages/HaKafkaNet/), you will see some files in your solution explorer which are not editable in a folder labled `www`. Future versions may obscure these files.

The UI has several pieces of information for you to inspect.
* Kafkaflow Admin dashboard
* Information about if the State Handler is initialized
* A list of all automation discovered by the framework.





