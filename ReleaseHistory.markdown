A list of the major changes in each release

Below, find a list of the major changes in each release. For a more complete list, see the [Issues](http://code.google.com/p/roboguice/issues/list) page or browse the source.

*Items in **bold** are not backward compatible.*

Release 1.1.3
-------------

-   Fix intermittent ConcurrentModificationException in ContextScope

Release 1.1.2
-------------

-   Fix memory leak in ViewListener and PreferenceListener
-   Other minor fixes

Release 1.1.1
-------------

-   Fix for preference injection in RoboPreferenceActivity
-   Event handlers can now be callback listeners in addition to method handles
-   Various maven fixes
-   Remove junit compile-time dependency
-   Fixes for events being sent out on the wrong context in some situations (such as !onDestroy)
-   OnNewConfigurationEvent now includes the old configuration for comparison purposes
-   **SafeAsyncTask.onInterrupted now called for InterruptedIOException**

Release 1.1
-----------

-   **Standardize naming convention on "Robo" instead of "Guice" or "Android"**
-   [Events](Events)
-   Improvements to Android's built in [logger](Logging)
-   Maven support
-   Improved performance
-   [Testing](Testing) support
-   **Improvements to SafeAsyncTasks (canceling, overriding, improved stack traces, expose future, etc)**
-   IterableAdapter
-   Various RoboServicees and RoboActivities, RoboBroadcastReceivers, etc
-   Animation resource injection

Release 1.0
-----------

-   First production-worthy release.

Release 0.5
-----------

-   **Introduced `@InjectView`, which should now be used to inject views instead of `@InjectResource`.**
-   Injection now happens in two stages -- most injections happen during onCreate, but anything marked as `@InjectView` will happen during `setContentView()`.
-   Added a new splash page that can be used to load the injector in a background thread.
-   **Removed `ViewResourceProvider` and `StringResourceProvider`.**
-   Users are no longer required to add their own binding for their `GuiceApplication` subclass.

Release 0.4
-----------

-   Introduced a pluggable convert mechanism to automatically convert Extras to arbitrary types. See `personFromConvertedExtra` in [DoctorTenma.java](http://code.google.com/p/roboguice/source/browse/samples/src/roboguice/astroboy/activity/DoctorTenma.java) for an example.
-   Significant documentation and example improvements
-   Started using maven to deploy release binaries to java.net
-   **Introduce a more flexible way for users to specify their own modules**

