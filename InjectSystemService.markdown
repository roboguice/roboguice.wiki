# Your First System Service Injection

## Overview

To inject a system service you will need to:

1. Inherit from RoboActivity
2. Annotate your System service with `@Inject`

## Your First System Service Injection

Like the previous examples injecting a system service is very easy. You make sure your activity extends from
`RoboActivity` and annotate your System service member with `@Inject`. Roboguice will do the rest.

```java
class MyActivity extends RoboActivity {
    @Inject Vibrator vibrator;
    @Inject NotificationManager notificationManager;
    
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        
        // we can use the instances directly!
        vibrator.vibrate(1000L); // RoboGuice took care of the getSystemService(VIBRATOR_SERVICE)
        notificationManager.cancelAll();
        
        // rest of your code
```

As you can see Roboguice knows how to get a reference to the System Service you what. It looks at the classname you want to Inject and detects that it is a system service. If you want to know more about how it works you can read about bindings in Roboguice on this wiki or take a peek into the [DefaultRoboModule.java](https://github.com/roboguice/roboguice/blob/master/roboguice/src/main/java/roboguice/config/DefaultRoboModule.java) file.