![GitHub labels](https://img.shields.io/github/labels/jacopowolf/stackinjector/settings?style=flat-square)
![Updated to](https://img.shields.io/badge/updated_for-v2.3_and_later-informational?style=flat-square)
![Latest Version](https://img.shields.io/nuget/vpre/StackInjector?style=flat-square)


# Default Settings References

- [`StackWrapperSettings.Default`](#stackwrappersettingsdefault)
- [`[Service]`](#service)
- [`[Served]`](#served)
- [`Injector.Defaults`](#injectordefaults)

---

## `StackWrapperSettings.Default`

| name                                               |                          type | default value |                                                                                description                                                                                |
| :------------------------------------------------- | ----------------------------: | :------------ | :-----------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
| RegisterEntryAssembly (**bool**)                   |                          bool | true          |                                                 Register the assembly of the specified entry point to look services from.                                                 |
| RegisterWrapperAsService (**bool**)                |                          bool | true          |                                           Allow `[Served] IStackWrapper` to be injected and reference the holding StackWrapper                                            |
| VersioningMethod (**method**,bool)                 | ServedVersion TargetingMethod | None          |                                                                 how class versioning should be performed                                                                  |
| VersioningMethod (method,**bool @override**)       |                          bool | false         |                             if true, the targeting method specified in `[Served]` will be overridden with the one specified in this settings                              |
| TrackInstantiationDiff (**bool track**,bool)       |                          bool | false         |                                                                  If true, track new instantiated objects                                                                  |
| TrackInstantiationDiff (bool,**bool callDispose**) |                          bool | true          | if both this and *track instantiated objects* are true, then when disposing of this wrapper `Dispose()` will also be called on all diff instances implementing *IDispose* |
| WhenNoMoreTasks (**method**,int)                   |           AsyncWaiting Method | Wait          |                                             behaviour for when `IAsyncStackWrapper.Elaborated()` runs out of tasks to execute                                             |
| WhenNoMoreTasks (method,**int timer**)             |                           int | 1000          |                time in milliseconds to wait for new tasks to be submitted before exiting the `Elaborated()` loop. Bound to `AsyncWaitingMethod.WaitDelay`                 |
| ServeIEnumerables (**bool**)                       |                          bool | true          |                                           Allows `IEnumerable<T>` to be injected with a list of every service implementing `T`                                            |



## `[Service]`
| property |          type | default value                     |                        description                         |
| :------- | ------------: | :-------------------------------- | :--------------------------------------------------------: |
| Version  |        double | -0.0                              |                  version of this service                   |
| Serving  | ServingMethod | `Injector.Defaults.ServingMethod` | how properties and fields of this service should be served |

## `[Served]`
| property        |                          type | default value |                   description                    |
| :-------------- | ----------------------------: | :------------ | :----------------------------------------------: |
| TargetVersion   |                        double | 0.0           |         target version for this service          |
| TargetingMethod | ServedVersionTargetingMethod? | null          | version targeting method for this property/field |


## `Injector.Defaults`
|       | name          |           type | value                          |                  description                   |
| ----: | :------------ | -------------: | :----------------------------- | :--------------------------------------------: |
| const | ServingMethod | ServingMethods | Fields \| Properties \| Strict |             default serving method             |
| const | ServeAll      | ServingMethods | Fields \| Properties           | serve everything ignoring the Served attribute |