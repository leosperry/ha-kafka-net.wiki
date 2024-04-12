> Page will soon be updated to reflect V6

***


## 1. Set up infrastructure
* Set up Kafka and optionally a distributed cache.
  - If you have your own Kafka instance and Redis, you can skip this step
  - In the infrastructure folder you will find a `docker-compose.yml` file to help you.
    - To use this file, you will need to edit `KAFKA_CFG_ADVERTISED_LISTENERS`
    - Optionally, update the persistent storage also. Alternatively, you can comment out the storage. HaKafkanet will still work even if you completely rebuild your Kafka. See [Data Persistence](https://github.com/leosperry/ha-kafka-net/wiki/Data-Persistence) for details.

* Create 2 Topics in Kafka
  - If you used the above mentioned `docker-compose.yml`, you will have a Kafka-UI instance exposed on port `8080`
  - The first topic is where Home Assistant will deposit messages for all state changes. 
    - The examples name this the "home_assistant" topic.
    - Set your retention policy. Compaction is not available because home assistant does not use the `Key` field exposed by Kafka.
  - The second topic is where the transformer in HaKafkaNet will deposit messages that do use the `Key` field.
    - Set your retention policy to compact.
    - Optionally add a custom parameter named `max.compaction.lag.ms` to force compaction to run more often which should save space and prevent excessively handling of old messages at startup.

* Add the Kafka integration to Home assistant
  - Edit your `configuration.yaml` file.
  - Reference [Apache Kafka integration documentation](https://www.home-assistant.io/integrations/apache_kafka/)
  - You may need to use port `9094`
  - Set the topic to the same name as the first topic you created in Kafka.
  - It is recommended to set an `include_domains` filter, otherwise you could likely produce hundreds of thousands of events, or more, every week. You should include all domains for all entities that you plan to respond to or inspect in your automations. The following are the minimum recommended domains to include:
     - `light`
     - `switch`
     - `event` - required for most scene controllers
     - `sun` - required for built-in sun-based automations
     - `binary_sensor` - most motion, presence, and contact sensors
     - `sensor` - other sensors like humidity and power meters
     - `input_button` - common helper entities
     - `input_boolean` - common helper entities
     - Other common domains include `person`, `device_tracker`, `zone`, `schedule`, `calendar`, and `input_number`. If your automation never triggers, it could be because you haven't added the right domain.
  - Once you have completed editing your `configuration.yml` file, restart Home Assistant for changes to take affect. 
  - After restart, you should be able to see events streaming into Kafka via your Kafka-UI instance.
## 2. Choose a set-up for your dev environment.
You have 3 options for this:
* Clone this repository and use the example app. This is not the recommended approach.
* Create your own repository and add this repository as a submodule. This will allow you to get all the latest changes but could come with some instability. This is how I have my environment set up while I actively add features to HaKafkaNet
* Create your own web app and use the [nuget](https://www.nuget.org/packages/HaKafkaNet) package. This will give you the most stable environment.
  - `dotnet new web -o <your output directory>`
  - `cd <your output directory>`
  - `dotnet add package HaKafkaNet` 
  - `dotnet add package Microsoft.Extensions.Caching.StackExchangeRedis` (or a distributed cache of your choosing)
## 3 Configure your environment
Please see [Configuration](https://github.com/leosperry/ha-kafka-net/wiki/Configuration) for options.

To complete configuration, you will need a long-lived access token for Home Assistant, which you can get from Home Assitant UI or follow directions here: [Long Lived Access Tokens](https://developers.home-assistant.io/docs/auth_api/#long-lived-access-token) 

You must provide an `IDistributedCache` implementation. The [example code](https://github.com/leosperry/ha-kafka-net/tree/main/example/HaKafkaNet.ExampleApp) uses Redis.

To enable log tracing, NLog must also be configured. See [Tracing](https://github.com/leosperry/ha-kafka-net/wiki/Tracing) for details.

## Example `program.cs`
```csharp 
using HaKafkaNet;
using Microsoft.AspNetCore.DataProtection;
using NLog.Web;
using StackExchange.Redis;

var builder = WebApplication.CreateBuilder(args);

builder.Host.UseNLog(); // enables log tracing

var services = builder.Services;

HaKafkaNetConfig config = new HaKafkaNetConfig();
builder.Configuration.GetSection("HaKafkaNet").Bind(config);

// provide an IDistributedCache implementation
var redisUri = builder.Configuration.GetConnectionString("RedisConStr");
services.AddStackExchangeRedisCache(options => 
{
    options.Configuration = redisUri;
    /* optionally prefix keys */
    options.InstanceName = "ExampleApp.;
});

// get rid of warning about AspNetCore protecting keys
var redis = ConnectionMultiplexer.Connect(redisUri!);
services.AddDataProtection()
    .PersistKeysToStackExchangeRedis(redis, "DataProtection-Keys");

services.AddHaKafkaNet(config);

// add your own services as needed

var app = builder.Build();

await app.StartHaKafkaNet(config);

app.MapGet("/", () => Results.Redirect("HaKafkaNet"));

app.Run();
```
## 4. Run your application
* If you set up with the `program.cs` above, you will be presented with the dashboard, or you can navigate to `~/HaKafkaNet`

Detailed information for UI found [here](https://github.com/leosperry/ha-kafka-net/wiki/UI)

## 5. Create your automations
* [Tutorial: Creating Automations](https://github.com/leosperry/ha-kafka-net/wiki/Tutorial:-Creating-Automations)
* [Tutorial: Long Running Automations (advanced)](https://github.com/leosperry/ha-kafka-net/wiki/Tutorial:-Long-running-automations-(advanced))

## 6. Setup Deployment
At the moment, it is recommended to create a docker compose file and use something like Portainer to deploy.

## 7. Optional - Refine your set up
* [Tips and Tricks](https://github.com/leosperry/ha-kafka-net/wiki/Tips-and-Tricks)
