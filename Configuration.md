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
The above snippet demonstrates the minimum amount of configuration needed. You can override any defaults.

# Configuration options
More details on configuration specifics coming soon.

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
When set to true, the transformer is set up
### GroupId - string - defaults to "hakafkanet-transformer"
Used by kafkaflow to set up consumers. If you are running multiple instances of transformer you can set this to a different value. All consumers with the same group id will have their offsets tracked together.
### BufferSize - int - defaults to 5
### WorkerCount - int - defaults to 5
See [KafkaFlow documentation](https://farfetch.github.io/kafkaflow/docs/guides/consumers/) for details.
### HaRawTopic - string - defaults to "home_assistant"
The is the Kafkatopic that is read by the transformer. It should be set to the same value you set in your HomeAssistant configuration.yaml file. 




