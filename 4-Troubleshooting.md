Setting up FitNesse with FitSharp can be somewhat complicated as there is quite a bit of flexibility.

## Things to check
First of all, make sure that you have all the directories right. How we have set things up:

On Windows, the base folder is `%localappdata%` (which should normally be `C:\Users\accountname\AppData\Local`)
* FitNesse - contains `fitnesse-standalone.jar` (the FitNesse application) and `plugins.properties` (its configuration file). This is the folder that the `-d` parameter of the FitNesse command line points to.
    * FitNesseRoot - root of the Wiki tree. Should contain `FibonacciTest.wiki` (amongst others).
    * ExtendedMath - root of the fixture code
        * `ExtendedMathFixtures\bin\Deploy\net5.0` should contain `ExtendedMath.dll`, `ExtendedMathFixtures.dll` and `config.xml`. This is the folder you need to be in when you start FitNesse
* FitSharp - the FitSharp test runner
    * `lib\net5.0` should contain `Runner.dll` and `fitSharp.dll` 

On Macs, the base folder is `~/Documents`, the rest is the same (except for the folder separator)

## Common error messages