# Quick Start
### Install
Soon.

### Get started
In this example, we use a console application with .NET 5.  
First, we enter our API data in the constructor, and say that we are using the sandbox.  
_Tip: Don't forget to [create an extra account](https://sandbox.letterxpress.de/anmelden) for the sandbox!_

```cs
var library = new Library("username", "key", true);
```  

Okay, nice. For testing, we read out our balance:
```cs
var balance = await library.Pricing.GetBalanceAsync();
Console.WriteLine($"Your balance: {balance:C}");
```

The entire code:
```cs
var library = new Library("username", "key", true);
var balance = await library.Pricing.GetBalanceAsync();
Console.WriteLine($"Your balance: {balance:C}");
```