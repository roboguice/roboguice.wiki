This wiki page details the most important changes / enhancements that you should be aware of when updating your applications / libs from RG 2 to RG 3.

## RoboBlender

RoboBlender is an annotation processor designed to boost (Robo)Guice performances. RoboBlender is super easy to setup in most cases. For most apps, just add the following to your `build.gradle`:

```groovy
    project.dependencies {
        provided 'org.roboguice:roboblender:3.+'
    }
```
Your app will work without RoboBlender, but it will not benefit from RoboBlender's increased performance. For more detailed information, please browse [RoboBlender wiki](https://github.com/roboguice/roboguice/wiki/RoboBlender-wiki).

## Changes in module definition

### Module constructor change

RG Modules used to have a `Context` as a parameter. You should now use a constructor with an `Application` parameter.

```java
public class TestModule extends AbstractModule {
  public TestModule(Application application) {
  }
	
  @Override
  protected void configure() {
    ...
  }
}
```

### Module setup

RG 2 used a separate XML file in order to define RG modules's location.

RG 3 now uses a better mechanism based on Android's metadata. To define a module for your application, add the following to your `AndroidManifest.xml` file : 

```xml
   <application ...>
        <meta-data android:name="roboguice.modules" android:value="<FQN of your module>"/>
    </application>
```
FQN means [Fully Qualified Name](http://docs.oracle.com/javase/tutorial/java/package/namingpkgs.html), a common java term that means a class + its package (i.e. `java.util.List` not `List`).

In case you use multiple modules, list them comma separated.

## Easy test modules

We have added an helper to make it easier to override RG bindings from tests. Here is an example using Mockito to inject a mock vibrator via RoboGuice : 

```java
@RunWith(RobolectricTestRunner.class)
public class AstroboyMasterConsoleTest {
    protected Vibrator vibratorMock = mock(Vibrator.class);
    private AstroboyRemoteControl astroboyRemoteControlMock = mock(AstroboyRemoteControl.class, RETURNS_DEEP_STUBS);

    @Before
    public void setup() {
        // Override the default RoboGuice module
        RoboGuice.overrideApplicationInjector(Robolectric.application, new MyTestModule());
    }

    @After
    public void teardown() {
        // Don't forget to tear down our custom injector to avoid polluting other test classes
        RoboGuice.Util.reset();
    }

    @Test
    public void test() {
        ... // add test code here using the mock
        verify(vibratorMock).vibrate(...);
    }


    public class MyTestModule extends AbstractModule {
        @Override
        protected void configure() {
            bind(Vibrator.class).toInstance(vibratorMock);
        }
    }
}
```

## size of RG 3's jar

The size of RG 2's jar was around 650 Kb. RG 3's jar is 1.6 Mb. The main cause of this size inflation is that Guice 4 is now based on Guava. We did our best to reduce the RG jar size, but 1.6 was our limit (we don't want to obfuscate RG so that devs can read stack traces in a friendly way).

*Nevertheless*, the good news is that if you follow the [Proguard instruction page for RG](https://github.com/roboguice/roboguice/wiki/ProGuard), you will almost not notice any size difference in the final apk size. Our own experience in this matter is that the size of the app grows by around 130 kb when using RG 3 instead of RG 2.

## Future plans

We are actively working on making Guice and RG faster and hope to get a bunch of new improvements in an upcoming RG 4. Stay tuned, or better, contribute to it !