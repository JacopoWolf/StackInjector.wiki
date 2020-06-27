![GitHub contributors](https://img.shields.io/github/contributors-anon/jacopowolf/stackinjector?color=informational&style=flat-square)
![Maintenance](https://img.shields.io/maintenance/yes/2020?style=flat-square)
![Nuget](https://img.shields.io/nuget/v/StackInjector?logo=nuget&style=flat-square)


<br/>
<p align="center">
<img src="https://raw.githubusercontent.com/JacopoWolf/StackInjector/master/logo/StackInjector_logo.svg" height="128" /> 
</p>

<h1 align="center">
<i>Features</i>
</h1>

<p align="center">
<img src="https://img.shields.io/badge/version-3.0-733575?style=for-the-badge"/>
<img src="https://img.shields.io/badge/made%20with-%E2%99%A5-FF69B4?style=for-the-badge"/>
</p>


---

**Work in Progress (wip)**

---


Table of Contents
- [Injection](#injection)
  - [Versioning](#versioning)
  - [IEnumerable\<Type\>](#ienumerabletype)
  - [Serve Wrapper](#serve-wrapper)
  - [Instances diff](#instances-diff)
- [StackWrappers](#stackwrappers)
  - [Cloning](#cloning)
  - [Get Services](#get-services)



## Injection

### Versioning

wip

### IEnumerable\<Type\>

It might happen that you want to search for every implementation of a certain service and iterate through all of them; you can do this by declaring an `IEnumerable` of the service you want injected. You can have them sorted and filtered by versioning.

```cs
[Service]
class RequestAllFoo
{
    [Served]
    IEnumerable<IFooService> foos;

    // the services in this enumerable will be sorted in descending order.
    // so for example { foo(2.4), foo(2.2), foo(2.0) }
    [Served(TargetingMethod = ServedVersionTargetingMethod.Minor, TargetVersion = 2.0)]
    IEnumerable<IFooService> latest_foos;


    void DoWork ()
    {
        // the foo fighters
        foreach ( var foo in this.foos )
            foo.Fight();
    }
}
```

What the code above does, is to request every service implementing `IFooService` and every class extending/inheriting from those services. 

You can always restrict the injected services by restricting the hierarchy, for example by requesting an `IEnumerable<SpecificFooService>`.


### Serve Wrapper
wip

### Instances diff
wip


## StackWrappers

### Cloning
wip

### Get Services

Once injected, you can access the instances in your structure like in the following example:

```cs
var wrapper = Injector.From<IMyBaseClass>();

var foos_generic = wrapper.GetServices<IMyFooService>();
var coolFoo = wrapper.GetServices<CoolFooService>().First();
```

There isn't a *GetService* at singular, since the approach is to consider multiple possible implementations/extensions for every possible service.

If you have only one implementation, you can use LINQ to request the first (and only) element of the list.