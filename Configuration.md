You have two options for configuring HaKafkaNet in your `program.cs`. The example app shows both methods.

# appsettings.json
The first option is to copy the `appsettings.json` file from the example app into your project. When you do that, registration in your 'proram.cs' should look as follows:

```csharp 
HaKafkaNetConfig config = new HaKafkaNetConfig();
builder.Configuration.GetSection("HaKafkaNet").Bind(config);
services.AddHaKafkaNet(config);
```

Below is an example of what your appsetting.json file might look like. NLog is included for [log tracing](https://github.com/leosperry/ha-kafka-net/wiki/Tracing).
```
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "NLog":{
    "rules":[
      {
        "logger": "Microsoft.*",
        "minLevel": "Warn",
        "finalMinLevel":"Warn"
      },
      {
        "logger": "System.Net.*",
        "minLevel": "Warn",
        "finalMinLevel":"Warn"
      },
      {
        "logger": "HaKafkaNet.*",
        "minLevel": "Debug",
        "finalMinLevel": "Debug"
      }
    ]
  },
  "AllowedHosts": "*",
  "HaKafkaNet": {
    "KafkaBrokerAddresses": ["<ip of your kafka instance>:9094"],
    "TransofrmedTopic": "home_assistant_states",
    "ExposeKafkaFlowDashboard" : true,
    "UseDashboard": true,
    "Transformer":{
      "Enabled": true,
      "GroupId": "hakafkanet-transformer",
      "HaRawTopic": "home_assistant",
      "BufferSize" : 5,
      "WorkerCount": 5
    },
    "StateHandler":{
      "Enabled": true,
      "GroupId": "hakafkanet-consumer-example",
      "BufferSize" : 5,
      "WorkerCount": 5
    },
    "HaConnectionInfo":{
      "BaseUri": "http://<ip of your HA instance>:8123",
      "AccessToken": "YOUR_LONG_LIVED_HA_ACCESSTOKEN"
    },
    "EntityTracker":{
      "Enabled": true,
      "IntervalMinutes": 60,
      "MaxEntityNonresponsiveHours": 12
    }
  }
}
```

# Programatic
Alternatively, you can configure your instance programmatically. When you choose this option you must provide your own configuration.

```csharp 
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

## KafkaBrokerAddresses
_string[] - required - defaults to ["localhost:9094"]_

An array of addresses in your cluster. Only one is needed as demonstrated in the example.

## TransofrmedTopic
_string - defaults to "home_assistant_states"_

This is the name of the Kafka topic that will be used both by the transformer for writing messages and the State Manager for reading.

## ExposeKafkaFlowDashboard
_bool - defaults to true_

When set to true, the Kafkaflow endpoint is set up at ~/kafkaflow

## UseDashboard
_bool - defaults to false_

When set to true, the HaKafakaNet dashboard is set up at ~/dasboard.html

## Transformer
_object_

Settings used by the transformer

### Enabled
_bool - defaults to true_

When set to true, the transformer is set up. One recommended approach is to have 2 HaKafkaNet instances set up where one runs the transformer and the other runs the State Handler.

### GroupId
_string - defaults to "hakafkanet-transformer"_

Used by kafkaflow to set up consumers. If you are running multiple instances of transformer you can set this to a different value. All consumers with the same group id will have their offsets tracked together.

### BufferSize
_int - defaults to 5_

### WorkerCount
_int - defaults to 5_

See [KafkaFlow documentation](https://farfetch.github.io/kafkaflow/docs/guides/consumers/) for details.

### HaRawTopic
_string - defaults to "home_assistant"_

The is the Kafkatopic that is read by the transformer. It should be set to the same value you set in your HomeAssistant configuration.yaml file. 

## StateHandler
_object_

Settings used by the State Handler

### Enabled - bool
_defaults to true_

Like the for the Transformer mentioned above, you could have 2 instances of HaKafkaNet running where 1 runs the transformer and the other runs the State Handler.

### GroupId
_string - defaults to "hakafkanet-consumer"_

Change this value if you want to have multiple environments running against the same cluster
### BufferSize
_int - defaults to 5_
### WorkerCount
_int - defaults to 5_

See [KafkaFlow documentation](https://farfetch.github.io/kafkaflow/docs/guides/consumers/) for details.

## HaConnectionInfo
_object - required_
> Note: this used to be labled `API`. Please use `HaConnectionInfo` instead. Future versions will not support the old name.

### BaseUri
_string - required_

The URI for your Home Assistant instance. e.g. http://homeassistant.local:8123

### AccessToken
_string - required_

A long lived access token for connecting to Home Assistant. 

## EntityTracker
_object - optional_

Version 2.1 shipped with a new feature to track entities. When set up, it will allow you to be notified with entities critical to your automations become nonresponsive. This functionality only works if you also set up an [`ISystemMonitor`](https://github.com/leosperry/ha-kafka-net/wiki/System-Monitor)

### Enabled
_bool - defaults to false_

When true, a background process is started to track entities that will run on an interval.

### IntervalMinutes
_int - defaults to 60_

The number of minutes between runs of the Entity Tracker

### MaxEntityNonresponsiveHours
_int - defaults to 12_

The number of hours it takes for an entity to be considered in a bad state.
