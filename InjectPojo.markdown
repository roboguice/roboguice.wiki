# Your First POJO Injection

## Overview

1. Extend RoboActivity
2. Annotate your POJO with @Inject

## Your First POJO Injection

In addition to Views, Resources, Services, and other android-specific things, RoboGuice can inject Plain Old Java Objects. By default Roboguice will call a no argument constructor on your POJO, so you should make sure you have one.

```java
class MyActivity extends RoboActivity {
    @Inject Foo foo; // this will basically call new Foo();
}
```

This works out of the box for any POJO with a default constructor.

## Injecting with constructor arguments

What if you don't want to use the default constructor?  If you want to use a specific constructor, you have two options:

1. You can annotate your POJO's constructor.
2. You can create a provider and a binding.

The later option is covered in a seperate article on this wiki, so please look there if you want to know more about bindings and providers. For now we'll briefly look at the first option.

Let's assume that our `Foo` has a constructor that requires an instance of `Bar`. If we now annotate Foo's constructor with `@Inject` Roboguice will use this constructor instead of the default constructor.  

```java
class Foo {
    Bar bar;
    
    @Inject
    public Foo(Bar bar) {
        this.bar = bar;
    }
}
```

But where will RoboGuice get an instance of `Bar` to use?  It will follow the same rules as all other injections, namely it will use Bar's default constructor unless Bar has an `@Inject` attribute on one of its constructors.

## Injecting with Field injection

We've shown you how to initialize `Foo` using a default constructor and an `@Inject` annotated constructor.  However, there's another way to initialize values that works in conjunction with these two techniques, which is to use Field injection.

You're already familiar with Field injection from [[View tutorial...]] and [[Resource tutorial...]], but the general idea is to add your Injection annotations directly onto Foo's fields.

```java
class Foo {
    @Inject Bar bar;
    
    // Roboguice doesn't need a constructor, but you might...
}
```

When RoboGuice creates an instance of `Foo`, it will first create an instance of `Bar` and inject it directly into the field named `bar`.  This example is exactly equivalent to the Constructor injection example used above.  It has the advantage of being more succinct and easier to read, but it has the disadvantage of being harder to use if you ever need to use `Foo` in a regular java program that doesn't use RoboGuice, since there's no constructor to call that can initialize `bar`!

Whether you use Field or Constructor injection is up to you.  You can find more information about the various kinds of Injections here: [[http://code.google.com/p/google-guice/wiki/Injections]]