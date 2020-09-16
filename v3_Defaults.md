<p align="center">
<img src="https://img.shields.io/nuget/v/StackInjector?logo=nuget&label=">
<br><br>
<img src="https://raw.githubusercontent.com/JacopoWolf/StackInjector/master/logo/StackInjector_logo.svg" height="96" /> 
</p>

<h1 align="center">
<i>Tutorial</i>
</h1>

<p align="center">
<img src="https://img.shields.io/badge/updated_for-3.0.x-733575?style=for-the-badge"/>
</p>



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