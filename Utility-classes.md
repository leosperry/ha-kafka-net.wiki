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
    
    public static byte PercentToByte(int percent) { /* conversion */}
    public static byte PercentToByte(float percent){ /* conversion */}
    public static byte PercentToByte(double percent){ /* conversion */}
}
```
There are several constants defined for percentages and three methods for converting numbers. The method accepting an `int` accepts values between 0 and 100 inclusively. While the `float` and `double` overloads accept values between 0 and 1 inclusively.