# Welcome to the StackInjector wiki!


![dotNetStandard2.1](https://img.shields.io/badge/-Standard_2.1-5C2D91?logo=.net) 
![csharp8.0](https://img.shields.io/badge/-8.0-239120?logo=c-sharp)
![Nuget](https://img.shields.io/nuget/vpre/StackInjector?logo=nuget)
![licence](https://img.shields.io/github/license/jacopowolf/stackinjector)


<p align="center">
<img src="https://raw.githubusercontent.com/JacopoWolf/StackInjector/master/logo/StackInjector_logo.svg" width="40%" /> 
</p>


Here the main features:
- **Easy-to-use**
- **Managed**, everything is wrapped in a `StackWrapper`
- **Highly-customizable** behavior
- **Explicit**, with `[Service]` and `[Served]` attributes required by default
- **Simple asynchronous development**, using an `await foreach` on a `IAsyncEnumerable` of completed tasks

Here some other things about this framework you might like:
- **Control of the data flow**
- **Versioning** of implementations
- **Object life management** by implementing `IDisposable` 

Here the features you'll find in future releases:
- Dependency graph