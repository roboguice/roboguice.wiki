# Your First Resource Injection

## Overview

To inject your first resource into an activity, you'll need to:
1. Inherit from !RoboActivity
2. Annotate your resources with `@InjectResource`

## Your First Resource Injection

First you need an Activity that inherits from !RoboActivity:

```java
public class MyActivity extends RoboActivity {
    // your code goes here
```

Assuming that you have an animation `my_animation.xml` in your `res/anim` folder you can now reference it with an annotation

```java
public class MyActivity extends RoboActivity {
    @InjectResource(R.anim.my_animation) Animation myAnimation;
    
    // the rest of your code
}
```

That's it!

## More Resource Injections

You can of course inject any type of resource, Strings, Animations, Drawables, etc...
