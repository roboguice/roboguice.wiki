Solutions to common injection dilemmas

Static injection of Providers for when you can't avoid the `new` operator
-------------------------------------------------------------------------

When using Dependency Injection you typically eschew the use of `new`. Instead of using `new` you rely on the Guice injector to manage the creation and injection of instances for you, usually by using `@Inject` annotations.

This can pose a problem for creating instances of classes where it's impossible or simply inconvenient to avoid new. Perhaps `new` is called from deep within a library somewhere, or perhaps you need to instantiate many of these objects and don't want to introduce an explicit dependency on `getInjector()`.

Whatever the reason, you can use the following pattern to get around this limitation:


    // This will work for POJOs (Plain Old Java Objects)
    public class Foo {
        @Inject protected static Provider<Context> contextProvider;

        protected Context context = contextProvider.get();

        public String doSomething() {
            return context.getResources().getString( ... );
        }
    }


Or:


    // This will work special Android lifecycle classes like Service and Activity
    // that require methods like onCreate() to be called before you can use the instance.
    public class Bar extends RoboActivity {
        @Inject protected static Provider<Context> contextProvider;
        protected Context context;

        protected void onCreate( Bundle bunde ) {
            context = contextProvider.get();
        }

        public String doSomething() {
            return context.getResources().getString( ... );
        }
    }

When new instances of `Foo` and `Bar` are initialized the `context` parameter will be automatically populated with a context from the `contextProvider`.

In order for this to work, you'll also need to register `Foo` and `Bar` for static injection. In your `Module` definition, add the following line to `configure()`:


    protected void configure() {
        requestStaticInjection( Foo.class );
        requestStaticInjection( Bar.class );
    }


Note that this technique has a serious disadvantage: like all classes that rely on static singletons (whether injected or not), its ability to be subclassed and re-used has been somewhat [compromised](http://en.wikipedia.org/wiki/Singleton_pattern#Drawbacks). If you're using `Foo` within a single mobile application, this may not be a serious trade-off, but it's something to be aware of.

Using an Injector to manually inject your objects
-------------------------------------------------

Sometimes you need to create objects yourself using `new`. In these cases, it can be handy to know that you can get an Injector to do this in a couple of different ways.

The easiest way is to simply inject the injector.


    @Inject protected Injector injector;

    public void doSomething() {
        ...
        final T something = new T();
        injector.inject( something )
        ...
    }


Alternatively, if you have a `RoboActivity` or one of its cousins, you can access the injector directly by using its `InjectorProvider.getInjector()` interface.
