Version 5.1 adds observability to your automations via tracing. Each time the framework interacts with your automations, a trace is created. The framework keeps track of the 50 most recent traces per automation. They are visible by clicking a "Details" button on the [dashboard](https://github.com/leosperry/ha-kafka-net/wiki/UI).

In addition to tracing when the framework calls your automations, you can also trace all calls to `ILogger` which will render in the same UI. HaKafkaNet uses NLog to aid in log tracing. To enable this feature add the following to your `programs.cs`.

```
builder.Host.UseNLog();
```

It is also recommended to configure NLog so that log tracing does not become too noisy. You can configure NLog programmatically if you choose. Please see [NLog documentation] for details.

Alternatively, you can use your appsettings.json 

```
...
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
      },
      {
        "logger": "MyHome.Dev.*",
        "minLevel": "Debug",
        "finalMinLevel": "Debug"
      }
    ]
  },
...
```  

