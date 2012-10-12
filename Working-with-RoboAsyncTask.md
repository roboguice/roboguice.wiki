Working with background tasks.

RoboAsyncTask
-------------

Use RoboAsyncTask to perform operations in the background. RoboAsyncTask provides three capabilities beyond what Android's builtin AsyncTask does:

1.  Proper exception handling via `onException()` and `onFinally()`.
2.  Implements the standard Callable interface, allowing you to leverage much of java.util.concurrent.
3.  Injection.

Example
-------

```java
    /**
     * Takes a string as a search and brings back another string as result 
     * from the search. The actual search is implemented in the 
     * KeywordSearchRequest.. 
     *
     * Usage: new KeywordSearchTask("puppies").execute();
     * 
     * Courtesy of Manfred Moser
     */
    public class KeywordSearchTask extends RoboAsyncTask<String> { 
        
        @Inject protected ProgressDialog dialog;

        protected String searchterm; 

        public KeywordSearchTask(String searchterm) { 
            this.searchterm = searchterm; 
        } 
        
        // call() always executes in the background.  See java.util.concurrent.Callable.
        // Everything else (eg. onSuccess, etc.) will execute in the UI thread.
        public String call() throws Exception {            
            return new KeywordSearchRequest().getResult(searchterm);
        } 
        
        @Override 
        protected void onPreExecute() { 
            // do this in the UI thread before executing call()
            dialog.setMessage(loadingLabel).show(); 
        } 
        
        @Override 
        protected void onSuccess(String result) { 
            // do this in the UI thread if call() succeeds
            resultView.setText(result); 
        } 
        
        @Override 
        protected void onException(Exception e) { 
            // do this in the UI thread if call() threw an exception
            Toast.makeText(SearchActivity.this, failureMessage, Toast.LENGTH_SHORT).show(); 
        } 
        
        @Override 
        protected void onFinally() { 
            // always do this in the UI thread after calling call()
            if (dialog.isShowing())
                dialog.dismiss();            
        } 
    }
```

Don't care about Injection?
---------------------------

You can use RoboAsyncTask's parent class, SafeAsyncTask if you want all of these advantages but don't care about injection.


Advanced Topics
---------------

1.  You can add support for interrupted threads (eg. `RoboAsyncTask.cancel(true)`) by overriding `onInterrupted()`.
2.  Want to subclass RoboAsyncTask? For some subclasses, you may need to provide your own implementation of `class RoboAsyncTask.Task`, and override `RoboAsyncTask.newTask()` to instantiate your new class.

Advanced Topic: Managing your own Thread Pools
----------------------------------------------

`RoboAsyncTask.execute()` is simply a shortcut to call `execute()` on RoboAsyncTask's built-in [Executor](http://download.oracle.com/javase/6/docs/api/java/util/concurrent/Executor.html), which is fixed thread pool of 25 threads.

If you'd like to do anything fancy such as use a single thread Executor for one-at-a-time background operations, or using your own ThreadFactory to name your threads differently, use your own Executor instead of calling `execute()`. See the documentation for java.util.conurrent for more details, but here's an example:

```java
    final KeywordSearchTask keywordSearch = new KeywordSearchTask("puppies");
    final Executor executor = Executors.newSingleThreadExecutor();

    executor.execute( keywordSearch.future() );
```

We don't recommend that you override the `RoboAsyncTask.execute()` method, since your tweaks won't get executed if someone uses a custom executor.

Advanced Topic: Handling cancelation
------------------------------------

SafeAsyncTasks support the `cancel(boolean mayInterruptThread)`. If you'd like to cancel a task, simply call `cancel(true/false)`. `cancel(false)` is beyond the scope of this document (see [Future](http://download.oracle.com/javase/1.5.0/docs/api/java/util/concurrent/Future.html)), but if you'd like to make interruptible tasks via `cancel(true)` then you just need to override `onInterrupted(InterruptedException)` in your task.

```java
    public class ExampleBackgroundTask extends RoboAsyncTask<Void> {

        public Void call() throws Exception {
            Ln.d("Doing some junk in background thread %s", this);
            Thread.sleep(10*1000);
            return null;
        }

        @Override
        protected void onInterrupted(InterruptedException e) {
            Ln.d("Interrupting background task %s", this);
        }
    }


    // USAGE
    final ExampleBackgroundTask t = new ExampleBackgroundTask();
    t.execute();
    ...
    t.cancel(true);
```

Advanced Topic: Dealing with Activity death
-------------------------------------------

Sometimes you want your background tasks to continue operating after an activity has been destroyed. However, frequently background tasks don't make sense once an activity is destroyed. For example, it may no longer be useful to keep downloading an image if you have no View object to attach it to.

If you'd like your background tasks to get automatically canceled when your activity is destroyed, use the `@Observes OnDestroyEvent` pattern:

```java
    public class ExampleBackgroundTask extends RoboAsyncTask<Void> {

        public Void call() throws Exception {
            Ln.d("Doing some junk in background thread %s", this);
            Thread.sleep(10*1000);
            return null;
        }

        @Override
        protected void onInterrupted(InterruptedException e) {
            Ln.d("Interrupting background task %s", this);
        }

        // If the activity is destroyed, this handler will make sure
        // that this background task gets canceled.
        protected void onActivityDestroy(@Observes OnDestroyEvent ignored ) {
            Ln.d("Killing background thread %s", this);
            cancel(true);
        }
    }
```

