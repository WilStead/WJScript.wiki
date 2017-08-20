## What is WJScript?
WJScript is a [.NET Standard](https://docs.microsoft.com/en-us/dotnet/standard/net-standard) library which makes a general-purpose text script interpreter available in your .NET projects.

One key goal of WJScript is that it is intended to be error-proof. In other words: a script should always run without throwing any exceptions that could interrupt the calling code.

Of course, a script may not do what it was intended to do, if there are syntax or logic errors in the source. But no matter what happens, the goal is that running the script should not cause problems for the code that calls it.

In order to help implement this desired behavior, WJScript is an unusual language in some respects. For instance, all operations are legal on and between all types, and have well-defined results.

Does your script add a boolean and a number, and divide the result by a string? Well, that isn't likely to generate very helpful results ... but it *will* compile, and run without errors!

The current version of WJScript is run under the hood by the Roslyn script engine, and as such is actually C#, but by making use of my [UniversalVariable library](https://github.com/WilStead/UniversalVariable) the syntax and behavior can seem quite different. Take this example:
```c#
let x = 42;
x["newProp"] = "Hello, ";
let y = x["newProp"] + "World!";
x = false || y;
return x; // "Hello, World!"
```

## How do I use this?
Here's an example of calling code:
```c#
using WJScriptParser;

public class WJScriptTestClass
{
    public void WJScriptTestMethod()
    {
        string script =
@"
let a = args[0];
let b = args[1];
b[""c""] = args[2];
let d = new int[] { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };
while (a < 10) {
    if (a == 1) {
        b[""c""] = Math.Pow(b[""c""], 2);
    } else if (a % 2 == 0) {
        b[""c""] *= d[a];
    } else {
        b[""c""] -= d[a] * d[a - 2];
    }
    a++;
}
return $""The result is {b[""c""]}."";
";
        string result = Parser.Evaluate(script, 1, 0, 2);
        Console.PrintLine(result); // will print "The result is -103."
    }
}
```

The `Parser` static class has two public methods: `Evaluate` and `EvaluateAsync`. `Evaluate` simply calls `EvaluateAsync` synchronously under the hood, allowing you to use it in non-asynchronous calling methods.

These methods both accept a `params object[]` list of arguments, which will be made available in the evaluated script in an `args` array. If the values passed in as arguments are reference types (rather than value types) they can be changed inside the script, and their values in the calling code will be updated as well.

The methods both return an `object`. If the script returns a value, the result will be that value. If the script has no return value, or if it contains any compilation or run-time errors, the return value will be `null`. It isn't possible to distinguish a `null` due to no return from a `null` due to an error, so it is recommended that all scripts return a value, if only a dummy value such as `true`, to indicate a successful run. A `null` check on the result of the evaluation can then be used to determine whether the script ran successfully.

It is recommended that you check out the [wiki for my UniversalVariable library](https://github.com/WilStead/UniversalVariable/wiki), which will help explain the allowed syntax in WJScript.