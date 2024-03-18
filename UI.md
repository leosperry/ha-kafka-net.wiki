HaKafkaNet ships with a UI built with React and Bootstrap for gathering information about your currently running automations. You can enable/disable automations as well as get trace information. There are two pages included, a dashboard and an automation details view.

When using the [nuget package](https://www.nuget.org/packages/HaKafkaNet/), you will see some files in your solution explorer which are not editable in a folder labled `www`.

## Dashboard
Here is a screenshot of the dashboard when using the [example app](https://github.com/leosperry/ha-kafka-net/tree/main/example/HaKafkaNet.ExampleApp).

![Image of dashboard](https://raw.githubusercontent.com/leosperry/ha-kafka-net/main/images/UI%20Examples/Dashboard-V5_1.PNG)

The header has the following components.
* A link to the Kafkaflow Admin dashboard in the upper right corner. This will give you information about the Kafka handlers running against your Kafka instance.
* A link to this documentation in the upper right.
* Information about if the State Handler is initialized. Sometimes, when restarting your application, it can take a minute for Kafkaflow to initialize. If you notice after a restart that events are not being handled, it is likely that this will display false. Refreshing the page until this displays true will tell you when events are being handled.

Below the header, the dashboard has a list of all your automations. Immediately above the list there is:
* A link to your home assistant "States" development tools assuming your home assistant is accessible via http://homeassistant.local:8123 . This can be useful for triggering your automations without relying on changes to your physical devices.
* An input field is provided to filter the display. It will do a wildcard search on the following fields:
  * Name
  * Description
  * Any entity IDs used for triggers
  * Any entity IDs used for additional entities to track. 

Below that is a list of all automations discovered by the framework. Each item is expandable by clicking on the automation's name. Each automation lists:
* Enabled - a switch to enable/disable the automation
* Name - The name specified by you via [metadata](https://github.com/leosperry/ha-kafka-net/wiki/Automation-Metadata) or the name of the type your automation if not specified.
* Description - The description specified by you, otherwise the Full Name of the type.
* Source - The source of the automation. If you implemented a custom automation and did not decorate it with the `ExludeFromDiscovery` attribute, the framework will initialize a singleton instance of your automation and display "Discovered" in this column. Otherwise, it will display the name of the registry from where the automation was registered.
Trigger IDs - a list of entity IDs as returned by the `TriggerEntityIds()` method of the automation.
* Type - The type of your automation. If you do not specify a name, these 2 columns will display the same information.

Click the "Details" button to navigate to the Automation Details page.

## Automation Details
The automation details page has 2 sections. The top lists detailed Information about your automation. Several of the fields are described above. In addition, the following fields are listed:
* Key Request - Each automation is given a unique key. If you do not specify the key, a unique key will be generated. The key is used for
  * The url of the details page
  * Mapping trace information
  * Enabling/disabling the automation
* Given Key - This is the actual key given to the automation based on what was requested. The request is cleaned to make sure it is url friendly and unique.
* Event Timings - The [event timings](https://github.com/leosperry/ha-kafka-net/wiki/Event-Timings) your automation is using.
* Is Delayable - True if your automation is an `IConditionalAutomation` or `IDelayableAutomation`, otherwise false

![Image of details view](https://raw.githubusercontent.com/leosperry/ha-kafka-net/main/images/UI%20Examples/AutomationDetail-V5_1.PNG)

The bottom section of the page lists [trace information](https://github.com/leosperry/ha-kafka-net/wiki/Tracing) from each time your automation ran. Traces are listed in reverse-chronological order. Within each trace, if you have enabled log tracing, logs will be listed in chronological order. 

There are 2 main types of trace: Trigger and Delayed-Execution. The latter will only appear if your automation is delayable as described above. 

Trigger automations will also display the state change as sent by Home Assistant and recorded by the framework.

If your automation is delayable, the last log entry will show what `ContinuesToBeTrue()` returned.











