When you use injections, by default, guice expects the resulting injection to be non null : 

```java
@ContentView(R.id.mylayout)
public class MyActivity extends RoboActivity {

    @InjectView(R.id.myview)
    private TextView myView;

   public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        //injections are supposed to be non null
        myView.setText(...);
   }
}
```

### Optional = may not be found

However, on Android, it can happen that an inflated layout differs from one configuration to another. A view can be present in one configuration (portrait for instance) and absent in an another one (landscape for instance). In that case, you want to tell RoboGuice/Guice that the injection is optional and may not be found : 

```java
@ContentView(R.id.mylayout)
public class MyActivity extends RoboActivity {

    @InjectView(R.id.myview, optional=true)
    private TextView myView;

   public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        //injections may or may not be found
        if(myView != null)
            myView.setText(...);
   }
}
```

### Nullable = must be found but may be null

With RoboGuice, you can use any annotation whose name is "Nullable", thus you can use any @Nullable annotation from any package (findbugs, android support annotations, etc.).

A Nullable field means that, once it is injected, the resulting injection may be null, but it has to be found (as opposed to using `optional = true`).

```java
@ContentView(R.id.mylayout)
public class MyActivity extends RoboActivity {

    
    @InjectView(R.id.myview)
    private TextView myView;

    @Nullable
    @InjectExtra("BUNDLE_KEY")
    private String param;

   public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        //injection must be found, but the result may be null
        if(param != null)
            myView.setText(param);
   }
}
```

In this case, the bundle passed via the Activity's Intent's extras must contain an entry for the key `"BUNDLE_KEY"` but this entry may be null.

If we had used : 

```java
@ContentView(R.id.mylayout)
public class MyActivity extends RoboActivity {

    
    @InjectView(R.id.myview)
    private TextView myView;

    @InjectExtra("BUNDLE_KEY", optional = true)
    private String param;

   public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        //injection must be found, but the result may be null
        if(param != null)
            myView.setText(param);
   }
}
```

In this case, it means that the bundle passed via the Activity's Intent's extras may or may not contain an entry for the key `"BUNDLE_KEY"`. But if it had one, it must be non-null.

### Pitfall 

You should not combine @Nullable and optional as you cannot distinguish if an injection is present and null or simply absent. 


 