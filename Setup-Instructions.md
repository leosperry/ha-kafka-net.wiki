## 1. Set up infrastructure
* Set up Kafka and optionally a distributed cache.
  - If you have your own Kafka instance and Redis, you can skip this step
  - In the infrastructure folder you will find a `docker-compose.yml` file to help you.
    - To use this file, you will need to edit the values for the external listner of `KAFKA_CFG_ADVERTISED_LISTENERS` and persistent storage.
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
  - It is recommended to set an `include_domains` filter, otherwise you will produce hundreds of thousands of events every week. You should include all domains for all entities that you plan to respond to or inspect in your automaions. For the included examples to run, you should, at a minimum, include:
     - `light`
     - `input_button`
  - Other common domains include `binary_sensor` for motion detectors and `sensor` for other sensors. You might also want to add other helper domains, usually prefixed with `input_*`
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
* Regardless of the set-up option you have selected, the following are required
  - appsettings.json
    - copy from the `example/HaKafkaNet.ExampleApp` directory and modify appropriately
    - You will need a long lived access token for Home Assistant, which you can get from Home Assitant UI or follow directions here: [Long Lived Access Tokens](https://developers.home-assistant.io/docs/auth_api/#long-lived-access-token) 
  - Provide an implementation of `IDistributedCache`
    - The example code uses Redis
* Here is an example of what your `program.cs` might look like:
```
using HaKafkaNet;

var builder = WebApplication.CreateBuilder(args);
var services = builder.Services;

HaKafkaNetConfig config = new HaKafkaNetConfig();
builder.Configuration.GetSection("HaKafkaNet").Bind(config);

// provide an IDistributedCache implementation
services.AddStackExchangeRedisCache(options => 
{
    options.Configuration = builder.Configuration.GetConnectionString("RedisConStr");
});

services.AddHaKafkaNet(config);

// add your own services as needed

var app = builder.Build();

await app.StartHaKafkaNet(config);

app.MapGet("/", () => Results.Redirect("dashboard.html"));

app.Run();
```
## 4. Run your application
* If you set up with the `program.cs` above, you will be presented with the dashboard, or you can navigate to `/dashboard.html`
* HaKafkaNet uses Kafkaflow and exposes the admin functionality from Kafkaflow. 
  - You can view it by clicking the link in the upper right corner of the UI.
  - You should see 2 consumers running for the 2 topics you set up earlier.

## 5. Create your automations
* Please see other topics [here](https://github.com/leosperry/ha-kafka-net/wiki/Automation-Types) and [here](https://github.com/leosperry/ha-kafka-net/wiki/Automation-Registry) or browse the topics on the right side of this page.

