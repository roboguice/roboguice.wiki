What's New in RoboGuice 2

What's New in RoboGuice 2
=========================

RoboGuice 2 is a significant upgrade over RoboGuice 1.1. It focuses on three main areas:

1.  Stability improvements
2.  Fragment support
3.  Added Convenience

Stability Improvements
----------------------

RoboGuice 1 relied on a stack of activities to keep track of what the foremost context was. While this worked fine in most cases, there were a number of corner cases that could cause the stack to get off track, and once off track your app could start seeing some pretty strange behavior.

Beginning with RoboGuice 2 we've completely revamped this system, removing the context stack and replacing it with a context-specific child injector. This ensure that each context will *always* have the correct context as long as it's using its own injector.

The Groupon application does some sophisticated things with injection, and switching to RoboGuice 2 completely eliminated some of the strange crashes we had seen on earlier versions of the app.

Fragment Support
----------------

Android 3.0 Honeycomb brought with it the introduction of Fragments as a way to manage UI components within and across Activity boundaries. RoboGuice 2 now includes support for Fragments, meaning that you can now inject Views, Resources, POJOs, and other items into Fragments just as you can with Activities and Services.

Added Convenience
-----------------

A major priority for RoboGuice 2 was to make it even easier to get started with dependency injection in your Android applications. You can now:

-   Get started right away by simply subclassing from RoboActivity. No need to create your own RoboApplication any longer.
-   Access the injector for your context at any time by calling `RoboGuice.getInjector(Context)`. This is great for injecting views into custom Views, or any other time when you don't have control over how an object gets instantiated.
-   The option to specify your module using a simple XML resource instead of implementing your own Application.

