### Your First Injected Service

In the same way as `Robo*Activities`, `RoboServices` and `RoboIntentServices` will receive injections automatically from RoboGuice. 

Here is an example of an [Android `Service`](http://developer.android.com/reference/android/app/Service.html) using RoboGuice injections : 

```java
public class MyService extends RoboService {

   @Inject ComputeFooModule computeFooModule;

   public void onCreate() {
        super.onCreate();
        //All injections are available from here :
        computeFooModule.setUp();
   }

   public int onStartCommand(Intent intent, int flags, int startId) {
        computeFooModule.computeFoo();
        return super.onStartCommand();
   }

}
```

#### IntentServices
RoboGuice also provides a base class for [`IntentServices`](http://developer.android.com/reference/android/app/IntentService.html) : `RoboIntentService`.

### Your First Injected BroadcastReceiver

Android BroacastReceiver can also benefit from dependency injections in RoboGuice.

 ```java
public class MyBroadcastReceiver extends BroadcastReceiver {

   @Inject ComputeFooModule computeFooModule;

    protected void handleReceive(Context context, Intent intent) {
        //All injections are available from here :
        computeFooModule.setUp().computeFoo();
        ...
   }

}
```

### ⚠ Warning ⚠

All `RoboBroadcastReceiver` will receive injections inside the application scope in RoboGuice. This means that even a `ContextSingleton` would be turned, here, into a `Singleton`.

