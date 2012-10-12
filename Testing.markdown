How to test your RoboGuice application

Before You Get Started
----------------------

A complete description of how to do unit testing is beyond the scope of this documentation, but it's worth going through a brief walkthrough to help you avoid the more common mistakes.

First, create a new Project (eclipse) or Module (intellij) to house your tests. This project should have an explicit dependency on your main application project. It should **NOT** have a dependency on roboguice or guice.

Next, modify your main application project to export any libraries it uses. In particular, make sure it exports the roboguice and guice libraries!

Finally, make sure you have the following `<instrumentation>` and `<uses-library>` snippets in your **Test project's** `AndroidManifest.xml`:

```xml
    <manifest xmlns:android="http://schemas.android.com/apk/res/android"
              package="com.mydomain.test">
        <application android:label="MyAppTests">        
            <uses-library android:name="android.test.runner" />
        </application>

        <instrumentation
            android:name="android.test.InstrumentationTestRunner"
            android:targetPackage="com.mydomain.test"
            android:label="MyApp Tests" />

    </manifest>
```

Unit Testing with RoboUnitTestCase
----------------------------------

Unit testing is the most straight-forward type of testing, and you use [RoboUnitTestCase](http://code.google.com/p/roboguice/source/browse/roboguice/src/main/java/roboguice/test/RoboUnitTestCase.java) to handle the simplest sorts of unit tests -- those that do not have a dependency on Resources, Activity, ContentProvider, Service, or Application.

RoboUnitTestCase is great for testing random bits of code, utility classes, domain models, etc. Here's an example:

```java
    public class MyTest extends RoboUnitTestCase<MyApplication> {

        // Make sure you use one of the @*Test annotations AND begin
        // your testcase's name with "test"
        @MediumTest
        public void test01() {
            // Make sure you're using com.mydomain.R, not com.mydomain.test.R
            assertEquals("Hello World, Lop!", getContext().getString(com.mydomain.R.string.hello));
        }

    }
```

If you're familiar with [InstrumentationTestCase](http://developer.android.com/intl/fr/reference/android/test/InstrumentationTestCase.html), RoboUnitTestCase just adds Guice injection based on the configuration specified in your Application.

Note that for the above testcase to work, you'll need to add a constructor like the following to your Application class:

```java
    public MyApplication( Instrumentation instrumentation ) {
        super();
        attachBaseContext(instrumentation.getTargetContext());
    }
```

Unit Testing with RoboActivityUnitTestCase
------------------------------------------

Unit testing with RoboUnitTestCase is simple, but you'll probably find yourself unit testing your Activities more often than your utility classes. Unit testing of activities in Android is generally accomplished using RoboActivityUnitTestCase.

A new instance of your activity is constructed for each test method in your `RoboActivityUnitTestCase`, so this is a great way to run many tests on an Activity in isolation. Note, however, that Activities instantiated by `RoboActivityUnitTestCase` won't be running in a "normal" system, it may not be appropriate for every kind of test case. See the [ActivityUnitTestCase](http://developer.android.com/reference/android/test/ActivityUnitTestCase.html) docs for specifics.

Here's an example to get you started.

```java
    public class MyActivityUnitTest extends RoboActivityUnitTestCase<MyActivity> {

        protected Intent intent = new Intent(Intent.ACTION_MAIN);

        public MyActivityTest() {
            super(MyActivity.class);
        }

        // Make sure you use one of the @*Test annotations AND begin
        // your testcase's name with "test"
        @MediumTest
        public void test01() {
            setApplication( new MyApplication( getInstrumentation().getTargetContext() ) );
            final Activity activity = startActivity(intent, null, null);

            // Test some things
            assertNotNull(activity);
            assertEquals( ((TextView)activity.findViewById(R.id.hello)).getText(), "Hello World, Lop!");
        }
    }
```

Note that, as for RoboUnitTestCase, you'll need to add a constructor like the following to your Application class:

```java
    public MyApplication( Context context ) {
        super();
        attachBaseContext(context);
    }
```


Functional Testing with ActivityInstrumentationTestCase2
--------------------------------------------------------

ActivityUnitTestCase2 should be used when you want to perform a full end-to-end test of your application. The test will do a full launch of the application and the runtime environment, there are no test boundaries. In that regard, it is very much like a Selenium test: you can implement user stories as tests, and you can actually follow the execution on screen. That does NOT work with ActivityUnitTestCase, where Activities are not being rendered to the screen, and some "outbound" actions such as context switches to other activities are prohibited.

Long story short:

-   ActivityUnitTestCase for isolated unit testing of Activities (fast but limited)
-   ActivityInstrTestCase2 for full end-2-end/story tests (slow but no restrictions)

*Thanks to Matthias Käppler for this explanation.*

```java
    public class MyActivityFunctionalTest extends ActivityInstrumentationTestCase2<MyActivity> {

        public MyActivityFunctionalTest() {
            super("com.mydomain",MyActivity.class);
        }

        // Make sure you use one of the @*Test annotations AND begin
        // your testcase's name with "test"
        @MediumTest
        public void test01() {
            final Activity activity = getActivity();

            // Test some things
            assertNotNull(activity);
            assertEquals( ((TextView)activity.findViewById(R.id.hello)).getText(), "Hello World, Lop!");
        }
    }
```

Common Pitfalls
---------------

### How to test background tasks

If you're using background threads, chances are that you'll at some point need to have the main UI thread do an update after your background task is done. Examples of this pattern are classes that use [AsyncTask](http://developer.android.com/reference/android/os/AsyncTask.html), [UserTask](http://code.google.com/p/apps-for-android/source/browse/trunk/Photostream/src/com/google/android/photostream/UserTask.java), or [Handler](http://developer.android.com/reference/android/os/Handler.html).

Normally you'd create a testcase that spawns the background task, then have your main thread wait to check the results once the background task finishes. However, this won't work for these sorts of situations.

The problem is that AsyncTask and its cousins do things in the background, then post actions to the main UI thread when they're done (to update views, for example). In this particular case, the main UI thread is actually the blocking test thread, which means that AsyncTask will wait forever to execute its `onPostExecute()` method.

You can get around this by introducing a new thread, and making that thread your fake UI thread by calling `Looper.prepare()` and `Looper.loop()`. [RoboLooperThread](http://code.google.com/p/roboguice/source/browse/roboguice/src/main/java/roboguice/util/RoboLooperThread.java) will take care of this for you. Use a Latch to wait for your test to finish:

```java
    public class MyBackgroundTaskTest extends RoboUnitTestCase<MyApplication> {

        @MediumTest
        public void test01() throws InterruptedException {
            // java requires that result be final
            final String[] result = {null};
            final CountDownLatch latch = new CountDownLatch(1);

            // This thread is the "fake" UI thread
            new RoboLooperThread() {            
                public void run() {

                    new MyBackgroundTask<String>() {

                        @Override
                        protected void onPostExecute(String s) {
                            result[0] = s;
                        }

                        @Override
                        protected void onFinally() {
                            latch.countDown();
                        }

                    }.execute();

                }
            }.start();

            latch.await();
            assertTrue(result[0], result[0].contains("Search"));
        }
    }
```

Testing background tasks without the background thread
------------------------------------------------------

Alternately, if you're using AsyncTask, you can skip the background task entirely by running the operation entirely on the foreground thread, eg.

```java
    public class MyBackgroundTaskTest extends RoboUnitTestCase<MyApplication> {

        @MediumTest
        public void test01() throws InterruptedException {
            final String result = new MyAsyncTask<X,Y,Z>().get();
            assertTrue(result.contains("Search"));
        }
    }
```


**Be Aware** that if your AsyncTask contains code you need to execute in `onPostExecute`, it may not always get executed properly, so this technique is only good for testing the result of `doInBackground`.

Unfortunately there isn't an easy equivalent for SafeAsyncTask yet. That's [an oversight](http://code.google.com/p/roboguice/issues/detail?id=82) that we hope to correct shortly.

### My AndroidUnitTestCase won't work

We don't recommend using AndroidUnitTestCase because it doesn't allow access to the Context or resources of the application being tested. This is okay for some tests, but can cause difficulty and confusion for others. Since there isn't much advantage to using AndroidUnitTestCase, we suggest just using RoboUnitTestCase instead (which is based on InstrumentationTestCase instead).