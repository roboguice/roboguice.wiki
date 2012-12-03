# Your First Fragment Injection

## Overview

Just like with Activities you can also use injection in Fragments. To do this you need to:

1. Make your Fragment extend `RoboFragment`
1. Set your layout (if using View injection)
1. Inject your views, resources, objects, whatever.

## Example

```java
public class MyFragment extends RoboFragment {
    // Inject your view
    @InjectView(R.id.text1) TextView nameTextView;

    // Inflate your view as you normally would for any fragment...
    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
        return inflater.inflate(R.layout.my_layout, container, false);
    }


  }
```