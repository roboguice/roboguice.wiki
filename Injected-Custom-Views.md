# Your First Injection into a custom view

You should be familiar with injection of Pojos before reading this, see [Your First Pojo Injection](https://github.com/roboguice/roboguice/wiki/InjectPojo) and 

In RoboGuice 3, you can use this example as a template to create custom views :

```java
class MyView extends View {
    @Inject Foo foo; 
    @InjectView(R.id.my_view) TextView myView;

    public MyView(Context context) {
        inflate(context,R.layout.my_layout, this);
        RoboGuice.getInjector(getContext()).injectMembers(this);
    }

    public MyView(Context context, AttributeSet attrs, int defStyle) {
        super(context, attrs, defStyle);
        inflate(context,R.layout.my_layout, this);
        RoboGuice.getInjector(getContext()).injectMembers(this);
    }

    public MyView(Context context, AttributeSet attrs) {
	super(context, attrs);
        inflate(context,R.layout.my_layout, this);
        RoboGuice.getInjector(getContext()).injectMembers(this);
    }

    @Override
    public void onFinishInflate() {
        super.onFinishInflate();
        //All injections are available from here
        //in both cases of XML and programmatic creations (see below)
        myView.setText(foo.computeFoo());
    }
}
```

On Android, a view can be created in 2 ways : 

1. automatically through XML inflation
2. programmatically, when you call `new CustomView(Context context)`

With RG3, you must get sure that in all cases, the view will receive injections from RoboGuice by explicitly requesting injections.

----

With RG 3.1, things will be a little different : 

RoboGuice 3.1 fully takes in charge the XML inflation and will automatically inject all members into views inflated via XML. Please, also note that during XML inflation, the callback `onFinishInflate()` is called automatically by the platform. XML Inflation will use, automatically, one of the 2 last constructors illustrated above.

Nevertheless, if you provide any additional constructor, then you will be responsible for injecting your own members via RoboGuice (or not). 

It is considered, in this latter case, a good practice to invoke `onFinishInflate()` at the end of your constructor. If you respect this pattern with RoboGuice, you can elegantly use this call back to handle all constructor calls and consider that your injections will be ready inside your custom views.

Here is an example : 

```java
class MyView extends View {
    @Inject Foo foo; 
    @InjectView(R.id.my_view) TextView myView;

    public MyView(Context context) {
        inflate(context,R.layout.my_layout, this);
        RoboGuice.getInjector(getContext()).injectMembers(this);
        onFinishInflate();
    }

    public MyView(Context context, AttributeSet attrs, int defStyle) {
        super(context, attrs, defStyle);
        inflate(context,R.layout.my_layout, this);
    }

    public MyView(Context context, AttributeSet attrs) {
	super(context, attrs);
        inflate(context,R.layout.my_layout, this);
    }

    @Override
    public void onFinishInflate() {
        super.onFinishInflate();
        //All injections are available from here
        //in both cases of XML and programmatic creations (see below)
        myView.setText(foo.computeFoo());
    }
}
```