`V11.1.3`

Working with multi-button scene controllers can be tedious. HaKafkaNet streamlines this process with a few built in methods and classes. The best way to interact with scene controllers is to create an `IAutomation` specifically for the scene controller. Create a class that implements this interface and update as described below:

# TriggerEntityIds
First, update the `TriggerEntityIds()` method to return all the event entities of your controller exposed by Home assistant:
```csharp
    public IEnumerable<string> TriggerEntityIds()
    {
        yield return "event.my_scene_controller_001";
        yield return "event.my_scene_controller_002";
        yield return "event.my_scene_controller_003";
        yield return "event.my_scene_controller_004";
    }
```

Then in the `Execute` method use the `ToSceneControllerEvent()` extension method.

# ToSceneControllerEvent()
When your automation triggers, it is sent a state change object of type where the `State` and `Attributes` properties are `string` and `JsonElement` respectively.

The `ToSceneControllerEvent()` method converts the state change to:

`HaEntityStateChange<HaEntityState<DateTime?, SceneControllerEvent>>`

which makes inspecting the state much easier.
```csharp
    public Task Execute(HaEntityStateChange stateChange, CancellationToken ct)
    {
        var sceneState = stateChange.ToSceneControllerEvent();
        if (!sceneState.New.StateAndLastUpdatedWithin1Second()) return Task.CompletedTask;
        // add logic here
        return Task.CompletedTask;
    }
```
Unfortunately, sometimes Home Assistant will send state change events for a scene controller when its state is updated, but a button was not pressed. To avoid accidentally running automations, you can use the built-in `StateAndLastUpdatedWithin1Second()`. This ensures that the key was indeed pressed when the state change was sent.

# KeyPress
Next, you need to get the button that was pushed and the `KeyPress` type.
```csharp
        var btn = sceneState.EntityId.Last();
        var key = sceneState.New.Attributes?.GetKeyPress();
```
> Note: The Attributes property has a string property called `EventType` for the keypress that contains the raw data as sent by Home Assistant. In most cases, you can simply call the `GetKeyPress` extension method to get an enumeration. If your scene controller implements non-standard event types, you should inspect the `EventType` property instead.

# Handling various events
From here, you have all the information you need to execute your automations. One tactic you can use is to use C# pattern matching with a switch statement. For this strategy to work as shown, you need to make sure you are not awaiting any method in the Execute method itself, and instead await in other methods. Then, for any button, keypress combinations that you don't want to handle, simply return `Task.CompletedTask`.
```csharp
        return (btn, key) switch
        {
            {btn: '1', key: KeyPress.KeyPressed} => HandleKey1Pressed(),
            {btn: '2', key: KeyPress.KeyPressed} => HandleKey2Pressed(),
            {btn: '3' or '4', key: KeyPress.KeyPressed2x} => HandleKey3or4DoublePressed(),
            _ => Task.CompletedTask
        };
```
# Example `IAutomation_SceneController`
The `IAutomation_SceneController` interface makes it even easier. It takes advantage of the strongly typed automations introduced in version 10 so that you don't need to call `ToSceneControllerEvent()`. Here is the complete [example](https://github.com/leosperry/ha-kafka-net/blob/main/example/HaKafkaNet.ExampleApp/Automations/SceneControllerAutomation.cs).

```csharp
public class SceneControllerAutomation : IAutomation_SceneController
{
    public Task Execute(HaEntityStateChange<HaEntityState<DateTime?, SceneControllerEvent>> stateChange, CancellationToken ct)
    {
        if (!stateChange.New.StateAndLastUpdatedWithin1Second()) return Task.CompletedTask;

        var btn = stateChange.EntityId.Last();
        var key = stateChange.New.Attributes?.GetKeyPress();

        return (btn, key) switch
        {
            {btn: '1', key: KeyPress.KeyPressed} => HandleKey1Pressed(),
            {btn: '2', key: KeyPress.KeyPressed} => HandleKey2Pressed(),
            {btn: '3' or '4', key: KeyPress.KeyPressed2x} => HandleKey3or4DoublePressed(),
            _ => Task.CompletedTask
        };
    }

    // implement and await as needed

    private Task HandleKey3or4DoublePressed() => Task.CompletedTask; 

    private Task HandleKey2Pressed() => Task.CompletedTask;

    private Task HandleKey1Pressed() => Task.CompletedTask;

    public IEnumerable<string> TriggerEntityIds()
    {
        yield return "event.my_scene_controller_001";
        yield return "event.my_scene_controller_002";
        yield return "event.my_scene_controller_003";
        yield return "event.my_scene_controller_004";
    }
}
```





 
