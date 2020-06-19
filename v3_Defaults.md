![GitHub contributors](https://img.shields.io/github/contributors-anon/jacopowolf/stackinjector?color=informational&style=flat-square)
![Maintenance](https://img.shields.io/maintenance/yes/2020?style=flat-square)
![Nuget](https://img.shields.io/nuget/v/StackInjector?logo=nuget&style=flat-square)


<br/>
<p align="center">
<img src="https://raw.githubusercontent.com/JacopoWolf/StackInjector/master/logo/StackInjector_logo.svg" height="128" /> 
</p>

<h1 align="center">
<i>Default Settings</i>
</h1>

<p align="center">
<img src="https://img.shields.io/badge/version-3.0-733575?style=for-the-badge"/>
<img src="https://img.shields.io/badge/made%20with-%E2%99%A5-FF69B4?style=for-the-badge"/>
</p>


---

Table of Contents
- [Settings](#settings)
  - [Standard](#standard)
  - [Subtraction](#subtraction)
- [Attributes](#attributes)
  - [Service](#service)
  - [Served](#served)



## Settings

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