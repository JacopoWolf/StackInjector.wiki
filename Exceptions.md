<p align="center">
<img src="https://raw.githubusercontent.com/JacopoWolf/StackInjector/master/logo/StackInjector_logo.svg" height="96" /> 
</p>

<h1 align="center">
<i>Exceptions</i>
</h1>


Table of Contents
- [`StackInjectorException`](#stackinjectorexception)
- [Not found](#not-found)
  - [`ImplementationNotFoundException`](#implementationnotfoundexception)
  - [`ServiceNotFoundException`](#servicenotfoundexception)
- [Injection](#injection)
  - [`NotAServiceException`](#notaserviceexception)
  - [`MissingParameterlessConstructorException`](#missingparameterlessconstructorexception)
  - [`NoSetterException`](#nosetterexception)
  - [`InvalidEntryTypeException`](#invalidentrytypeexception)


## `StackInjectorException`

The base exception class from which every other custom exception inherits.

## Not found

### `ImplementationNotFoundException`

_Thrown when an implementation for an interface has not been found._

Also thrown when versioning and a valid version is not found.

**solution:** implement the interface.


### `ServiceNotFoundException`

_Thrown when a type for a service has not been found._

The class or interface you wanted as served is not in a registered assembly.

Probably caused when you're using multiple projects.


**solution:** modify the settings to register the assembly of the service you want.
```cs
var settings = StackWrapperSettings.Default
    .RegisterAssemblyOf<MyService>();

Injector.From<Something>(settings); // ...
```


## Injection

### `NotAServiceException`

_Thrown when the specified class is NOT a marked with `[Service]` attribute_

**cause:**
```cs
class MyService {}
```

**solution:**
```cs
[Service] // add the attribute
class MyService {}
```

_note:_ you could also disable strict checks in settings, but it's not suggested.

### `MissingParameterlessConstructorException`

_Thrown when a class has no parameterless constructor to call._

**cause:**
```cs
[service]
class MyService 
{
    public MyService (int par) 
    {  
        // stuff
    }
}
```

**solution:**
```cs
[service]
class MyService 
{

    public MyService () {} // add default constructor

    public MyService (int par) // you could've also removed this.
    {  
        // stuff
    }
}
```

### `NoSetterException`

_Thrown when the specified type has a field/property without a setter_

**cause:**
```cs
[service]
class MyService 
{
    [Served]
    MyOtherService service {get;}
}
```

**solution:**
```cs
[service]
class MyService 
{
    [Served]
    MyOtherService service {get; set;}
}
```
_note:_ you can add a setter to `readonly` properties and injection will still work.


### `InvalidEntryTypeException`

_Thrown when the entry point is invalid._

**causes:**

```cs
// SOLUTION: AlwaysCreate is not a valid pattern for an entry point
[Service(Pattern = InstantiationPattern.AlwaysCreate)]
private class InvalidEntryTypeThrower { }
```

- trying to get an entry of a non-injected StackWrapper.
