# Creating fixtures
This page covers the basics of creating fixtures. It starts with examining the decision table fixture that was created for the FitNesse demo.

## The Fibonacci Demo

Have a look at the function that we are creating a fixture for: [Functions.cs](https://github.com/essenius/FitNesseFitSharpFibonacciDemo/blob/master/ExtendedMath/ExtendedMath/Functions.cs).
This is a quite simple function that calculates the nth a Fibonacci number based on an input n. To make it a bit more interesting we also throw an exception if the input is negative,
and we can also get an overflow. We use this function to show how to create a fixture for it. 
[test](test.md)
That fixture can be seen in [FibonacciFixture.cs](https://github.com/essenius/FitNesseFitSharpFibonacciDemo/blob/master/ExtendedMath/ExtendedMathFixtures/FibonacciFixture.cs). 
This is one of the simplest fixtures you can create, and it defines two members:
* A property called ```InputValue```. This has a setter, so it can be used by Decision Tables to provide a column called ```Input Value``` as input. Since it also has a getter, it could also be used for returning the value should that be required.
* A function called ```Fibonacci```, taking no parameters and returning an object. This function just calls the ```Functions.Fibonacci``` function in the system under test with the value of ```InputValue``` as parameter. We use an object so we can return both the integer value that the ```Functions.Fibonacci``` function returns, as well as the name of the exception if one is raised.

there is also an XML file called [config.xml](https://github.com/essenius/FitNesseFitSharpFibonacciDemo/blob/master/ExtendedMath/ExtendedMathFixtures/config.xml). This is the file that configures the fixture for FitSharp; in other words, it is the plumbing that makes FitSharp know where to look for its assemblies and namespaces.
In other words, the file tells FitSharp that we are going to use ExtendedMathFixtures.dll, and that we want to use the namespace called ExtendedMathFixtures in it. We also make sure that we take the right runner.
This sets the context for the pages in FitNesse

Let's have a looking back at the FitNesse test page:

```
|Fibonacci Fixture                                                                      |
|Input Value|Fibonacci?                        |#comment                                |
|0          |0                                 |by definition                           |
|1          |1                                 |by definition                           |
|2          |1                                 |Fibonacci(0) + Fibonacci(1)             |
|8          |21                                |Fibonacci(6) + Fibonacci(7)             |
|20         |6765                              |Fibonacci(18) + Fibonacci(19)           |
|46         |1836311903                        |Largest result that fits in C# Int32    |
|47         |System.OverflowException          |Result doesn't fit in Int32             |
|-1         |System.ArgumentOutOfRangeException|Cannot handle negative Fibonacci numbers|

Entering non-numerical input values will raise an exception in !-FitSharp-!, because the fixture expects an int, and it will then fail the test. If you want to cover testing of non-numerical arguments, change the fixture to allow strings for the input value.
```

The name of the table refers to the fixture class name, in this case that is ```Fibonacci Fixture```. FitNesse will convert these names with spaces to PascalCase under the hood, 
so this asks FitSharp to setup an object of type ```FibonacciFixture```. On that object, it calls the setter of property ```InputValue``` with value 0.
Then it will ask FitSharp to call the ```Fibonacci``` method and return the result. It gets the value 0, which is what it expected, so it turns it green and moves on to the next line.
