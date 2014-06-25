### RoboGuice built-in base classes

#### Version 2.0

RoboGuice, since version 2.0, offers a lot of different base classes you can extend from to create an application : 

* native activity classes (Activity, ListActivity, ActivityGroup, etc), fragments.
* support activity class (FragmentActivity), support fragments.
* services, content providers and broadcast receivers.

#### Version 3.0

RoboGuice, since version 3.0, offers all RoboGuice 2.0 base classes and adds integration with the new Google Map Fragments and action bar sherlock integration. 

### Custom base class activities 

In case your base activity class already extends a different library, the best way to get all the power of RoboGuice is to copy all the code contained in `RoboActivity`. The most important lines to receive injections (and register your even listeners) is : 

```java
public MyActivity extends OtherBaseClassActivity {

    protected EventManager eventManager;
    protected HashMap<Key<?>,Object> scopedObjects = new HashMap<Key<?>, Object>();

    @Inject ContentViewListener ignored; // BUG find a better place to put this

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        final RoboInjector injector = RoboGuice.getInjector(this);
        eventManager = injector.getInstance(EventManager.class);
        injector.injectMembersWithoutViews(this);
        super.onCreate(savedInstanceState);
        eventManager.fire(new OnCreateEvent<Activity>(this,savedInstanceState));
    }

   @Override
    protected void onStop() {
        try {
            eventManager.fire(new OnStopEvent(this));
        } finally {
            super.onStop();
        }
    }

    @Override
    protected void onDestroy() {
        try {
            eventManager.fire(new OnDestroyEvent<Activity>(this));
        } finally {
            try {
                RoboGuice.destroyInjector(this);
            } finally {
                super.onDestroy();
            }
        }
    }

    @Override
    public void onContentChanged() {
        super.onContentChanged();
        RoboGuice.getInjector(this).injectViewMembers(this);
        eventManager.fire(new OnContentChangedEvent(this));
    }

    @Override
    public Map<Key<?>, Object> getScopedObjectMap() {
        return scopedObjects;
    }
}
```

But please not that you should copy all the features of `RoboActivity` to be more consistant with RoboGuice. Enjoy, it's open source !!