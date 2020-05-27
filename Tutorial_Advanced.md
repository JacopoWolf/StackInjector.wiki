<h1> 
    <img src="https://raw.githubusercontent.com/JacopoWolf/StackInjector/master/logo/StackInjector_logo_notext.svg" height="35px" /> 
    StackInjector Tutorial - Advanced
</h1>

![GitHub labels](https://img.shields.io/github/labels/jacopowolf/stackinjector/tutorial)
![Updated to](https://img.shields.io/badge/updated_for-v2.3_and_later-informational)
![Latest Version](https://img.shields.io/nuget/vpre/StackInjector)


- [Asynchronous Stacks :twisted_rightwards_arrows:](#asynchronous-stacks-)
  - [Basics](#basics)
  - [Your first asynchronous stack](#your-first-asynchronous-stack)
  - [Notes](#notes)
- [Special Injections :art:](#special-injections-)
  - [Access the wrapper from within](#access-the-wrapper-from-within)
  - [Find all in `IEnumerable<IService>`](#find-all-in-ienumerableiservice)
- [Find a service :mag:](#find-a-service-)
- [Cloning a structure :busts_in_silhouette:](#cloning-a-structure-)
- [Generics :inbox_tray:](#generics-)
  - [Synchronous](#synchronous)
  - [Asynchronous](#asynchronous)


## Asynchronous Stacks :twisted_rightwards_arrows:

### Basics

It's possible to use an `IAsyncStackWrapper` to asynchronously perform tasks starting from a specific entry point.

The way this works, is that you **submit** an object to elaborate, and somewhere else in your code you can wait asynchronously for the results.

### Your first asynchronous stack

To begin with, include **StackInjector** in your dependencies.

Then, you can initialize a new `IAsyncStackWrapper` by writing:

```cs
using StackInjector;
using StackInjector.Attributes;

class MyElaborationEntryPoint : IAsyncStackEntryPoint
{
    // you can have how many services you like here.
    // this is a shorted example
    [Served]
    IMyOtherService exampleService;

    

    public async Task<object> Digest (object item, CancellationToken cancellationToken)
    {
        // unfortunately for now you have to cast objects in entry points.
        // note that this can also be any object of choice, 
        // even a tuple for multiple parameters
        var roughItem = (double)item;

        var refinedItem = 
            await 
                this
                .exampleService
                .AsyncOperation( myItem );

        return 
            await 
                this
                .anotherExampleService
                .AnotherAsyncOperation( refinedItem );
    }

}

```


Then create a new asynchronous stack wrapper from the factory class
```cs
using var asyncWrapper = Injector.AsyncFrom<MyElaborationEntryPoint>();
```

note that we're not Starting the wrapper, as there's no reason to do that. In an asynchronous method in your code, you have to start waiting each completed item:

```cs
await foreach ( var result in asyncWrapper.Elaborated<double> )
    DoSomethingWithResult( result );
```

then, submitting new tasks is as simple as 
```cs
asyncWrapper.Submit( sourceItem );
```

whenever you want to stop serving items, remember asyncWrapper is an `IDisposable`, so you can explicitly call
`asyncWrapper.Dispose();` somewhere else where you have access to the wrapper to stop the relative `Elaborated<T>()` method to wait for new items to be completed.


### Notes

- an `IAsyncStackWrapper` is not an `IStackWrapper`. They're two different types.
- `IAsyncStackWrapper.Elaborated<T>()` will **wait indefinitely**, unless the relative setting is modified, for new tasks to be submitted if everything has been done. Remember to **stop it** by disposing the wrapper somewhere else in your code or by breaking the loop with `break;` in a custom condition.
- You should check che cancellation token in the `Digest` method, and if you use Task.Run() remember to pass it as a parameter.


## Special Injections :art:

This library contains some interesting features for you to use and simplify your life.

### Access the wrapper from within

To **reference** the StackWrapper **containing** the instantiated class, you can have it injected as a dependency.

You can do this by having a field or property of the generic structure cloning interface, valid for both sync and async wrappers

```cs
[Served]
ICloneableCore wrapper;
```
or
```cs
[Served]
IStackWrapper wrapper-;
```

It's suggest to 


### Find all in `IEnumerable<IService>`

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
- if there is no service for the specified class the enumerable will be left empty.
- if you specify a versioning method and a target version the implementations will be sorted in descending order (for example, if you have { a(1.0), b(-0.0), c{3.0} } ) and you ask for them to be injected by major version, the order will be { c, a, b }

## Find a service :mag:

You might need to find a service inside of a StackWrapper and do some operation with it, you can do it with 

```cs
wrapper.GetServices<IService>();
```

this will return an IEnumerable of every valid instantiated service implementing/extending the specified type. 

If you use a service class instead of an interface you could be confident the first item will be the one you specified.

Differently from the [injection counterpart](#find-all-in-ienumerableiservice) no versioning is performed

## Cloning a structure :busts_in_silhouette:

There's another faster way to initialize an asynchronous wrapper, and it's to clone the structure of an already existing one.



From your entry point you can initialize a contained structure within itself, and it will share the already elaborated structure of the cloned wrapper.

```cs
using var clonedWrapper = 
    this.wrapper
    .CloneCore()
    .ToWrapper<AnotherEntryPoint>();
clonedWrapper.Start();
```

obviously there's also a method for asynchronous wrappers

```cs
using var clonedAsyncWrapper = 
    this.wrapper
    .CloneCore()
    .ToAsyncWrapper<MyAsyncEntryPoint>();
```


**Notes**

- cloning a wrapper when instantiating it inside another wrapper is faster, because it doesn't re-read the assembly
- you can override the settings on the clone passing a new one as parameter
- when cloning, the database of instances becomes shared, meaning that if you exit/dispose of an inner wrapper, all of the instances will still be alive in the outer wrapper database, unless you specify to dispose of them when the inner wrapper gets disposed with `TrackInstantiationDiff`

## Generics :inbox_tray:

Generics are found in the namespace `StackInjector.Wrappers.Generic`

Remember you can always customize the settings of those wrappers passing a StackWrapperSettings as a parameter

### Synchronous

An `IStackWrapper<T>` is practically the same as the normal stackwrapper, but doesn't require `T` to be an `IStackEntryPoint`.

You can initialize it with
```cs
using var wrapper = Injector.OutOf<IMyApplication>();
```

*the method is named OutOf to not conflict with From since they have the same signature*


Then you choose how to start the wrapper

```cs
wrapper.Start( app => app.StartLogic() );
```

*Start* has an overload using *Func*, meaning your wrapper can also have a return value.


### Asynchronous

Differently from the synchronous counterpart, asynchronous generic stack wrappers are different from the normal ones.

To begin with, you must specify a delegate with your custom logic on how to elaborate submitted items


```cs
// you must specify the submitted type and the return type 
// in this example, int is the submitted type and string is the return type
using var asyncWrapper = 
    Injector.AsyncFrom<IMyApplication, int, string>
    (
        async (app, submittedItem, cancellationToken)
            => await app.MyElaborationFunc( submittedItem, cancellationToken );
    )
```


Now let's dig into a possible implementations of *IMyApplication*
```cs
[Service]
class MyApplication : IMyApplication
{
    // other injected services here


    public async Task<string> MyElaborationFunc( int item, CancellationToken token )
    {
        // always check for the cancellation token
        if (token.IsCancellationRequested)
            return;

        var response = await this.SomeService.Request(item);

        return response.ToString();

    }
}
```


or you can always use `Task.Run`:

```cs
using var asyncWrapper = 
    Injector.AsyncFrom<IMyApplication, int, string>
    (
        async (app, item, token)
            => await Task.Run( () => app.Elaborate(item) , token );
    )
```

if you take this approach, **always** remember to pass the cancellation token to Task.Run.