This page describes several built-in utility classes and enumerations for you to use in your automations.


# Bytes
Several of the service calls exposed by Home Assistant want values between 0 - 255. This class is for when you want to develop with percent values and don't want to do the `byte` conversion. Here is a psuedo representation of the class.
```csharp
public static class Bytes
{
    public const byte 
        Zero = 0,
        One = 1,
        _5pct = 12,
        _10pct = 25,
        // ... all values in increments of 5% and 33% and 66%
        _95pct = 242,
        _100pct = 255,
        Max = 255;
    
    public static byte PercentToByte(int percent) {/* conversion code*/}
    public static byte PercentToByte(float percent) {/* conversion code*/}
    public static byte PercentToByte(double percent) {/* conversion code*/}
}
```
There are several constants defined for percentages and three methods for converting numbers. The method accepting an `int` accepts values between 0 and 100 inclusively. While the `float` and `double` overloads accept values between 0 and 1 inclusively.

# Light models
HaKafkaNet gives you three built-in models for working with lights.
* `LightTurnOnModel` - For setting light values of a color light via the `IHaApiProvider`
* `LightModel` - For retrieving the state of a white light
* `ColorLightModel` - For retrieving the state of a color light

Several of the properties for both the `LightTurnOnModel` and `ColorLightModel` are of a built-in type for accessing color properties. These include:
* HsColor - Hue/Saturation - `float` values
* RgbTuple - Red, Green, Blue - `byte` values
* RgbwTuple - Red, Green, Blue, White - `byte` values
* RgbwwTuple - Red, Green, Blue, White, Warm White - `byte` values
* XyColor - X and Y - `float` values

Each of these tuples are not built on the .NET `Tuple`, but the behave similarly and have an implicit operator defined so you can write code like the following:

```csharp
LightTurnOnModel lightSettings = new()
{
    EntityId = ["light.my_light"],
    Brightness = Bytes._75pct,
    RgbColor = (255, 127, 200)
};
```
