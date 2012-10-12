#### List of Injections RoboGuice provides

RoboGuice Standard Injections
=============================

Below is a list of injections that RoboGuice provides via the RoboModule as of v1.1. See [RoboModule](http://code.google.com/p/roboguice/source/browse/roboguice/src/main/java/roboguice/config/RoboModule.java) for the latest list on the head of the trunk.

Context
-------

-   [Context](ProvidedInjections#Context)
-   [Application](ProvidedInjections#Application)
-   [Activity](ProvidedInjections#Activity)

Android Services
----------------

-   [Shared Preferences](ProvidedInjections#Shared_Preferences)
-   [Content Resolver](ProvidedInjections#Content_Resolver)
-   [Asset Manager](ProvidedInjections#Asset_Manager)
-   [Resources](ProvidedInjections#Resources)
-   [Location Manager](ProvidedInjections#Location_Manager)
-   [Window Manager](ProvidedInjections#Window_Manager)
-   [Layout Inflater](ProvidedInjections#Layout_Inflater)
-   [Activity Manager](ProvidedInjections#Activity_Manager)
-   [Power Manager](ProvidedInjections#Power_Manager)
-   [Alarm Manager](ProvidedInjections#Alarm_Manager)
-   [Notification Manager](ProvidedInjections#Notification_Manager)
-   [Keyguard Manager](ProvidedInjections#KeyguardManager_Manager)
-   [Search Manager](ProvidedInjections#SearchManager_Manager)
-   [Vibrator Manager](ProvidedInjections#Vibrator)
-   [Connectivity Manager](ProvidedInjections#Connectivity_Manager)
-   [Wifi Manager](ProvidedInjections#Wifi_Manager)
-   [Input Method Manager](ProvidedInjections#Input_Method_Manager)
-   [Sensor Manager](ProvidedInjections#Sensor_Manager)

### Context

-   **Class:** `Context`
-   **Provider:** `ContextScope`
-   **Scope:** `@ContextScoped`
-   **Injection Points:** Constructors, Fields, Methods

Example

```java
  public class MyActivity extends RoboActivity {
    @Inject MyComponent component;

    static class MyComponent {
      Context context;

      @Inject
      MyComponent(Context context) {
        this.context = context;
      }
  }
```

Provider Example

```java
    public class MyComponent {
        Context context;

        @Inject
        MyComponent(Provider<Context> context) {
          this.context = context;
        }
    }
```

### Application

-   **Class:** `Application`, `RoboApplication`, *`MyRoboApplication`*
-   **Provider:** Instance binding
-   **Scope:** Instance
-   **Injection Points:** Constructors, Fields, Methods

Strongly Typed Application Example

```java
    public class MyRoboApplication extends RoboApplication {
    }

    public class MyActivity extends RoboActivity {
      @Inject MyComponent component;

      static class MyComponent {
        MyRoboApplication application;

        @Inject
        MyComponent(MyRoboApplication application) {
          this.application= application;
        }
    }
```

Strongly Typed Provider Example

```java
    public class MyRoboApplication extends RoboApplication {
    }

    public class MyComponent {
        MyRoboApplication application;

        @Inject
        MyComponent(Provider<MyRoboApplication> applicationProvider) {
          this.application= applicationProvider.get();
        }
    }
```

*Note: The guice bindings are created in such a way that you can inject any type of application class in the full application hierarchy. So any where that `MyRoboApplication` is being injected you can also inject `RoboApplication`, or just the Android `Application` as well.*

### Activity

-   **Class:** `Activity`
-   **Provider:** `ActivityProvider`
-   **Scope:** `@ContextScoped`
-   **Injection Points:** Constructors, Fields, Methods

Example

```java
    public static class MyComponent {
      Activity activity;

      @Inject
      MyComponent(Activity activity) {
        this.activity = activity;
      }
    }
```

Provider Example

```java
    public class MyComponent {
        Provider<Activity> activityProvider;

        @Inject
        MyComponent(Provider<Activity> activity) {
          this.activityProvider = activity;
        }
    }
```

Note: Currently RoboGuice cannot bind an applications individual activities. There is no way to inject `MyActivity` out of the box like RoboGuice can do with applications.

In order to inject strongly typed activities you need to create your own binding in a custom application module and provide that module to guice when the application is configured.

```java
    public class MyModule extends AbstractAndroidModule {
      @Override @SuppressWarnings("unchecked")
      protected void configure() {
        bind((Class)MyActivity.class)
          .to(ActivityProvider.class)
          .in(ContextScoped.class);
      }
    }
```


### Shared Preferences

-   **Class:** `SharedPreferences`
-   **Provider:** `SharedPreferencesProvider`
-   **Scope:** Transient
-   **Injection Points:** Constructors, Fields, Methods

By default roboguice will retrieve an instance of Android SharedPreferences using the filename: "default". This is not the default file name android uses for your shared preferences. If you would like to override the file name then you can set up a binding when RoboGuice is initialized.

Android Default Shared Preferences File Name Binding

```java
    bindConstant()
        .annotatedWith(SharedPreferencesName.class)
        .to("com.mypackage.myapp_preferences"); 
```

Example

```java
    public class MyActivity extends RoboActivity {
      @Inject SharedPreferences sharedPreferences;
    }
```

Provider Example

```java
    public class MyActivity extends RoboActivity {
      @Inject Provider<SharedPreferences> sharedPreferencesrProvider;
    }
```


### Content Resolver

-   **Class:** `ContentResolver`
-   **Provider:** `ContentResolverProdivder`
-   **Scope:** `@ContextScoped`
-   **Injection Points:** Constructors, Fields, Methods

Example

```java
    public class MyActivity extends RoboActivity {
      @Inject ContentResolver contentResolver;
    }
```


Provider Example

```java
    public class MyActivity extends RoboActivity {
      @Inject Provider<ContentResolver> contentResolverProvider;
    }
```

### Asset Manager

-   **Class:** `AssetManager`
-   **Provider:** `AssetManagerProvider`
-   **Scope:** `@ContextScoped`
-   **Injection Points:** Constructors, Fields, Methods

Example

```java
    public class MyActivity extends RoboActivity {
      @Inject AssetManager assetManager;
    }
```


Provider Example

```java
    public class MyActivity extends RoboActivity {
      @Inject Provider<AssetManager> assetManagerProvider;
    }
```


### Resources

-   **Class:** `Resources`
-   **Provider:** `ResourcesProvider`
-   **Scope:** `@Singleton`
-   **Injection Points:** Constructors, Fields, Methods

Example

```java
    public class MyActivity extends RoboActivity {
      @Inject Resources resources;
    }
```

Provider Example

```java
    public class MyActivity extends RoboActivity {
      @Inject Provider<Resources> resources;
    }
```


### Location Manager

-   **Class:** `LocationManager`
-   **Provider:** `SystemServiceProvider<LocationManager>`
-   **Scope:** `@ContextScoped`
-   **Injection Points:** Constructors, Fields, Methods

Example

```java
    public class MyActivity extends RoboActivity {
      @Inject LocationManager locationManager;
    }
```

Provider Example

```java
    public class MyActivity extends RoboActivity {
      @Inject Provider<LocationManager> locationManagerProvider;
    }   
```

### Window Manager

-   **Class:** `WindowManager`
-   **Provider:** `SystemServiceProvider<WindowManager>`
-   **Scope:** `@ContextScoped`
-   **Injection Points:** Constructors, Fields, Methods

Example

```java
    public class MyActivity extends RoboActivity {
      @Inject WindowManager windowManager;
    }
```


Provider Example

```java
    public class MyActivity extends RoboActivity {
      @Inject Provider<WindowManager> windowManager;
    }
```


### Layout Inflater

-   **Class:** `LayoutInflater`
-   **Provider:** `SystemServiceProvider<LayoutInflater>`
-   **Scope:** `@ContextScoped`
-   **Injection Points:** Constructors, Fields, Methods

Example

```java
    public class MyActivity extends RoboActivity {
      @Inject LayoutInflater layoutInflater;
    }
```

Provider Example

```java
    public class MyActivity extends RoboActivity {
      @Inject Provider<LayoutInflater> layoutInflaterProvider;
    }
```

### Activity Manager

-   **Class:** `ActivityManager`
-   **Provider:** `SystemServiceProvider<ActivityManager>`
-   **Scope:** `@ContextScoped`
-   **Injection Points:** Constructors, Fields, Methods

Example

```java
    public class MyActivity extends RoboActivity {
      @Inject ActivityManager activityManager;
    }
```

Provider Example

```java
    public class MyActivity extends RoboActivity {
      @Inject Provider<ActivityManager> activityManager;
    }
```

### Power Manager

-   **Class:** `PowerManager`
-   **Provider:** `SystemServiceProvider<PowerManager>`
-   **Scope:** `@ContextScoped`
-   **Injection Points:** Constructors, Fields, Methods

Example

```java
    public class MyActivity extends RoboActivity {
      @Inject PowerManager powerManager;
    }
```

Provider Example

```java
    public class MyActivity extends RoboActivity {
      @Inject Provider<PowerManager> powerManagerProvider;
    }
```

### Alarm Manager

-   **Class:** `AlarmManager`
-   **Provider:** `SystemServiceProvider<AlarmManager>`
-   **Scope:** `@ContextScoped`
-   **Injection Points:** Constructors, Fields, Methods

Example

```java
    public class MyActivity extends RoboActivity {
      @Inject AlarmManager alarmManager;
    }
```

Provider Example

```java
    public class MyActivity extends RoboActivity {
      @Inject Provider<AlarmManager> alarmManagerProvider;
    }
```

### Notification Manager

-   **Class:** `NotificationManager`
-   **Provider:** `SystemServiceProvider<NotificationManager>`
-   **Scope:** `@ContextScoped`
-   **Injection Points:** Constructors, Fields, Methods

Example

```java
    public class MyActivity extends RoboActivity {
      @Inject NotificationManager notificationManager;
    }
```

Provider Example

```java
    public class MyActivity extends RoboActivity {
      @Inject Provider<NotificationManager> notificationManagerProvider;
    }
```

### Keyguard Manager

-   **Class:** `KeyguardManager`
-   **Provider:** `SystemServiceProvider<KeyguardManager>`
-   **Scope:** `@ContextScoped`
-   **Injection Points:** Constructors, Fields, Methods

Example

```java
    public class MyActivity extends RoboActivity {
      @Inject KeyguardManager keyguardManager;
    }
```

Provider Example

```java
    public class MyActivity extends RoboActivity {
      @Inject Provider<KeyguardManager> keyguardManagerProvider;
    }
```

### Search Manager

-   **Class:** `SearchManager`
-   **Provider:** `SystemServiceProvider<SearchManager>`
-   **Scope:** `@ContextScoped`
-   **Injection Points:** Constructors, Fields, Methods

Example

```java
    public class MyActivity extends RoboActivity {
      @Inject SearchManager searchManager;
    }
```

Provider Example

```java
    public class MyActivity extends RoboActivity {
      @Inject Provider<SearchManager> searchManagerProvider;
    }
```

### Vibrator

-   **Class:** `Vibrator`
-   **Provider:** `SystemServiceProvider<Vibrator>`
-   **Scope:** `@ContextScoped`
-   **Injection Points:** Constructors, Fields, Methods

Example

```java
    public class MyActivity extends RoboActivity {
      @Inject Vibrator vibrator;
    }
```

Provider Example

```java
    public class MyActivity extends RoboActivity {
      @Inject Provider<Vibrator> vibrator;
    }
```

### Connectivity Manager

-   **Class:** `ConnectivityManager`
-   **Provider:** `SystemServiceProvider<ConnectivityManager>`
-   **Scope:** `@ContextScoped`
-   **Injection Points:** Constructors, Fields, Methods

Example

```java
    public class MyActivity extends RoboActivity {
      @Inject ConnectivityManager connectivityManager;
    }
```

Provider Example

```java
    public class MyActivity extends RoboActivity {
      @Inject Provider<ConnectivityManager> connectivityManagerProvider;
    }
```

### Wifi Manager

-   **Class:** `WifiManager`
-   **Provider:** `SystemServiceProvider<WifiManager>`
-   **Scope:** `@ContextScoped`
-   **Injection Points:** Constructors, Fields, Methods

Example

```java
    public class MyActivity extends RoboActivity {
      @Inject WifiManager wifiManager;
    }
```

Provider Example

```java
    public class MyActivity extends RoboActivity {
      @Inject Provider<WifiManager> wifiManagerProvider;
    }
```

### Input Method Manager

-   **Class:** `InputMethodManager`
-   **Provider:** `SystemServiceProvider<InputMethodManager>`
-   **Scope:** `@ContextScoped`
-   **Injection Points:** Constructors, Fields, Methods

Example

```java
    public class MyActivity extends RoboActivity {
      @Inject InputMethodManager inputMethodManager;
    }
```

Provider Example

```java
    public class MyActivity extends RoboActivity {
      @Inject Provider<InputMethodManager> inputMethodManagerProvider;
    }
```

### Sensor Manager

-   **Class:** `SensorManager`
-   **Provider:** `SystemServiceProvider<SensorManager>`
-   **Scope:** `@ContextScoped`
-   **Injection Points:** Constructors, Fields, Methods

Example

```java
    public class MyActivity extends RoboActivity {
      @Inject SensorManager sensorManager;
    }
```

Provider Example

```java
    public class MyActivity extends RoboActivity {
      @Inject Provider<SensorManager> sensorManagerProvider;
    }
```