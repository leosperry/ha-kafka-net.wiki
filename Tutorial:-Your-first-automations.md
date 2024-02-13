Having good infrastructure for your app is great, and HaKafkaNet provides that, but how to you get it to run all the cool automations in your home. This article is to help you get started quickly.

After [setting up your environment](https://github.com/leosperry/ha-kafka-net/wiki/Getting-Started), the easiest way to start making automations is to use the [`IAutomationRegistry`](https://github.com/leosperry/ha-kafka-net/wiki/Automation-Registry) interface. Add a class to your project that implements this interface. Inject any services you may need for executing actions in your automations. The `IHaServices` interface is a great option to get started. Two other interfaces that will help you a lot are the `IAutomationFactory` and the `IAutomationBuilder`. Next, in the `Register` method, create automations and register them with the registrar. Here is a small example with a few automations to get you started:

## IAutomationRegistry example
```
using HaKafkaNet;

namespace MyHome;

public class TutorialRegistry : IAutomationRegistry
{
    readonly IAutomationFactory _factory;
    readonly IAutomationBuilder _builder;
    readonly IHaServices _services;

    public TutorialRegistry (IAutomationFactory factory, IAutomationBuilder builder, IHaServices services)
    {
        _factory = factory;
        _builder = builder;
        _services = services;
    }

    public void Register(IRegistrar reg)
    {
        var frontPorchAtSunset = _builder.CreateSunAutomation(SunEventType.Set)
            .WithOffset(TimeSpan.FromMinutes(-15))
            .WithExecution(ct => _services.Api.TurnOn("light.front_porch"))
            .Build();

        reg.Register(frontPorchAtSunset);
        
        var turnOffFrontPorch = _factory.EntityAutoOff("light.front_porch", TimeSpan.FromHours(2));
        
        var turnOnBackPorchWithMotion = _factory.LightOnMotion("binary_sensor.back_porch", "light.back_porch");

        var turnOffBackPorch = _factory.LightOffOnNoMotion("binary_sensor.back_porch", "light.back_porch", TimeSpan.FromMinutes(5));
        
        reg.Register(turnOnBackPorchWithMotion);
        reg.RegisterMultiple([turnOffBackPorch, turnOffFrontPorch]);
    }
}

```
There, you just created your first 4 automations. Only one registry is needed, but you can have as many automation registries as you want. This can make it easier to structure your code by area or any category you choose. Here's a breakdown of the four automations created above:
1. Sunset automation created using the builder with an offset to have the automation run 15 minutes before sunset. There is also a facotry method for doing this, or you can construct one by calling it's contructor.
2. EntityAutoOff - This is a handy prebuilt automation that will turn off any entity after a specified amount of time after it turns on.
3. LightOnMotion - Another prebuilt automation that ties motion sensors and lights together
4. LightOffOnNoMotion - The counterpart to LightOnMotion


HaKafkaNet is driven by state changes being sent from home assistant. In those state-change events, an entity will be sent in the form of `<domain>.<entity name>`. You can see that in the above example with entities such as `"binary_sensor.back_porch"`.

The `IRegistrar` has several overloads for registering automations. If the automations are of the same type, you can register multiple at the same time. This is great for setting up a bunch of similar automations.

> Tip: you can define entity id's as constants and expose them to your test classes to help prevent typos. 

## From Scratch Example
The examples above are great for quickly creating simple automations, but what about when you want something a little more? The following example shows how you can create an automation from scratch with more complex logic. Here's the requirements of our new automation:
* When motion is detected in the entryway by the front door:
  * If I am home, turn on the entryway light
  * Otherwise, send a notification to my phone

To detect if we are home, this example will use a simple helper entity created in Home Assistant. Of course, you could use any entity's state for your own logic. After we create this automation, we will modify it for use in multiple rooms.

Coming Soon


## Reusing custom built automations

Coming Soon

