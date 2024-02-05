You have two options for configuring HaKafkaNet in your `program.cs`. The example app shows both methods.

# appsettings.json
The first option is to copy the `appsettings.json` file from the example app into your project. When you do that, registration in your 'proram.cs' should look as follows:

```
HaKafkaNetConfig config = new HaKafkaNetConfig();
builder.Configuration.GetSection("HaKafkaNet").Bind(config);
services.AddHaKafkaNet(config);
```
# Programatic
Alternatively, you can configure your instance programmatically. When you choose this option you must provide your own configuration.

```
services.AddHaKafkaNet(options =>{
    //minimum amount of config
    options.KafkaBrokerAddresses = ["your kafka instance"];
    options.HaConnectionInfo.AccessToken = "your access token";
    options.HaConnectionInfo.BaseUri = "your Home Assistant location";
    //set additional options
});
```
The above snippet demonstrates the minimum amount of configuration needed. You can override any defaults listed below.

# Configuration options

The `HaKafkaNetConfig` object has eight top level elements.

## KafkaBrokerAddresses - string[] - required - defaults to ["localhost:9094"]
An array of addresses in your cluster. Only one is needed as demonstrated in the example.

## TransofrmedTopic - string - defaults to "home_assistant_states"
This is the name of the Kafka topic that will be used both by the transformer for writing messages and the State Manager for reading.

## ExposeKafkaFlowDashboard- bool - defaults to true
When set to true, the Kafkaflow endpoint is set up at ~/kafkaflow
## UseDashboard - bool - defaults to false
When set to true, the HaKafakaNet dashboard is set up at ~/dasboard.html

## Transformer - object
Settings used by the transformer
### Enabled - bool - defaults to true
When set to true, the transformer is set up. One recommended approach is to have 2 HaKafkaNet instances set up where one runs the transformer and the other runs the State Handler.
### GroupId - string - defaults to "hakafkanet-transformer"
Used by kafkaflow to set up consumers. If you are running multiple instances of transformer you can set this to a different value. All consumers with the same group id will have their offsets tracked together.
### BufferSize - int - defaults to 5
### WorkerCount - int - defaults to 5
See [KafkaFlow documentation](https://farfetch.github.io/kafkaflow/docs/guides/consumers/) for details.
### HaRawTopic - string - defaults to "home_assistant"
The is the Kafkatopic that is read by the transformer. It should be set to the same value you set in your HomeAssistant configuration.yaml file. 

## StateHandler - object
Settings used by the statehandler
### Enabled - bool - defaults to true
Like the for the Transformer mentioned above, you could have 2 instances of HaKafkaNet running where 1 runs the transformer and the other runs the State Handler.
### GroupId - string - defaults to "hakafkanet-consumer"
Change this value if you want to have multiple environments running against the same cluster
### BufferSize - int - defaults to 5
### WorkerCount - int - defaults to 5
See [KafkaFlow documentation](https://farfetch.github.io/kafkaflow/docs/guides/consumers/) for details.

## HaConnectionInfo - object - required
> Note: this used to be labled `API`. Please use `HaConnectionInfo` instead. Future versions will not support the old name.
### BaseUri - string - required
The URI for your Home Assistant instance. e.g. http://homeassistant.local:8123
### AccessToken - string - required
A long lived access token for connecting to Home Assistant. 
## EntityTraker - object - optional
Version 2.1 shipped with a new feature to track entities. When set up, it will allow you to be notified with entities critical to your automations become nonresponsive. This functionality only works if you also set up an [`ISystemMonitor`](https://github.com/leosperry/ha-kafka-net/wiki/System-Monitor)
### Enabled - bool - defaults to false
When true, a background process is started to track entities that will run on an interval.
### IntervalMinutes - int - defaults to 60
The number of minutes between runs of the Entity Tracker
### MaxEntityNonresponsiveHours - int - 12
The number of hours it takes for an entity to be considered in a bad state.



