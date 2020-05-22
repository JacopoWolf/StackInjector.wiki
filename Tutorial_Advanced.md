<h1> 
    <img src="https://raw.githubusercontent.com/JacopoWolf/StackInjector/master/logo/StackInjector_logo_notext.svg" height="35px" /> 
    StackInjector Tutorial - Advanced
</h1>

![GitHub labels](https://img.shields.io/github/labels/jacopowolf/stackinjector/tutorial)

- [Asynchronous Stacks](#asynchronous-stacks)
  - [Basics](#basics)
  - [Your first asynchronous stack](#your-first-asynchronous-stack)
  - [Notes](#notes)
- [Cloning a structure](#cloning-a-structure)
  - [Notes](#notes-1)


## Asynchronous Stacks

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


## Cloning a structure

There's another faster way to initialize an asynchronous wrapper, and it's to clone the structure of an already existing one.

first, to **reference** the StackWrapper **containing** the instantiated class, you can have it injected as a dependency.

You can do this by having a field or property of the generic structure cloning interface, valid for both sync and async wrappers

```cs
[Served]
IStackWrapperStructure wrapper;
```

Or if you know the type of wrapper your class will be wrapped in, you can specify the interface. 

```cs
[Served]
IAsyncStackWrapper asyncWrapper;

// OR

[Served]
ICloneableCore wrapper;
```

Then, from your entry point you can initialize a contained structure within itself, and it will share the already elaborated structure of the cloned wrapper.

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


### Notes

- cloning a wrapper when instantiating it inside another wrapper is faster, because it doesn't re-read the assembly
- you can override the settings on the clone passing a new one as parameter
- when cloning, the database of instances becomes shared, meaning that if you exit/dispose of an inner wrapper, all of the instances will still be alive in the outer wrapper database, unless you specify to dispose of them when the inner wrapper gets disposed with `TrackInstantiationDiff`