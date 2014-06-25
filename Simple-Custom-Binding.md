### Why custom bindings ?

Using custom bindings, you can bind a class or an interface to subclasses, or instances, or providers.

For instance, let's suppose we have : 
```java
public interface IFoo {}

public class Foo implements IFoo {}
```

Custom bindings will allow to bind the interface `IFoo` to the class `Foo`, so that every injection of `IFoo` will provide an instance of `Foo` : 

```java
public class MyActivity extends RoboActivity {
    //How to tell RoboGuice to inject an instance of Foo ?
    @Inject IFoo foo;
}
```

### Define custom bindings

To define custom bindings, you will have to create your own module(s). 
Modules can be easily defined since version 2.0 : 

1. [[Register modules in your `AndroidManifest.xml` file|Simple-Custom-Binding#register-modules-in-your-androidmanifestxml-file]]
2. [[Create classes that extend `AbstractModule`|Simple-Custom-Binding#create-classes-that-extend-abstractmodule]]


#### Register modules in your `AndroidManifest.xml` file

In your `AndroidManifest.xml` file, add some meta-data *inside* the `application` tag and list all the fully qualified class names of your modules, comma separated as follows : 

```xml
<application ...>
    <meta-data android:name="roboguice.modules"
               android:value="com.example.MyModule,com.example.MyModule2" />                
</application>
```

#### Create classes that extend `AbstractModule`

Each module class that was registered previously has to be created. Please note that these classes will be instantiated via reflection, read below to see which constructors are allowed.

```
package com.example;

public class MyModule extends AbstractModule { 
    //a default constructor is fine for a Module

    public void bind() {
        bind(IFoo.class).to(Foo.class);
    }
}

public class MyModule2 extends AbstractModule {
    //if your module requires a context, add a constructor that will be passed a context.
    private Context context;

    //with RoboGuice 3.0, the constructor for AbstractModule will use an `Application`, not a `Context`
    public MyModule( Context context ) {
        this.context = context;
    }

    public void bind() {
        bind(IFoo.class).toInstance( new Foo(context));
    }
}
```