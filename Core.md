Core provides a set of fundamental classes and utilities that you might useful. Basically, Core is divided into the following parts:
1. Utilities
2. Models
3. Extensions
4. Other

# Utilities
These are classes that provide some additional functionality that is not normally found in .NET. There are currently three utilities that are provided, these are the `DateTimeUtility`, the `EnumUtility`, and the `IOUtility`. Each of them is discussed below:

## DateTimeUtility
This utility provides the `FirstDateOfWeek(int week,int weekOfYear)` function that you may find very useful. From the name, this function returns a `DateTime` that represents the first date of the `int week` of the `int year` assuming that the a week always begins on a Monday on the Gregorian Calendar.

## EnumUtility
Using this utility, it is possible to extract all the values of an enum definiton as an `IEnumerable<T>`. This often comes in handy if you wish to enumerate or loop through several enum values. See the example below.

``` cs
using System;
using System.Collections.Generic;
using Thismaker.Core.Utilities;

class Program
{
   static Main(string[] args)
   {
     var fruits=EnumUtility.GetValues<Fruits>();
     foreach(var fruit in fruits)
     {
        Console.WriteLine(fruit.ToString());
     }
   }
}

enum Fruits{Banana, Mango, Apple, Orange, Coconut}
```
