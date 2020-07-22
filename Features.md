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


Table of Contents
- [Injection](#injection)
  - [Versioning](#versioning)
    - [Major](#major)
    - [Minor](#minor)
    - [Exact](#exact)
  - [IEnumerable\<Service\>](#ienumerableservice)
  - [Serve Wrapper](#serve-wrapper)
  - [Instances diff](#instances-diff)
- [StackWrappers](#stackwrappers)
  - [Cloning](#cloning)
  - [Get Services](#get-services)



## Injection

### Versioning

You can manage multiple versions of the same service implementation using a double (*major.minor* version).

The following example shows how to declare the version of a service:
```cs
[Service(Version = 1.2)]
class MyService : IMyServiceInterface
{
  // implementation here
}

[Service(Version = 2.1)]
class MyNewService : MyService
{
  // override of some methods
}

```

This way, if we request to inject *IMyServiceInterface* and no versioning is specified, *MyService* will always be served because it's declared before *MyNewService*.

Now, consider *MyNewService* to have been implemented in a second moment, and in your application you always want to always use the latest implementation available. In this case, versioning comes handy:

```cs
[Service]
class MyApplication
{
  [Served(TargetingMethod = ServedVersionTargetingMethod.LatestMajor)]
  IMyServiceInterface MyService { get; set; }
}
```

In this example, all implementations of *IMyServiceInterface* are searched through to find the one with the latest absolute version, so an instance of *MyNewService* will be injected.

There are 3 version targeting methods:

#### Major

Always look for the latest implementation; meaning the one with the highest version number

```cs
[Served(TargetingMethod = ServedVersionTargetingMethod.LatestMajor)]
```

#### Minor

Minor versioning should also define a `TargetVersion` like in the following example:
```cs
[Served(TargetingMethod = ServedVersionTargetingMethod.Minor, TargetVersion = 2.0)]
```
This will look for the latest minor version implementation of said service; 
In the following example services with a major version different from 2 will be ignored.

If no `2.x` service is found, an `ImplementationNotFoundException` is thrown

#### Exact

Searches for service with the same version number

```cs
[Served(TargetingMethod = ServedVersionTargetingMethod.Exact, TargetVersion = 6.9)]
```
If no service with the exact version is found, an `ImplementationNotFoundException` is thrown



### IEnumerable\<Service\>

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

You might need to access the wrapper of a service inside its code. 
This can be achieved easily by first having the setting enabled (`RegisterWrapperAsService(true)`) and requesting a valid interface for your wrapper.

There are multiple interfaces in the wrapper hierarchy, and depending on what you want to do, you should declare a served field with the most restricted one.

- `ICloneableCore`: cloning the core of the containing wrapper.
- `IStackWrapperCore`: access settings, search for services.
- `IAsyncStackWrapperCore<T>`: if you know you're in an async StackWrapper and you know `T`.
- `IStackWrapper<T>` and `IAsyncStackWrapper<TEntry, TIn, TOut>`: if you know the type of wrapper you're inside and want to access every method.

Remember that if you request the wrong type of StackWrapper to be injected the implementation won't be found and an exception will be thrown.

### Instances diff
*WIP*


## StackWrappers

### Cloning
If you need multiple instantiations you might consider cloning and staring the same core and instances across multiple wrappers, for performance reasons.

In those cases cloning comes handy, since it allows to "clone" a wrapper and use its core and share instances.

To clone a wrapper, you must call `CloneCore`, which will convert the wrapper to an intermediary object, which can then be converted to the wrapper you prefer; similarly on how you would initialize new StackWrapper using the *Injector* static class.

```cs
[Service]
class MyClass
{
  [Served]
  readonly ICloneableCore wrapper;

  private IStackWrapper<MyOtherEntryClass> innerWrapper;
  

  public void MyLogic ()
  {
    // some logic here
    this.innerWrapper = this.wrapper.CloneCore().ToWrapper<MyOtherEntryClass>();

    innerWrapper.Entry.DoSomething(someVariable);

  }
}
```

it's also possible to use `ToAsyncWrapper<TEntry, TIn, TOut>` to convert to an *AsyncStackWrapper*.


### Get Services

Once injected, you can access the instances in your structure like in the following example:

```cs
var wrapper = Injector.From<IMyBaseClass>();

var foos_generic = wrapper.GetServices<IMyFooService>();
var coolFoo = wrapper.GetServices<CoolFooService>().First();
```

There isn't a *GetService* at singular, since the approach is to consider multiple possible implementations/extensions for every possible service.

If you have only one implementation, you can use LINQ to request the first (and only) element of the list.