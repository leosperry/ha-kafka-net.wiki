This page serves to help with those little things that will make working with HaKafkanet easier.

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



# Implement ISystemMonitor
Using the [system monitor](https://github.com/leosperry/ha-kafka-net/wiki/System-Monitor) is a great way to get insight into potential problems with your system. The [example](https://github.com/leosperry/ha-kafka-net/blob/main/example/HaKafkaNet.ExampleApp/SystemMonitorExample.cs) app has some simple additions that can go a long way in helping you troubleshoot.

# Trigger automations from Home Assistant without needing physical devices
You can raise state change events by setting them manually in the [developer tools](http://homeassistant.local:8123/developer-tools/state) of your Home Assistant instance. This won't change the actual states of your devices, but it will send the events through Kafka. 

# Dashboard times
For accurate times on your dashboard, when running in docker, make sure to set the time zone of your docker container appropriately.
```dockerfile
ENV TZ="US/Eastern"
```

# Tracking message handling at startup
During start up, it can take a minute or two for KafkaFlow to churn though thousands of events. In the output, you can see which kafka offsets have been handled. You can then compare that to the current Kafka offset which you can discover from your kafka-ui instance.

# Best Practices
Checkout the [Best Practices](https://github.com/leosperry/ha-kafka-net/wiki/Best-Practices) documentation for more ideas.