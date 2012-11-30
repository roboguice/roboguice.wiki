# Your First POJO Injection

## Overview

1. Extend RoboActivity
2. Annotate your POJO with @Inject

## Your First POJO Injection

You can also inject your own object instances. By default Roboguice will call a no argument constructor on your POJO, so you should make sure you have one.

```java
class MyActivity extends RoboActivity {
    @Inject Foo foo; // this will basically call new Foo();
}
```

This works out of the box. 

## Injecting with constructor arguments

If your POJO has dependencies it needs you have two options.

1. You can annotate your POJO's constructor.
2. You can create a provider and a binding.

The later option is covered in a seperate article on this wiki, so please look there if you want to know more about bindings and providers. We are gonna briefly look at the first option.

Let's assume that our `Foo` has a constructor that requires an instance of `Bar`. If we now annotate the constructor with `@Inject` Roboguice will attempt to instantiate the argument. Doing this it will follow the same rules as all other injections.

```java
class Foo {
    private Bar bar;
    
    @Inject
    public Foo(Bar bar) {
        this.bar = bar;
    }
}
```

If you only intend to use Roboguice to instanciate the class than you can also let Roboguice inject it directly into the member. This is more clear but do note that you lose the ability to provide the dependency yourself via a constructor as there is no constructor anymore.

```java
class Foo {
    @Inject private Bar bar;
    
    // Roboguice doesn't need a constructor, but you might...
}
```