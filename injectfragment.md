# Your First Fragment Injection

## Overview

Just like with views you can also inject fragments. To do this you need to:

1. Make your activity extend `RoboActivity`
2. Annotate your fragment field with `@InjectFragment`

## Example

```java
public class MyActivity extends RoboActivity {
      @InjectFragment(R.id.fragment) Fragment fragment;
  }
```

Note that this only works if the fragment is present in the View hierarchy, so for example when the fragment is defined in the layout XML. This won't work if you add the fragment in the `onCreate` of your activity.