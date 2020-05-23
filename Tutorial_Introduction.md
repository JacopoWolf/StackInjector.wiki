<h1> 
    <img src="https://raw.githubusercontent.com/JacopoWolf/StackInjector/master/logo/StackInjector_logo_notext.svg" height="35px" /> 
    StackInjector Tutorial - Introduction
</h1>

![GitHub labels](https://img.shields.io/github/labels/jacopowolf/stackinjector/tutorial)

- [Basics](#basics)
- [Important concepts](#important-concepts)
- [Your first app](#your-first-app)
- [Customize settings](#customize-settings)
- [Versioning](#versioning)
- [Special Injections](#special-injections)
  - [Services IEnumerable](#services-ienumerable)

## Basics

StackInjector treats dependency injection as an object itself.

A **stack** of automatically instantiated and injected dependencies is wrapped in a `StackWrapper`, of which you can call the `EntryPoint()` method that starts the whole logic of your application.

Everything starts from an **entry point**, and from that everything is instantiated and injected upon need, following a structure like in the example below:


```txt
--- example ---

|Service| 
    ↑      ↖
|Service| |Service|
    ↑        ↑
     |ENTRY|        
```

Another important concept for this library, different from other dependency injection libraries, is that everything must be explicit, no behaviour should be hidden and no action should be performed without the user knowing it.

## Important concepts

- Classes are **services** for other classes, except for the entry point, which can be considered like the "Main" of the stack.
- Service classes MUST be explicitly marked with `[Service]`, otherwise an exception is thrown. 
- injected dependencies must be explicitly marked with `[Served]`, otherwise they'll be left to `null`. This behaviour can be modified with the *Serving* parameter of the `[Served]` attribute. 
- `Injector.From<T>()` accepts only a type of class/interface extending `IStackEntryPoint`, same for asyncronous wrappers. Covered in the advanced tutorial.
- `IStackEntryPoint.EntryPoint()` must return an object. If in your logic there's no return type, `return null`.


## Your first app

To start, include **StackInjector** in your dependencies.

Then you can start right away writing some basic code:

```cs
using StackInjector;

class MyApp
{
    public static void Main (string[] args)
    {
        Injector.From<IMyAppBase>.Start();
    }
}
```

let's now define `IMyAppBase` and an implementation. Let's then add another class, `IAwesomeFilter`

```cs
using StackInjector;
using StackInjector.Attributes;

interface IMyAppBase : IStackEntryPoint
{
    int ListenForInput();
}

[Service]
class MySimpleAppBase : IMyAppBase
{

    [Served]
    IAwesomeFilter Filter { get; set; }

    public int ListenForInput()
    {
        // some abstract listening logic

        // listened for something! quick, filter it
        Console.WriteLine( this.Filter.IsNice( input ) );
    }

    public object EntryPoint()
    {
        // your base LOGIC starts HERE

        // a simple example, loop of listening for some input to manage for 100 times
        for ( int i = 0; i < 100; i++ )
            this.ListenForInput();

        // since EntryPoint must return an object
        // if you don't return anything simply return null
        return null;
    }
}

```

Now, if you got it, the `IAwesomeFilter` implementation will look something like the following:

```cs
[Service]
class MyAwesomeFilter : IAwesomeFilter
{
    public bool IsNice ( int input ) => input == 69;
}
```

**Notes**

- it's not necessary to mark an entry point with `[Service]` if the stack uses directly the class instead of its interface as entry point


## Customize settings

You might want to change some of the default behaviors, or you might want to register a different assembly.
This could be achieved simply by specifying a new `StackWrapperSettings`.

To create a new one, the best practice is to get the default one and edit it from there.
```cs
using StackInjector.Settings;
```
```cs
// example
var settings = 
    StackWrapperSettings.Default
    .WhenNoMoreTasks( AsyncWaitingMethod.Timeout, 10000 )
    .TrackInstantiationDiff()
    .VersioningMethod( ServedVersionTargetingMethod.LatestMajor );
```

Every method returns the modified settings. 

See more in the [default settings](https://github.com/JacopoWolf/StackInjector/wiki/Default-Settings) page


## Versioning

It is possible to request a specific implementation of a class, and to override a service and change only some methods during testing.

Consider the following example:

```cs

interface IMyService 
{ 
    int SomeMethod(); 
    int AwesomeCall();
}

[Service(Version=1.0)]
class MyBasicImplementation : IMyService
{
    public int SomeMethod() => 42;
    public virtual int AwesomeCall() => 127;
}

[Service(Version=2.0)]
class MyAdvancedImplementation : MyBasicImplementation
{
    public override int AwesomeCall() => 128;
}

```

When you want to specify the implementation, you can directly note the specific class property with `[Served]`, like the following:
```cs
[Served]
MyAdvancedImplementation MyService {get; set;}
```

Or you can change the version of the service by generically calling a target version and specifying how you would like the versioning to be performed.

```cs
[Served(TargetVersion=2.0, VersioningMethod=ServedVersionTargetingMethod.LatestMinor)]
IMyService MyService {get; set;}
```

Both methods will assign an instance of *MyAdvancedImplementation* to the field.
This can also be controlled with a field specific targeting method (Exact, LatestMajor, LatestMinor. If not specified it will be left to none)


**Notes**

- if multiple classes share the same version number, the one first defined in the assembly will be chosen. This is also the default behavior of not versioning.
- if not specified, the default version of a service is `-0.0` and the default served target version version is `0.0`
- it's possible to use negative doubles to represent services in libraries that can be overridden by any class using said library, since even a 1.0 will be preferred
- consider that defining a default versioning method (different from None) in the settings might slow down initialization, since research across all classes is performed to find the best one for each property or field, with an approximate total execution of *O((n\*m)^2) with n=all classes; m=all properties and fields*. If versioning is requested only for one property, then it's not a big deal, since a single search is performed *O(n)*


## Special Injections

This library contains some interesting features for you to use and simplify your life.

### Services IEnumerable

In some cases in your application logic you want to find **every** service implementing a given interface, or even every sub-service of a main one (for example all classes implementing *MyServiceImp*).

You can achieve this easily:

```cs
[Service]
class FooService : IFooService
{
    [Served]
    IEnumerable<IFilterService> filters;
}
```


**Notes**

- you cannot use `IList<T>` or any other type different from `IEnumerable<T>`
- if there is no service for the specified class, an exception is thrown just like it would if no service was found. It's suggested to always have a default implementation.
- if you specify a versioning method and a target version the implementations will be sorted in descending order (for example, if you have { a(1.0), b(-0.0), c{3.0} } ) and you ask for them to be injected by major version, the order will be { c, a, b }

---

[continue](https://github.com/JacopoWolf/StackInjector/wiki/Tutorial_Advanced)