This page has more tips and tricks the author has learned while building out his home. Target audience for this document is seasoned professionals and novice alike.

# Folder Structure
I'm a huge fan of Clean Architecture. Therefore, I tend to structure my projects around services, data providers, and models. However, I've learned in my career that there is a time and place for Vertical Architecture. I believe home automation is one of those places. Here is a breakdown on the folder structure that I've finally settled on.
* Project Root 
  - Areas
    - Basement
    - General - This folder contains things like my `BedTimeAutomation.cs` that is not specific to any room
    - KitchenDining
    - LivingRoom
      - `LivingRoomButtonsAutomation.cs` (custom single automation)
      - `LivingRoomLightsService.cs` (optional)
      - `LivingRoomRegistry.cs` (several automations live here)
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
* docker-compose.yml
* MyHome.sln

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

If you would like a fast way to get all the entities in your home, go to the Template Editor in your Developer tools in Home Assistant, and paste the following code
```
namespace MyHome
{ {% for d in states | groupby('domain') %}
    public class {{ d[0].title() }}
    { {% for e in states[d[0]] %} {% set name = e.entity_id.split('.')[1].title().replace('_', '') %}{% set cleanedName = ("_" + name) if name | regex_match('^\d+', ignorecase=false) or d[0].title() == name else name %}
        public const string {{cleanedName}} = "{{e.entity_id}}";{% endfor %}      
    }
{% endfor %}
}
```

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
        reg.TryRegister(
            TurnOnLightWithMotion
            TurnOnLightAtSunset
            // add more as needed
        );
    }

    private IAutomationBase TurnOnLightWithMotion()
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

    private IAutomationBase TurnOnLightAtSunset()
    {
        return _factory.SunSetAutomation(
            ct => _services.Api.TurnOn(Lights.FrontPorchLight)
        );
    }
}
```
A registry might contain a dozen automations. This structure makes it easy to see what is registered and quickly find what I'm looking for. It also allows for mix of different automation styles/types.

> Note: This registry makes use of the `TryRegister` method that takes in multiple `Func` objects. It is a best practice to use this method to register automations. If one of the methods throws an exception, instead of raising the exception immediately, it will add the error to the collection of errors reported at startup if there are any. This way, if one automation is in a bad state, it will not prevent other automations in this registry to be registered.

# Thoughtful Design
Understanding the boundaries between Home Assistant and HaKafkaNet will be beneficial to a successful implementation. 
* Home Assistant has hundreds of integrations for working with devices of all kinds. It provides state for all the devices in your home. It also provides a great dashboard experience.
* HaKafkaNet is about taking action. It is perfect for automations. Because it is a C# implementation, you have any nuget package at your disposal.

Use the fact that Home Assistant manages state and has great dashboards to your advantage. For example, don't try to manage home/away mode in HaKafkaNet. Instead, create a helper entity in Home Assistant to keep track of that state and use it in your automations. Then, you can add that helper to a dashboard for easier management.

# Helper Entities
Home assistant has several helper entities to use. Here are a few examples where they can be useful.

* Toggle - Create an override toggle. Perhaps you have an automation to manage light brightness based on outside illumination in your living room. However, you don't want the lights to automatically adjust while watching a movie. By creating an override toggle, you can manage the state of "movie mode" via a dashboard, scene controller, or other automation.
* Schedule - Maybe you want to turn on lights when your alarm goes off or turn on the coffee pot, but you want a different schedule on the weekend vs. weekday. Create and manage that schedule in home assistant. That way, you don't have to recompile your automation system to change your schedule.
* Threshold Sensor - Set a threshold based on illumination, battery level of your phone, or anything. Then in your automation trigger when the threshold sensor is on. Again, this is a great way to configure automations without needing to recompile.
* Number - This is kind of like the inverse of a threshold. Instead of managing on/off, you can manage a target number. For example, you might have an illuminance sensor. You can have your automation trigger every time it reports a change then use the number to calculate an action. You could also use it for setting things like "how many seconds/minutes to delay before taking another action"  

# Use Labels/Areas
Another great feature of Home Assistant is Labels and Areas. The author has a label for lights to turn off at night called "Bedtime off". Then, in a bedtime automation, the command is given to turn off all lights with that label. If you add a new light or device to your home, you can add the label or assign the area in Home Assistant, and your automation will update automagically. 

# Create Services for automations with multiple inputs/triggers
Sometimes you want to set device state based on multiple inputs and have multiple inputs trigger setting of state. To demonstrate, we'll use the override example above.

Let's say you have:
* an illuminance sensor for detecting light levels outside
* a motion/presence sensor for detecting people in the living room
* an override toggle you set when you want to watch a movie

and you have the following requirements:
* When no one has been in the room for 20 minutes, turn off the lights
* When people are in the room, set the lights based on illuminance
* When illuminance changes, adjust the lights appropriately
* Do not adjust the lights if the override is on
* When the override turns off, set the lights appropriately

In order to accomplish all the above, you need to know all the states. You could create one automation with all the triggers. However, you'd only have information from one device _i.e. When the illuminance changes, you know how bright it is, but you don't know if someone is in the room._ And, in order to know which input you have, you'd have to inspect the trigger before parsing the state. 

Instead, create a `LivingRoomService.cs` with a method called `SetLights` with all the inputs as optional/nullable. Then, for any inputs that are null, fetch the values from the cache, api, or entity provider. Since this is C#, you can even take those actions in parallel. You now have all the information needed to execute. Then use dependency injection in your automations/registries to get the service and pass in the information you have. This way, you don't have to deal with conditional parsing or duplicating logic.

In your service, it can also be beneficial to use the [Updating Entity Provider](https://github.com/leosperry/ha-kafka-net/wiki/Updating-Entity-Provider). That way you don't have to go look up all the missing pieces of information. You'll have it already.

> Don't forget to add it to your services collection in `Program.cs`


# Tips & Tricks
See [Tips & Tricks](https://github.com/leosperry/ha-kafka-net/wiki/Tips-and-Tricks) for more ideas.

