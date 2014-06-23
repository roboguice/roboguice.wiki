# Your First Singleton 

## Overview

1. Extend RoboActivity
2. Annotate your POJO with `@Inject`
3. Annotate your POJO class with `@Singleton`

## Your First Singleton

You should be familiar with injection of Pojos before reading this. See XXX.

```java
class MyActivity extends RoboActivity {
    @Inject Foo foo; // this will basically call new Foo();
}
```

This works out of the box for any POJO with a default constructor.

## Creating singletons

In the example above, every time a new instance of `MyActivity` is created, it will receive a new instance of `Foo`.

If we now annotate the class `Foo` with `@Singleton`, Roboguice will instantiate only one instance of `Foo` and inject this same instance everytime an injection of `Foo` is required. 

**⚠** Warning : When you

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

### RoboGuice 3.0 

The version 3.0 of RoboGuice, will introduce a new scope for fragments : `FragmentScope`. This scope spans for the entire lifecycle of a given fragment : the injections defined inside this scope will live as long as the fragment lives and will be destroyed when the fragment is destroyed.

See issue : 

Within a `FragmentScope`, it is possible to define singletons. Each `FragmentSingleton` will be instantiated only once within its associated `FragmentScope`: 

```java
public MyFragment extends RoboFragment {
  @Inject Foo foo;
  @Inject Bar bar;
}

public class Foo {
  @Inject Bar bar;
}

@FragmentSingleton
public class Bar {
}
```

In that case, every annotated field : `@Inject Foo foo;` will receive a different instance of `Foo`. On the opposite, all the annotated fields `@Inject Bar bar;`, within the same fragment scope will receive the same instance of `Bar` per fragment. For instance, in the example above, `myFragment.bar = myFragment.foo.bar`.