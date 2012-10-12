When to inject ContextProviders instead of Contexts
===================================================

When injecting Contexts, Activities, and Services (referred to as just "Contexts" in the following) ,it can be confusing to know whether to inject the Context directly, or to instead inject a Provider. They may seem like they'd be the same, but there are situations when they're not.

As a rule of thumb, inject a `Provider<Context>` when you always want access to the active context, and inject a Context when you always want the exact same context that was used when your object was first injected.

Here's why.

It doesn't matter on a single thread
------------------------------------

Contexts and ContextProviders are equivalent on a single thread.


    // A simple pojo that has two different ways to access a context.
    public class Pojo {
        
        @Inject protected Context context;
        @Inject protected Provider<Context> contextProvider;
            
    }



    // A simple activity that uses a Pojo object to do some work.
    public class MyActivity extends RoboActivity {
        @Inject protected Pojo pojo;
        
        public void onCreate( Bundle savedInstanceState ) {
            ...
            // As you can see, in this case using a context and a contextProvider are equivalent.
            assertEquals( pojo.context, pojo.contextProvider.get() );
        }
    }


As you can see, when injected into MyActivity as above, using a context vs. a contextProvider are equivalent. This is because the context is always the current activity.

But it DOES matter on multiple threads
--------------------------------------

Contexts and ContextProviders are NOT NECESSARILY equivalent on multiple threads. Take the following example, which does the same assertion as above but in a background thread.


    // A simple activity that uses a Pojo object to do some work in a background thread.
    public class MyActivity extends RoboActivity {
        @Inject protected Pojo pojo;
        
        public void onCreate( Bundle savedInstanceState ) {
            
            new SafeAsyncTask<Void>() {
                public Void call() {
                    ...
                }
                
                public void onSuccess( Void ignored ) {
                    
                    // WARNING!  THESE MAY NOT BE EQUIVALENT! 
                    assertEquals( pojo.context, pojo.contextProvider.get() );
                    
                }
            }
            
        }
    }


In many cases, `pojo.context` and `pojo.contextProvider.get()` will be equivalent. However, surprisingly often they will not. In particular, it is common for Android to destroy activities and replace them with new ones (for example, on screen orientation changes).

If a user changes their screen orientation while your background thread is executing, `context` will refer to the original Activity which is now destroyed, and `contextProvider.get()` will refer to the new Activity that has been created in its place.

So Which to Use?
----------------

Generally, injecting a Context will probably result in the behavior you're most expecting. However, you may wish to consider injecting a Provider for cases where you wish to be able to recover from screen orientation changes gracefully, and you don't mind checking to make sure that the context is still of the type you're looking for.
