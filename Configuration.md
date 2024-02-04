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
The above snippet demonstrates the minimum amount of configuration needed.

## Configuration options
More details on configuration specifics coming soon.
