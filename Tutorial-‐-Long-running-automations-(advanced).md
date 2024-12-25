`V9.2`

If you've already read the [Tutorial](https://github.com/leosperry/ha-kafka-net/wiki/Tutorial-%E2%80%90-Creating-Automations) for creating automations, this tutorial will give more insight into how automations run. It will focus on long running automations and cancellation tokens. We'll also briefly cover TTS (text-to-speech).

Sometimes you may want to create an automation that will take actions over an extended amount of time. For example, you may want slowly dim lights. In this example, we will create an audible alert if a door remains open. We will build on the learnings of the above mentioned tutorial and use some helper methods.

Here's our requirements:
* When a door stays open, create an audible alert.
* While the door remains open, continue alerting.
* If the door remains open for more than 2 minutes, stop the audible alert and send a notification to a phone.
* Enable the above for multiple doors.

Let's assume that we only need to use this automation in one registry. Instead of creating an extension method on `IAutomationFactory`, we can simply create a method that will return our automation. Then we can register it with the registrar multiple times.

To aid us in creation, we will use the `IAutomationBuilder` with fluent syntax to create a conditional automation.

Some knowledge about how automations are scheduled will be helpful. See [Parallelism](https://github.com/leosperry/ha-kafka-net/wiki/Parallelism-and-threads-in-automations) for more details, especially the section on delayed automations. Basically, and instance of a delayed automation will only allow one thread to be executing at any time. Each delayed automation will create it's own `CancellationTokenSource`. We will rely on the associated `CancellationToken` to stop our execution.

Here's the first part of our automation

```csharp
namespace HaKafkaNet.ExampleApp;

public class AdvancedTutorialRegistry : IAutomationRegistry
{
    readonly IAutomationBuilder _builder;
    readonly IHaServices _services;

    public AdvancedTutorialRegistry(IAutomationBuilder builder, IHaServices services)
    {
        _builder = builder;
        _services = services;
    }
    public void Register(IRegistrar reg)
    {
        reg.Register(DoorAlert("binary_sensor.front_door_contact", "front door"));
        reg.Register(DoorAlert("binary_sensor.back_door_contact", "back door"));
    }

    IConditionalAutomation DoorAlert(string entityId, string friendlyName)
    {
        const int seconds = 10;

        return _builder.CreateConditional()
            .WithName($"{friendlyName} open alert")
            .WithDescription($"Notify when the {friendlyName} has been open for more than {seconds} seconds")
            .When((sc) => sc.ToOnOff().IsOn())
            .ForSeconds(seconds)
            .Then(ct => NotifyDoorOpen(entityId, friendlyName, TimeSpan.FromSeconds(seconds), ct))
            .Build();
    }
```
First, we injected the `IAutomationBuilder` and `IHaServices` objects. Next, we registered 2 instances of our automation by calling a helper method.

Our helper method takes in a entity ID, and a friendly name. It uses the automation builder to create a conditional automation. 
* The `WithName` and `WithDescription` methods modify the metadata for display on our dashboard. 
* We chose an overload of `When` that runs synchronously because all the information we need is contained in the state change being passed in.
* We chose a `For` method that visually tells us we're working on a seconds timescale. 
* The `Then` method needs a `Func` that takes in a `CancellationToken` and returns a task. The task we return will come from another method discussed below.
* Finally, we called the `Build` method to construct our automation.

This will create an automation that will call the `Then` method after the `For` amount of time as long as the `When` condition remains true. When the `When` method returns false, the `CancellationToken` will be canceled. 

Now that we've set up everything to create the automation, it's time to build out the core of it.
 
```csharp
    private async Task NotifyDoorOpen(string entityId, string friendlyName, TimeSpan seconds, CancellationToken ct)
    {
        // if we get here, the door has been open for 10 seconds
        string message = $"The {friendlyName} is open";
        bool doorOpen = true;
        int alertCount = 0;
        try
        {
            do
            {
                await _services.Api.Speak("tts.piper", "media_player.kitchen", message, cancellationToken: ct);

                await Task.Delay(seconds, ct); // <-- use the cancellation token

                var doorState = await _services.EntityProvider.GetOnOffEntity(entityId, ct);
                doorOpen = doorState!.IsOn();
            } while (doorOpen && ++alertCount < 12 && !ct.IsCancellationRequested);

            if (doorOpen)
            {
                await _services.Api.NotifyGroupOrDevice("mobile_app_my_phone", message);
            }
        }
        catch (TaskCanceledException)
        {
            // don't do anything
            // the door was closed or
            // the application is shutting down
        }
    }    
}
```

We used a `do/while` loop here to control the audible notifications. The condition for remaining in the loop is that the door remains open and that is has only run for a certain number of times. In this case we chose 12 because that will be 120 seconds or two minutes. 

Inside the loop, we : 
* Used a TTS call to play on a media player. 
* Waited the configured amount of time. It is important in this case to make sure we pass in the cancellation token.
* Next, we checked the door state and incremented the alert count.

If the door stays open for more than two minutes, we exit the loop and notify our phone. What's interesting to note here is what happens if we heard the notification then closed the door before two minutes elapses. The most probable execution of the code is that the call to `Task.Delay` will throw a `TaskCanceledException`. That is why we wrapped the loop in a `try/catch`. If we didn't, the framework would catch the exception and the system observer would broadcast it and a log would appear in the error log. We also passed the cancellation token to the TTS call for the unlikely chance the door was closed between the delay and the next time through the loop.

One thing to note here is what trace information will look like in the UI. Specifically, they may appear out of order. This is because traces are listed chronologically in order of when they complete. In the case that the alert started then we closed the door before the end, the closing of the door and the `When` returning false would happen before the finalizing of our long running execution where the exception was thrown.




