<p align="center">
<img src="https://raw.githubusercontent.com/JacopoWolf/StackInjector/master/logo/StackInjector_logo.svg" height="96" /> 
</p>

<h1 align="center">
<i>Examples</i>
</h1>


**:warning: this page is still a work in progress :wrench:**


Table of Contents
- [Simple Injection](#simple-injection)

## Simple Injection

Foos.cs
```cs
using StackInjector.Attributes;

interface IFoo {
    int Fight();
}

[Service]
class Foo : IFoo {

    [Served]
    WeaponService fightWith;

    [Served]

    int Fight ( string enemy ) {
        // some logic here
    }
}

[Service]
class WeaponService {
    // some stuff in here
}
```

Main.cs
```cs
using StackInjector;

class Program{
    public static void Main (string[] args) {

        // if you ever used ASP.NET you should be familiar with this patter for managing settings.

        // you could also use StackWrapperSettings.Empty, but you'd have to set everything up scratch. 
        //note: if no setting is passed to From<T>() Default will be used

        var settings = 
            StackWrapperSettings
            .Default
            .RemoveUnusedTypesAfterInjection();


        // this is a StackWrapper. 
        //From here you can work with your dependency-injected stack of classes.
        var wrapper = Injector.From<IFoo>(settings);

        // Entry is an injected instance of the type you passed to From<T>
        wrapper.Entry.Fight( "a bad guy" );

        // if you prefer, you could use delegates
        wrapper.Start( foo => foo.Fight("dummy") );

        // you are just calling the Fight() method on a dependency injected instance of Foo
        // the first implementation of IFoo found in the current assembly
    }
}
```