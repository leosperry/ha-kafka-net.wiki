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

## Example

This code was created for demonstration purposes only. It shows how different logs appear in the UI.
```
        reg.Register(_factory.SimpleAutomation(["input_button.test_button"],async (sc, ct) => {
            _logger.LogDebug("this is a debug {number}", 42);
            _logger.LogTrace("this is a trace");
            _logger.LogWarning("this is info at: {time}", DateTime.Now);
            try
            {
                int a = 1, b = 1;
                int c = a / (a - b);            
            }
            catch (System.Exception ex)
            {
                _logger.LogError(ex, ex.Message);
                _logger.LogCritical(ex, ex.Message);
            }
            await Task.Delay(7000);
            _logger.LogInformation("finished");
        }));
```
Given the code above, here is an example output. The first log details have been expanded.

![Image of log details](https://raw.githubusercontent.com/leosperry/ha-kafka-net/main/images/UI%20Examples/LogDetails.PNG)
