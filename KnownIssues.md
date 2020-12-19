<p align="center">
<img src="https://raw.githubusercontent.com/JacopoWolf/StackInjector/master/logo/StackInjector_logo.svg" height="96" /> 
</p>

<h1 align="center">
<i>Known issues</i>
</h1>

There are __1__ known issues

| Summary | System | Status | Last Updated |
| - | - | - | - |
| When using `InstantiationPattern.AlwaysCreate` recursively, the check for the pattern fails and no exception is thrown, allowing an infinite loop. It would seem the cause is the .net runtime implementation of *Activator* when initializing attributes. | .NET Core <= 3.1 on Linux, .NET 5.0 on Windows | unsolvable | 19-12-2020 |