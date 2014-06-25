### Your first test case

RoboGuice makes it easier to achieve a testable Android application design. This document details how to write tests and benefit from RoboGuice when testing.

In this document we use Robolectric, but if you use standard Android testing, most of this applies as well.

We use Mockito to create mocks of dependencies, but EasyMock works in the same way.

#### Test a RoboActivity subclass 

Suppose we have an `Activity` using a "service" like : 

```java
public class MyRoboActivity extends RoboActivity {
    @Inject MyService service;

    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        service.compute();
    }
}

public class MyService {
    public void compute() {
        ...
    }
}
```

Then, you can write a simple test checks that your activity invokes its service properly : 

```java
@RunWith(RobolectricTestRunner.class)
public class MyActivityTest {
    private Service serviceMock = mock(Service.class);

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
    public void createTriggersCompute() throws InterruptedException {
    	Robolectric.buildActivity(MyActivity.class).create().start();
    	verify(serviceMock).compute();
    }


    public class MyTestModule extends AbstractModule {
        @Override
        protected void configure() {
            bind(Service.class).toInstance(serviceMock);
        }
    }
}
```