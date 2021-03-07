<p align="center">
<img src="https://raw.githubusercontent.com/JacopoWolf/StackInjector/master/logo/StackInjector_logo.svg" height="96" /> 
</p>

<h1 align="center">
<i>Tutorial</i>
</h1>



Table of Contents
- [Settings v3](#settings-v3)
  - [Standard](#standard)
  - [Subtraction](#subtraction)
- [Settings v4](#settings-v4)
  - [Mask](#mask)
  - [Runtime](#runtime)
  - [Injection](#injection)
- [Attributes](#attributes)
  - [Service](#service)
  - [Served](#served)


## Settings v3

:warning: `V3 is going to be deprecated soon.`

### Standard

| method                    |        option | type                          |            value             |
| :------------------------ | ------------: | :---------------------------- | :--------------------------: |
| RegisterEntryAssembly     |      register | bool                          |             true             |
| RegisterWrapperAsService  |      register | bool                          |             true             |
| InjectionVersioningMethod |  targetMethod | ServedVersion TargetingMethod |             None             |
|                           |     @override | bool                          |            false             |
| InjectionServingMethod    |       methods | ServingMethods                | (Fields\|Properties\|Strict) |
|                           |     @override | bool                          |            false             |
| TrackInstantiationDiff    |         track | bool                          |            false             |
|                           |   callDispose | bool                          |            false             |
| WhenNoMoreTasks           | waitingMethod | AsyncWaitingMethod            |             Exit             |
|                           |      waitTime | int                           |             1000             |
| ServeIEnumerables         |         serve | bool                          |             true             |


### Subtraction

*used when you want to use `[Ignored]` rather than `[Served]` on properties everywhere.*

Modification from the [Standard settings](#standard):

| method                 |    option | type           |          value           |
| ---------------------- | --------: | :------------- | :----------------------: |
| InjectionServingMethod |   methods | ServingMethods | **(Fields\|Properties)** |
|                        | @override | bool           |         **true**         |


## Settings v4

settings in v4 differ from v3 in that they are modular.

- **Default**
  | option           | value    |
  | ---------------- | -------- |
  | MaskOptions      | Disabled |
  | InjectionOptions | Default  |
  | RuntimeOptions   | Default  |
- **BySubtraction**
  | option           | value                                              |
  | ---------------- | -------------------------------------------------- |
  | MaskOptions      | Disabled                                           |
  | InjectionOptions | Default                                            |
  |                  | `.ServingMethods(DefaultConstants.ServeAll, true)` |
  | RuntimeOptions   | Default                                            |

### Mask
```cs
public sealed class Mask : HashSet<Type>, IOption
```

- **WhiteList**
- **BlackList**
- **Disabled**

### Runtime
```cs
public sealed class Runtime : IOption
```

- **Default**
  | method          |        option | type                 | value  |
  | :-------------- | ------------: | :------------------- | :----: |
  | WhenNoMoreTasks | waitingMethod | `AsyncWaitingMethod` | `Exit` |
  |                 |      waitTime | int                  |  500   |


### Injection
```cs
public sealed class Injection : 
```
- **Default**
  | method                                                 |               value                |
  | :----------------------------------------------------- | :--------------------------------: |
  | VersioningMethod(`ServedVersionTargetingMethod`, bool) |           `None`, false            |
  | ServingMethod(`ServingMethods`,bool)                   | `Properties\|Fields\|Strict`,false |
  | RemoveUnusedTypesAfterInjection(bool)                  |               false                |
  | LimitInstancesCount(uint)                              |                128                 |
  | ServeIEnumerables(bool)                                |                true                |
  | TrackInstantiationDiff(bool,bool)                      |            false,false             |


## Attributes

### Service
| property | type                 |   value   |
| :------- | :------------------- | :-------: |
| Version  | double               |   -0.0    |
| Pattern  | InstantiationPattern | Singleton |
| Serving  | ServingMethod        |  *unset*  |


### Served

| property        | type                         |  value  |
| :-------------- | :--------------------------- | :-----: |
| TargetVersion   | double                       |   0.0   |
| TargetingMethod | ServedVersionTargetingMethod | *unset* |
