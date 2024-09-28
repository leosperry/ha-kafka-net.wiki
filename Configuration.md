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

Below are the definitions of the HaKafaNet config object

## KafkaBrokerAddresses
_string[] - required - defaults to ["localhost:9094"]_

An array of addresses in your cluster. Only one is needed as demonstrated in the example.

## ExposeKafkaFlowDashboard
_bool - defaults to true_

When set to true, the Kafkaflow endpoint is set up at ~/kafkaflow

## UseDashboard
_bool - defaults to false_

When set to true, the HaKafakaNet dashboard is set up at ~/dasboard.html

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
