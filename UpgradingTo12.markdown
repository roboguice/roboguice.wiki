Migration Guide for Upgrading from RoboGuice 1.1 to 1.2

Introduction
============

RoboGuice 1.2 introduces a significantly simplified and more robust way of doing things, but requires some changes to your applications to use the new version. It should only take a few minutes and you'll like the way things look after.

Below are instructions on how to do the migration. But first, here are the development builds of [1.2-SNAPSHOT](https://oss.sonatype.org/content/repositories/snapshots/org/roboguice/roboguice/1.2-SNAPSHOT/). 1.2 is still undergoing active development, so please don't use it in your production code just yet.

What's New
==========

-   Drastically simplified bootstrapping. If you don't need any custom bindings, you don't have to do anything other than extend from `RoboActivity`. No more implementing a custom `RoboApplication` class!
-   Guice 3.0 and Maven 3.0 support
-   Access to the current injector from anywhere using `RoboGuice.getInjector(Context)`, modeled after `Guice.getInjector()`. As always, it's preferable not to use the Injector class directly, but it's handy to have access to it when you need it. This also dramatically simplifies writing unit tests.
-   Improved reliability around ContextScoping, and a working `@ContextScope` annotation
-   The ability to use `@InjectView` in Views (although you'll need to call `RoboGuice.injectMembers()` yourself, since there's no `RoboView` base class and probably never will be)

Migrating
=========

-   Replace your Guice2-noaop lib with Guice3-noaop
-   If you use Maven add this repository

```xml
    <repositories>
        <repository>
          <id>oss-sonatype</id>
          <name>oss-sonatype</name>
          <url>https://oss.sonatype.org/content/repositories/snapshots/</url>
          <snapshots>
            <enabled>true</enabled>
          </snapshots>
        </repository>
    </repositories>
```

and update your dependencies to this for now

```xml
    <dependency>
        <groupId>com.google.inject</groupId>
        <artifactId>guice</artifactId>
        <version>3.0</version>
        <classifier>no_aop</classifier>
    </dependency>
    <dependency>
        <groupId>org.roboguice</groupId>
        <artifactId>roboguice</artifactId>
        <version>1.2-SNAPSHOT</version>
    </dependency>
```

and update the roboguice version as required if snapshot versions change.

-   If you use fragments you also need to include the compatibility library in your build. See the documentation on that on the Android Developer site if you use ant or [this gist](https://gist.github.com/1259514) if as an example if you use Maven. For Maven users use the [Maven Android SDK Deployer](https://github.com/mosabua/maven-android-sdk-deployer) to get the libraries into your Maven repository easily.
-   It's no longer necessary/possible to inherit from `RoboApplication` any more since that class is gone. If you wish to override the default RoboGuice bindings, you may specify a custom module classname in a string-array resource called "roboguice_modules" in `res/values/roboguice.xml`. eg.

```xml
    <?xml version="1.0" encoding="utf-8"?>
    <resources> 
        <string-array name="roboguice_modules">
          <item>com.mypackage.MyModule</item>
        </string-array>
    </resources>
```

-   Any such module should extend AbstractModule rather than RoboModule and needs to have a no argument constructor since it will be created via reflection and newInstance
-   For situations such as testcases, you can avoid having to use a resource file by calling [RoboGuice.setApplicationInjector(Application,Module...)](http://code.google.com/p/roboguice/source/browse/roboguice/src/main/java/roboguice/RoboGuice.java#53) in the setup() portion of your test.
-   If injecting a context-scoped class using a provider, you must now use a ContextScopedProvider instead of a Provider to do so. If you don't, RoboGuice will throw an error when you call get().
-   Any Class that uses `@Inject Context` or `@Inject Provider<Context>` in a non-static field should now be marked `@ContextScope`d or bound `in(ContextScope.class)`
-   Any Class that uses a `@ContextScope` class should also be `@ContextScope`d.

