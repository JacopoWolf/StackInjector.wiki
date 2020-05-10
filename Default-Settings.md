<h1> 
    <img src="https://raw.githubusercontent.com/JacopoWolf/StackInjector/master/logo/StackInjector_logo_notext.svg" height="35px" /> 
    StackInjector Wiki - Default Settings
</h1>

![Nuget](https://img.shields.io/nuget/v/StackInjector?logo=nuget)

| name                                |                         type | default value |                                                   description                                                    |
| :---------------------------------- | ---------------------------: | :------------ | :--------------------------------------------------------------------------------------------------------------: |
| register entry point's assembly     |                         bool | true          |                    Register the assembly of the specified entry point to look services from.                     |
| inject the wrapper as a `[Service]` |                         bool | true          |               Allow `[Served] IStackWrapper` to be injected and reference the holding StackWrapper               |
| versioning method                   | ServedVersionTargetingMethod | None          |                                     how class versioning should be performed                                     |
| override versioning method          |                         bool | false         | if true, the targeting method specified in `[Served]` will be overridden with the one specified in this settings |