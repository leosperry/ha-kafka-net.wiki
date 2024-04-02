This page serves to help with those little things that will make working with HaKafkanet easier.

# Separate your transformer from your state handler
You can run the transformer separately from the state manager where your automations run. This allows you to constantly have the transformers work up to date and have less work to do at startup.

# Run a dev instance side-by-side with your production instance.
You can run a dev instance alongside your production instance and use the same Kafka instance, but it is recommended to change the 'GroupId' in your `appsettings.json` or startup configuration. This will ensure your development instance does not steal events from your production instance. If you also split your transformer out, you only need one instance of the transformer for both your dev and production state handlers, because the state handler only needs the second Kafka Topic.

You can also reuse your Redis server, but it is recommended to set the key prefixes by setting the `InstanceName` when you configure Redis options
```csharp
services.AddStackExchangeRedisCache(options => 
{
    options.Configuration = redisUri;
    options.InstanceName = "MyHome.EnvironmentNameGoesHere."; // <-- add this line
});
```
# Remove security warning
ASP.Net will warn you about keys used for encryption every time you deploy, and Warnings will appear in your logs. If you're using Redis, you can remove these warnings by adding this code to your `program.cs`:
```csharp
var redis = ConnectionMultiplexer.Connect(redisUri!);
services.AddDataProtection()
    .PersistKeysToStackExchangeRedis(redis, "DataProtection-Keys");
```

# Implement ISystemMonitor
Using the [system monitor](https://github.com/leosperry/ha-kafka-net/wiki/System-Monitor) is a great way to get insight into potential problems with your system. The [example](https://github.com/leosperry/ha-kafka-net/blob/main/example/HaKafkaNet.ExampleApp/SystemMonitorExample.cs) app has some simple additions that can go a long way in helping you troubleshoot.

# Trigger automations from Home Assistant without needing physical devices
You can raise state change events by setting them manually in the [developer tools](http://homeassistant.local:8123/developer-tools/state) of your Home Assistant instance. This won't change the actual states of your devices, but it will send the events through Kafka. 

# Entity IDs
Home Assistant exposes a string as the ID of an Entity. Therefore, almost all interactions with Home Assistant deal with having a string in the format of `"<domain>.<id>"` which can lead to typos. To aid your development and unit testing, it is recommended to either have a class(es) to store your Entity IDs, or read them from a configuration. This way you can avoid typos and expose all the magic strings to your tests as well.  

# Dashboard times
For accurate times on your dashboard, when running in docker, make sure to set the time zone of your docker container appropriately.
```dockerfile
ENV TZ="US/Eastern"
```

# Tracking message handling at startup
During start up, it can take a minute or two for KafkaFlow to churn though thousands of events. In the output, you can see which kafka offsets have been handled. You can then compare that to the current Kafka offset which you can discover from your kafka-ui instance.