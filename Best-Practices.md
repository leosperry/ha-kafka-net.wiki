This page has more tips and tricks the author has learned while building out his home.

# Folder Structure
I'm a huge fan of Clean Architecture. Therefore, I tend to structure my projects around services, data providers, and models. However, I've learned in my career that there is a time and place for Vertical Architecture. I believe home automation is one of those places. Here is a breakdown on the folder structure that I've finally settled on.
* Project Root 
  - Areas
    - Basement
    - General - This folder contains things like my `BedTimeAutomation.cs` that is not specific to any room
    - KitchenDining
    - LivingRoom
      - `LivingRoomLightsService.cs`
      - `LivingRoomButtonsAutomation.cs`
    - Office
  - Models
    - `DeviceIds.cs` - A file for all my entity Ids (discussed later)
    - `DeviceSpecific.cs` - This could be any model specific to a device I own. For example, not all media players expose the same properties.  
  - People - Some automations and/or services may be specific to an individual.
    - Kids
    - Me
    - Spouse
  - Prototype - A place to test things out
    - `TestRegistry.cs`
  - Services
    - `Notifications.cs` - A service I have written for sending notifications from any automation
  - `Dockerfile`
  - `Program.cs`
  - `SystemMonitor.cs`

As you can see, you might have services and automations and registries living in the same folder that is room specific. 

# Device Ids
You'll find that you want to interact with a device/sensor throughout several files. Having one place to store your entity ids makes it easy to reuse them and not make typos in your automations. You can see above that I created this file in my `Models` folder. Here is a brief example of what yours might look like

``` csharp
namespace MyHome.Prototype;

public class Lights
{
    public const string
        Light1 = "light.light1",
        Light2 = "light.light2";
}

public class Sensors
{
    public const string
        BasementMotion = "binary_sensor.basement_motion",
        FrontPorchMotion = "binary_sensor.front_porch_motion";
}
```
For example, in an automation, I may have a line that looks like this:

```await _api.TurnOn(Lights.FrontPorch)```

# SystemMonitor
Home Assistant sends all entity states via Kafka. However, there are some things you might want to know from HA that are not specific to HA. Make sure to add the automations from [`hakafkanet.yaml`](https://github.com/leosperry/ha-kafka-net/blob/main/infrastructure/hakafkanet.yaml). Also checkout the [Example](https://github.com/leosperry/ha-kafka-net/blob/main/example/HaKafkaNet.ExampleApp/SystemMonitorExample.cs) for inspiration.

# Automations
While you can make powerful and reusable automations. I find most of the automations I write are created with the `IAutomationBuilder` in a room specific `IAutomationRegistry`. There are an infinite number of ways to structure your registries. However, this is the general pattern that I have settled on. As I've built out a few dozen automations, this seems the be the easiest way to maintain a registry.

``` csharp
using HaKafkaNet;

namespace MyHome.Registries;

public class ExampleRegistry : IAutomationRegistry
{
    readonly IAutomationFactory _factory;
    readonly IAutomationBuilder _builder;
    readonly IHaServices _services;

    public ExampleRegistry(IAutomationFactory factory, IAutomationBuilder builder, IHaServices services)
    {
        _factory = factory;
        _builder = builder;
        _services = services;
    }

    public void Register(IRegistrar reg)
    {
        // register the simeple automations
        reg.RegisterMultiple(
            TurnOnLightWithMotion()
            // add more as needed
        );

        // register the schedulables
        reg.RegisterMultiple(
            TurnOnLightAtSunset()
            // add more as needed
        );
    }

    private IAutomation TurnOnLightWithMotion()
    {
        return _builder.CreateSimple()
            .WithName("Office lights on motion")
            .WithTriggers(Sensors.OfficeMotion)
            .WithExecution(async (sc, ct) =>{
                var motionState = sc.ToOnOff();
                if (!motionState.New.Bad() && motionState.New.IsOn())
                {
                    await _services.Api.TurnOn(Lights.OfficeLights);
                }
            })
            .Build();
    }

    private ISchedulableAutomation TurnOnLightAtSunset()
    {
        return _factory.SunSetAutomation(
            ct => _services.Api.TurnOn(Lights.FrontPorchLight)
        );
    }
}
```
A registry might contain a dozen automations. This structure makes it easy to see what is registered and quickly find what I'm looking for. It also allows for mix of different automation styles/types.

# Tips & Tricks
See [Tips & Tricks](https://github.com/leosperry/ha-kafka-net/wiki/Tips-and-Tricks) for more ideas.




