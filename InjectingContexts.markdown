#### Strategies for injecting the various types of contexts

Just about everything you do in Android requires a Context object. Roboguice makes it easy to get a context whenever you need one via injection. Injecting a context is quite easy, but there are some subtleties you should know about as you get going.

When should you inject a Context versus a Context subclass (eg. Activity, Service, Application, etc.) into your application?

Generally, inject Application
-----------------------------

As per [this article](http://android-developers.blogspot.com/2009/01/avoiding-memory-leaks.html) from Romain Guy, you should generally inject the Application context unless you specifically require a different one. This will help avoid memory leaks that are tricky to debug.

After that, inject the thing that you need.
-------------------------------------------

If you're writing code that manipulates views, for example, chances are that your code will only work with Activities. So inject an Activity! There's no sense in injecting a Context if your code will only work with activity contexts.

If you're not sure, you can always inject a Context.
----------------------------------------------------

If your code doesn't need anything specific to Activities, Services, Applications, etc., it's probably appropriate to simply inject a Context.
