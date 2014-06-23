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