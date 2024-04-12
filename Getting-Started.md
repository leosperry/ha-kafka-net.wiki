> Page will soon be updated to reflect V6

***


## 1. Set up infrastructure
* Set up Kafka and optionally a distributed cache.
  - If you have your own Kafka instance and Redis, you can skip this step
  - In the infrastructure folder you will find a `docker-compose.yml` file to help you.
    - To use this file, you will need to edit `KAFKA_CFG_ADVERTISED_LISTENERS`
    - After edit, run `docker compose up -d`
  - Four Docker containers will be created. However, only the first one is absolutely required.
    - Kafka - A single node Kafka instance
    - Init Kafka - A temporary container to establish needed Kafka Topics
    - Redis - For recommended `IDistribuedCache`
    - Kafka UI - An open source dashboard for inspecting/editing your Kafka instance

* Add the Kafka integration to Home assistant
  - In your home assistant instance, navigate to the file editor of your choice.
  - In the same directory as your `configuration.yaml` file, create a `packages` directory if you do not already have one.
  - Find the `hakafnet.yaml` file in the infrastructure folder and copy it into your `packages` directory.
  - Modify the IP address to match your Kafka and HaKafkaNet instances.
    - You may need to use port `9092` or `9094` depending on your setup.
  - Edit your `configuration.yaml` file and add the following if you do not already have it
```
homeassistant:
  packages: !include_dir_named packages
```

The provided file includes several defaults for configuring your Kafka integration in Home Assistant.
  - Reference [Apache Kafka integration documentation](https://www.home-assistant.io/integrations/apache_kafka/)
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
