IF YOU ENCOUNTER THIS ERROR, PLEASE STAR [THIS BUG](http://code.google.com/p/google-guice/issues/detail?id=681)



Dealing with a guice ComputationException due to StackOverflowError is not limited to RoboGuice, but it's more likely to come up in Android situations than it is in standard java due to Android's limited stack size.

Here's an example of an error you might encounter when using guice 3.0:


    11-01 14:28:30.555 E/AndroidRuntime( 4325): Caused by: com.google.inject.internal.util.$ComputationException: com.google.inject.internal.util.$ComputationException: com.google.inject.internal.util.$ComputationException: com.google.inject.internal.util.$ComputationException: com.google.inject.internal.util.$ComputationException: com.google.inject.internal.util.$ComputationException: com.google.inject.internal.util.$ComputationException: com.google.inject.internal.util.$ComputationException: com.google.inject.internal.util.$ComputationException: com.google.inject.internal.util.$ComputationException: com.google.inject.internal.util.$ComputationException: com.google.inject.internal.util.$ComputationException: java.lang.StackOverflowError
    11-01 14:28:30.555 E/AndroidRuntime( 4325):     at com.google.inject.internal.util.$MapMaker$StrategyImpl.compute(MapMaker.java:553)
    11-01 14:28:30.555 E/AndroidRuntime( 4325):     at com.google.inject.internal.util.$MapMaker$StrategyImpl.compute(MapMaker.java:419)
    11-01 14:28:30.555 E/AndroidRuntime( 4325):     at com.google.inject.internal.util.$CustomConcurrentHashMap$ComputingImpl.get(CustomConcurrentHashMap.java:2041)
    11-01 14:28:30.555 E/AndroidRuntime( 4325):     at com.google.inject.internal.FailableCache.get(FailableCache.java:50)
    11-01 14:28:30.555 E/AndroidRuntime( 4325):     at com.google.inject.internal.ConstructorInjectorStore.get(ConstructorInjectorStore.java:49)
    11-01 14:28:30.555 E/AndroidRuntime( 4325):     at com.google.inject.internal.ConstructorBindingImpl.initialize(ConstructorBindingImpl.java:125)
    11-01 14:28:30.555 E/AndroidRuntime( 4325):     at com.google.inject.internal.InjectorImpl.initializeJitBinding(InjectorImpl.java:521)
    11-01 14:28:30.555 E/AndroidRuntime( 4325):     at com.google.inject.internal.InjectorImpl.createJustInTimeBinding(InjectorImpl.java:847)
    11-01 14:28:30.555 E/AndroidRuntime( 4325):     at com.google.inject.internal.InjectorImpl.createJustInTimeBindingRecursive(InjectorImpl.java:772)
    11-01 14:28:30.555 E/AndroidRuntime( 4325):     at com.google.inject.internal.InjectorImpl.getJustInTimeBinding(InjectorImpl.java:256)
    11-01 14:28:30.555 E/AndroidRuntime( 4325):     at com.google.inject.internal.InjectorImpl.getBindingOrThrow(InjectorImpl.java:205)
    11-01 14:28:30.555 E/AndroidRuntime( 4325):     at com.google.inject.internal.InjectorImpl.getInternalFactory(InjectorImpl.java:853)
    11-01 14:28:30.555 E/AndroidRuntime( 4325):     at com.google.inject.internal.BoundProviderFactory.notify(BoundProviderFactory.java:44)
    11-01 14:28:30.555 E/AndroidRuntime( 4325):     at com.google.inject.internal.ProcessedBindingData.runCreationListeners(ProcessedBindingData.java:50)
    11-01 14:28:30.555 E/AndroidRuntime( 4325):     at com.google.inject.internal.InternalInjectorCreator.initializeStatically(InternalInjectorCreator.java:133)
    11-01 14:28:30.555 E/AndroidRuntime( 4325):     at com.google.inject.internal.InternalInjectorCreator.build(InternalInjectorCreator.java:106)
    11-01 14:28:30.555 E/AndroidRuntime( 4325):     at com.google.inject.Guice.createInjector(Guice.java:95)
    11-01 14:28:30.555 E/AndroidRuntime( 4325):     at com.google.inject.Guice.createInjector(Guice.java:83)
    11-01 14:28:30.555 E/AndroidRuntime( 4325):     at roboguice.RoboGuice.setBaseApplicationInjector(RoboGuice.java:92)
    11-01 14:28:30.555 E/AndroidRuntime( 4325):     at com.groupon.GrouponApplication.setGrouponApplicationInjector(GrouponApplication.java:179)
    11-01 14:28:30.555 E/AndroidRuntime( 4325):     at com.groupon.GrouponApplication.onCreate(GrouponApplication.java:44)
    11-01 14:28:30.555 E/AndroidRuntime( 4325):     at android.app.Instrumentation.


Unfortunately, this stack trace tells you very little that you need to know in order to debug your problem. Each ComputationException corresponds to a type that guice is trying to construct for you. The first ComputationException is the first type, the second is one that the first depends on, the third is one that the second depends on, etc.

What's happening is that the length of the dependency chain is too long to fit into poor little Android's stack, so you're running out of stack frames before guice can finish computing all of the dependencies.

To figure out what types are in the dependency chain, you'll need a debugger. Attach your debugger to your app, set an exception breakpoint for any StackOverflowErrors, then examine the frame list to try to figure out what type is being constructed in each frame. In guice 3, look for `FailableCache.get()` in the frame list. The key field will tell you what type is being constructed.

Go down through the entire list of frames, and for each `FailableCache.get()` write down the type that's being constructed. When you're done, you'll have your dependency chain.

To fix the problem you'll need to break that chain so that you don't exceed the max number of frames available to Android (which varies by OS version and probably by device).

Picking where to break the chain is a bit of an art. TODO clarify the art.

Once you've decided where to break the chain, you can do so by removing the injection in the parent class, and instead dynamically getting the dependency directly from RoboGuice by calling `RoboGuice.getInjector(context).getInstance(MyDependency.class)`. By doing this in the method(s) that use the dependency instead of at construction time, you break the dependency chain and hopefully fix your StackOverflowError.

If you continue to get a ComputationException and StackOverflowError, you likely have another dependency chain to shorten. Repeat this procedure until you've successfully worked around the problem, and/or move the break to a different location.

### Example

As an example, I had a dependency chain in one app that looked like the following:


    HttpClientProvider ->
    SharedPreferencesCookieStore ->
    CountryService ->
    GoogleAnalyticsSessionManager ->
    Tracking ->
    LocationService ->
    EventManager


I removed CountryService's dependency on GoogleAnalyticsSessionManager using the trick described above.

I then had a new StackOverflowError with the following chain:


    HttpClientProvider
    SharedPreferenceCookieStore
    CountryService
    LocationService
    Tracking
    ContextScopedProvider<LoginService>
    LoginService


I broke this chain by removing CountryService's dependency on LocationService. Which gave me a new chain as follows:


    HttpClientProvider              
    SharedPreferenceCookieStore
    CountryService                                   
    Tracking
    ContextScopedProvider<LoginService>
    LoginService
    ShippingService


I removed Tracking's dependency on `ContextScopedProvider<LoginService>`, and my problem was solved.
