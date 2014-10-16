Below is a list of injections that RoboGuice provides via the RoboModule as of v1.1. See RoboModule for the latest list on the head of the trunk.

* [[Context|RoboGuice-Standard-Injections#context]]
* [[Application|RoboGuice-Standard-Injections#application]]
* [[Activity|RoboGuice-Standard-Injections#activity]]
* [[Shared Preferences|RoboGuice-Standard-Injections#shared-preferences]]
* [[Content Resolver|RoboGuice-Standard-Injections#content-resolver]]
* [[Asset Manager|RoboGuice-Standard-Injections#asset-manager]]
* [[Resources|RoboGuice-Standard-Injections#resources]]
* [[Location Manager|RoboGuice-Standard-Injections#location-manager]]
* [[Window Manager|RoboGuice-Standard-Injections#window-manager]]
* [[Layout Inflater|RoboGuice-Standard-Injections#layout-inflater]]
* [[Activity Manager|RoboGuice-Standard-Injections#activity-manager]]
* [[Power Manager|RoboGuice-Standard-Injections#power-manager]]
* [[Alarm Manager|RoboGuice-Standard-Injections#alarm-manager]]
* [[Notification Manager|RoboGuice-Standard-Injections#notification-manager]]
* [[Keyguard Manager|RoboGuice-Standard-Injections#keyguard-manager]]
* [[Search Manager|RoboGuice-Standard-Injections#search-manager]]
* [[Vibrator Manager|RoboGuice-Standard-Injections#vibrator]]
* [[Connectivity Manager|RoboGuice-Standard-Injections#connectivity-manager]]
* [[Wifi Manager|RoboGuice-Standard-Injections#wifi-manager]]
* [[Input Method Manager|RoboGuice-Standard-Injections#input-method-manager]]
* [[Sensor Manager|RoboGuice-Standard-Injections#sensor-manager]]

In RG 3.0 : 
* [[Download Manager|RoboGuice-Standard-Injections#download-manager]] (for SDK 9+)

### Context
* Class: Context
* Provider: ContextScope
* Scope: @ContextScoped
* Injection Points: Constructors, Fields, Methods
*  Example: 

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
````

* Provider Example:

```java
public class MyComponent {
    Context context;

    @Inject
    MyComponent(Provider<Context> context) {
      this.context = context;
    }
}
```

#### Application
* Class: Application
* Provider: Instance binding
* Scope: Instance
* Injection Points: Constructors, Fields, Methods
* Example

public class MyActivity extends RoboActivity {
  @Inject MyComponent component;

  static class MyComponent {
    Application application;

    @Inject
    MyComponent(Application application) {
      this.application= application;
    }
}

#### Activity
* Class: Activity
* Provider: ActivityProvider
* Scope: @ContextScoped
* Injection Points: Constructors, Fields, Methods
* Example
```java
public static class MyComponent {
  Activity activity;

  @Inject
  MyComponent(Activity activity) {
    this.activity = activity;
  }
```
* Provider Example
```java
public class MyComponent {
    Provider<Activity> activityProvider;

    @Inject
    MyComponent(Provider<Activity> activity) {
      this.activityProvider = activity;
    }
}
```

#### Shared Preferences
* Class: SharedPreferences
* Provider: SharedPreferencesProvider
* Scope: Transient
* Injection Points: Constructors, Fields, Methods
By default roboguice will retrieve an instance of Android SharedPreferences using the filename: "default". This is not the default file name android uses for your shared preferences. If you would like to override the file name then you can set up a binding when RoboGuice is initialized.

Android Default Shared Preferences File Name Binding
```java
  bindConstant()
    .annotatedWith(SharedPreferencesName.class)
    .to("com.mypackage.myapp_preferences"); 
```

* Example
```java
public class MyActivity extends RoboActivity {
  @Inject SharedPreferences sharedPreferences;
}
```

* Provider Example
```java
public class MyActivity extends RoboActivity {
  @Inject Provider<SharedPreferences> sharedPreferencesrProvider;
}
```

#### Content Resolver
* Class: ContentResolver
* Provider: ContentResolverProdivder
* Scope: @ContextScoped
* Injection Points: Constructors, Fields, Methods
* Example
```java
public class MyActivity extends RoboActivity {
  @Inject ContentResolver contentResolver;
}
```
*Provider Example

```
public class MyActivity extends RoboActivity {
  @Inject Provider<ContentResolver> contentResolverProvider;
}
```
#### Asset Manager
* Class: AssetManager
* Provider: AssetManagerProvider
* Scope: @ContextScoped
* Injection Points: Constructors, Fields, Methods
* Example
```
public class MyActivity extends RoboActivity {
  @Inject AssetManager assetManager;
}
```

* Provider Example
```
public class MyActivity extends RoboActivity {
  @Inject Provider<AssetManager> assetManagerProvider;
}
```

#### Resources
* Class: Resources
* Provider: ResourcesProvider
* Scope: @Singleton
* Injection Points: Constructors, Fields, Methods
* Example
```java
public class MyActivity extends RoboActivity {
  @Inject Resources resources;
}
```

* Provider Example
```java
public class MyActivity extends RoboActivity {
  @Inject Provider<Resources> resources;
}
```

#### Location Manager
* Class: LocationManager
* Provider: SystemServiceProvider<LocationManager>
* Scope: @ContextScoped
* Injection Points: Constructors, Fields, Methods
* Example
```java
public class MyActivity extends RoboActivity {
  @Inject LocationManager locationManager;
}
```
* Provider Example
```java
public class MyActivity extends RoboActivity {
  @Inject Provider<LocationManager> locationManagerProvider;
}
```

#### Window Manager
* Class: WindowManager
* Provider: SystemServiceProvider<WindowManager>
* Scope: @ContextScoped
* Injection Points: Constructors, Fields, Methods
* Example
```java
public class MyActivity extends RoboActivity {
  @Inject WindowManager windowManager;
}
```

* Provider Example

```java
public class MyActivity extends RoboActivity {
  @Inject Provider<WindowManager> windowManager;
}
```

#### Layout Inflater
* Class: LayoutInflater
* Provider: SystemServiceProvider<LayoutInflater>
* Scope: @ContextScoped
* Injection Points: Constructors, Fields, Methods
* Example

```java
public class MyActivity extends RoboActivity {
  @Inject LayoutInflater layoutInflater;
}
```

* Provider Example

```java
public class MyActivity extends RoboActivity {
  @Inject Provider<LayoutInflater> layoutInflaterProvider;
}
```

#### Activity Manager
* Class: ActivityManager
* Provider: SystemServiceProvider<ActivityManager>
* Scope: @ContextScoped
* Injection Points: Constructors, Fields, Methods
* Example
```java
public class MyActivity extends RoboActivity {
  @Inject ActivityManager activityManager;
}
```

* Provider Example

```java
public class MyActivity extends RoboActivity {
  @Inject Provider<ActivityManager> activityManager;
}
```

#### Power Manager
* Class: PowerManager
* Provider: SystemServiceProvider<PowerManager>
* Scope: @ContextScoped
* Injection Points: Constructors, Fields, Methods
* Example
```java
public class MyActivity extends RoboActivity {
  @Inject PowerManager powerManager;
}
```

* Provider Example
```java
public class MyActivity extends RoboActivity {
  @Inject Provider<PowerManager> powerManagerProvider;
}
```

#### Alarm Manager
* Class: AlarmManager
* Provider: SystemServiceProvider<AlarmManager>
* Scope: @ContextScoped
* Injection Points: Constructors, Fields, Methods
* Example

```java
public class MyActivity extends RoboActivity {
  @Inject AlarmManager alarmManager;
}
```

* Provider Example

```java
public class MyActivity extends RoboActivity {
  @Inject Provider<AlarmManager> alarmManagerProvider;
}
```

#### Notification Manager
* Class: NotificationManager
* Provider: SystemServiceProvider<NotificationManager>
* Scope: @ContextScoped
* Injection Points: Constructors, Fields, Methods
* Example

```java
public class MyActivity extends RoboActivity {
  @Inject NotificationManager notificationManager;
}
```

* Provider Example

```java
public class MyActivity extends RoboActivity {
  @Inject Provider<NotificationManager> notificationManagerProvider;
}
```
#### Keyguard Manager
* Class: KeyguardManager
* Provider: SystemServiceProvider<KeyguardManager>
* Scope: @ContextScoped
* Injection Points: Constructors, Fields, Methods
* Example
```java
public class MyActivity extends RoboActivity {
  @Inject KeyguardManager keyguardManager;
}
```
* Provider Example

```java
public class MyActivity extends RoboActivity {
  @Inject Provider<KeyguardManager> keyguardManagerProvider;
}
```

#### Search Manager
* Class: SearchManager
* Provider: SystemServiceProvider<SearchManager>
* Scope: @ContextScoped
* Injection Points: Constructors, Fields, Methods
* Example

```java
public class MyActivity extends RoboActivity {
  @Inject SearchManager searchManager;
}
```

* Provider Example

```
public class MyActivity extends RoboActivity {
  @Inject Provider<SearchManager> searchManagerProvider;
}
```

#### Vibrator
* Class: Vibrator
* Provider: SystemServiceProvider<Vibrator>
* Scope: @ContextScoped
* Injection Points: Constructors, Fields, Methods
* Example

```
public class MyActivity extends RoboActivity {
  @Inject Vibrator vibrator;
}
```

* Provider Example

```
public class MyActivity extends RoboActivity {
  @Inject Provider<Vibrator> vibrator;
}
```

#### Connectivity Manager
* Class: ConnectivityManager
* Provider: SystemServiceProvider<ConnectivityManager>
* Scope: @ContextScoped
* Injection Points: Constructors, Fields, Methods
* Example

```java
public class MyActivity extends RoboActivity {
  @Inject ConnectivityManager connectivityManager;
}
```

* Provider Example

```
public class MyActivity extends RoboActivity {
  @Inject Provider<ConnectivityManager> connectivityManagerProvider;
}
```

#### Wifi Manager
* Class: WifiManager
* Provider: SystemServiceProvider<WifiManager>
* Scope: @ContextScoped
* Injection Points: Constructors, Fields, Methods
* Example
```java
public class MyActivity extends RoboActivity {
  @Inject WifiManager wifiManager;
}
```

* Provider Example

```java
public class MyActivity extends RoboActivity {
  @Inject Provider<WifiManager> wifiManagerProvider;
}
```
###Input Method Manager
* Class: InputMethodManager
* Provider: SystemServiceProvider<InputMethodManager>
* Scope: @ContextScoped
* Injection Points: Constructors, Fields, Methods
* Example
```
public class MyActivity extends RoboActivity {
  @Inject InputMethodManager inputMethodManager;
}
```

* Provider Example

```java
public class MyActivity extends RoboActivity {
  @Inject Provider<InputMethodManager> inputMethodManagerProvider;
}
```

#### Sensor Manager
* Class: SensorManager
* Provider: SystemServiceProvider<SensorManager>
* Scope: @ContextScoped
* Injection Points: Constructors, Fields, Methods
* Example

```
public class MyActivity extends RoboActivity {
  @Inject SensorManager sensorManager;
}
```
* Provider Example

```java
public class MyActivity extends RoboActivity {
  @Inject Provider<SensorManager> sensorManagerProvider;
}
```

#### Download Manager
* Class: DownloadManager
* Provider: SystemServiceProvider<DownloadManager>
* Scope: @ContextScoped
* Injection Points: Constructors, Fields, Methods
* Availability : Android SDK 9+
* Example

```
public class MyActivity extends RoboActivity {
  @Inject DownloadManager downloadManager;
}
```
* Provider Example

```java
public class MyActivity extends RoboActivity {
  @Inject Provider<DownloadManager> downloadManagerProvider;
}
```