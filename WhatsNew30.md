# What's New in RoboGuice 3.0

I'm pleased to announce the release of RoboGuice 3, the most widely used dependency injection framework for Android.  RoboGuice is currently used in thousands of apps and hundreds of millions of devices.

We added some new features to RoboGuice, but development of RoboGuice 3.0 was focused primarily around performance.  Based on our testing, we expect most apps to see improved startup times of between 35% and 75%.  This was accomplished primarily through the use of a compile-time annotation processor that preprocesses your code and only computes the injections that your app needs.

What's New in RoboGuice 3:
- Compile-time annotation processing using Blender, a Guice preprocessor
- Simplified roboguice configuration using AndroidManifest
- Use InjectView inside of custom views
- The complete [changelog](https://github.com/roboguice/roboguice/issues?q=milestone%3A3.0+is%3Aclosed)

To upgrade from RoboGuice 2, visit our [upgrade instructions](https://github.com/roboguice/roboguice/wiki/Upgrade-Instructions-from-RoboGuice-2).

We think RoboGuice 3 remains easier to use than other DI frameworks out there, and with these performance boosts we think most apps should gain a lot of performance headroom.   We're also seeing additional boosts from the rising tide of Android device performance as well.  Last year's Nexus 5 outperforms the original Mac Mini, iMac, and Macbook Air, not to mention the top of the line devices released this year.

Even with the faster devices in the market we want to keep improving RoboGuice for older devices, so work has already begun on RoboGuice 4.  RoboGuice 4 will further shift even more computation to the compilation phase, while still providing all of the power and flexibility of runtime dependency injection.  We have more developers than we did back when we wrote version 2, so we expect to be able to release major new versions more quickly in the future.

RoboGuice 3 has already been in production use in the Groupon app for several months, so we believe it's pretty solid and ready for production in your apps.  To upgrade, visit this page XX for instructions.

Go upgrade your apps!  And if you run into any trouble, you'll get the best response from StackOverflow, but you can also reach us on the RoboGuice Group.

Cheers,
The RoboGuice Team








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


