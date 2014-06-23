### Your First Injected ContentProvider

In the same way as `Robo*Activities`, `RoboContentProviders` will receive injections automatically from RoboGuice. 

Here is an example of an [Android `ContentProvider`](http://developer.android.com/reference/android/content/ContentProvider.html) using RoboGuice injections : 

```java
public class MyContentPRovider extends RoboContentProvider {

   @Inject ComputeFooModule computeFooModule;

   public void onCreate() {
        super.onCreate();
        //All injections are available from here :
        computeFooModule.setUp();
   }
}
```
