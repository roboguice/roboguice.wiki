# The Bleeding Edge: What's New in 3.0

Did you know that RoboGuice is on hundreds of millions of phones and is one of the most widely deployed Android libraries?
RoboGuice 3.0 is focused on taking performance to the next level.  It is not yet ready for use in production apps, but we expect a beta release by the summer.

## alpha-2 Changes (May 2014)


        <dependency>
            <groupId>org.roboguice</groupId>
            <artifactId>roboguice</artifactId>
            <version>3.0-alpha-2</version>
        </dependency>


* RoboAppWidgetProvider
* GlobalEventManager
* View injection support #158  
* Modules are defined in AndroidManifest.xml instead of roboguice.xml
* Support libraries are now optional
* Performance improvements
* (internal) Wiki and Issues migrated to github
* (internal) Switch to Robolectric2 and Travis 
* (internal) Code now passes findbugs, pmd, and codestyle


## alpha-1 Changes
* EventManager now fires from onStartCommand instead of onStart 7076a43 7076a43
* Added EasyMock and Mockito test cases 7076a43
* Refactor Ln logging so it can more easily be overridden 7076a43 7076a43 3c2d18c39f
* Add OnSaveInstanceStateEvent 9cbfb6f19d
* Activity and Service events now share the same classes where it makes sense e527f28d51
* Deprecate SafeAsyncTask and add a new primitive called AndroidCallable 65d30937ae 2db5fb8e47
* Event classes now contain the current context db9ce14fd4
* Support for ActionBarSherlock b2a59649e1
* Remove support for static resource injection due to severe performance overhead




## Migration Instructions from RoboGuice 2.x
 
TBD


## Bug Fixes
* Fix for ConcurrentModificationException #88 #86 
