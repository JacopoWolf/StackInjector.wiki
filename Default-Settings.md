<h1> 
    <img src="https://raw.githubusercontent.com/JacopoWolf/StackInjector/master/logo/StackInjector_logo_notext.svg" height="35px" /> 
    StackInjector Wiki - Default Settings
</h1>

![Nuget](https://img.shields.io/nuget/vpre/StackInjector?logo=nuget)
![GitHub labels](https://img.shields.io/github/labels/jacopowolf/stackinjector/settings)

## Default

| name                                |                         type | default value |                                                   description                                                    |
| :---------------------------------- | ---------------------------: | :------------ | :--------------------------------------------------------------------------------------------------------------: |
| register entry point's assembly     |                         bool | true          |                    Register the assembly of the specified entry point to look services from.                     |
| inject the wrapper as a `[Service]` |                         bool | true          |               Allow `[Served] IStackWrapper` to be injected and reference the holding StackWrapper               |
| versioning method                   | ServedVersion TargetingMethod | None          |                                     how class versioning should be performed                                     |
| override versioning method          |                         bool | false         | if true, the targeting method specified in `[Served]` will be overridden with the one specified in this settings |
| track instantiated objects | bool | false | If true, track new instantiated objects |
| call `Dispose()` on diff instances | bool | true | if both this and *track instantiated objects* are true, then when disposing of this wrapper `Dispose()` will also be called on all diff instances implementing *IDispose* |
| no more tasks waiting method | AsyncWaitingMethod | Wait | behaviour for when `IAsyncStackWrapper.Elaborated()` runs out of tasks to execute |
| no more tasks delay before exit | int | 1000 | time in milliseconds to wait for new tasks to be submitted before exiting the `Elaborated()` loop. Bound to `AsyncWaitingMethod.WaitDelay`

## 🚧 
more settings coming soon