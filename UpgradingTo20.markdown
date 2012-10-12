Migration Guide for Upgrading from RoboGuice 1.1 to 2.0

Introduction
============

RoboGuice 2.0 introduces a significantly simplified and more robust way of doing things, but requires some changes to your applications to use the new version. It shouldn't take you long and you'll like the way things look after.

Below are instructions on how to do the migration. But first, [download the latest beta of 2.0](http://repo1.maven.org/maven2/org/roboguice/roboguice/). 2.0 is still undergoing active development, so please don't use it in your production code just yet.

What's New
==========

-   Support for Fragments
-   Drastically simplified bootstrapping. If you don't need any custom bindings, you don't have to do anything other than extend from `RoboActivity`. No more implementing a custom `RoboApplication` class!
-   Guice 3.0 and Maven 2.0 and 3.0 support
-   Access to the current injector from anywhere using `RoboGuice.getInjector(Context)`, modeled after `Guice.getInjector()`. As always, it's preferable not to use the Injector class directly, but it's handy to have access to it when you need it. This also dramatically simplifies writing unit tests.
-   Improved reliability around ContextScoping, and a working `@ContextSingleton` annotation
-   The ability to use `@InjectView` in Views (although you'll need to call `RoboGuice.injectMembers()` yourself, since there's no `RoboView` base class and probably never will be)

Migrating
=========

-   If you had any references to Guice 2 in your pom, make sure you remove them.
-   Update your roboguice pom to use the latest 2.0 version:

```xml
	<dependency>
	  <groupId>org.roboguice</groupId>
	  <artifactId>roboguice</artifactId>
	  <version>ROBOGUICE-VERSION</version>
	</dependency>
```

> Click [here](#Snapshots) if you wish to use snapshots instead of betas, although betas are generally more stable and we'll be able to help you out more easily if you're using a beta and run into an issue.

If you used @Nullable in guice2, you won't find it in the guice3 jar anymore. You can get it by adding the following dependency to your project:

```xml
	<dependency>
	    <groupId>com.google.code.findbugs</groupId>
	    <artifactId>jsr305</artifactId>
	    <version>1.3.9</version>
	    <scope>test</scope>
	</dependency>
```

If you use fragments you also need to include the compatibility library in your build. The easiest way is to add the public v4 !r6 pom:

```xml
	<dependency>
	    <groupId>android.support</groupId>
	    <artifactId>compatibility-v4</artifactId>
	    <version>r6</version>
	</dependency>
```

The v13 is not available in a public maven repository yet. See the documentation on the Android Developer site if you use ant or [this gist](https://gist.github.com/1259514) if as an example if you use Maven. For Maven users use the [Maven Android SDK Deployer](https://github.com/mosabua/maven-android-sdk-deployer) to get the libraries into your Maven repository easily. **It's no longer necessary/possible to inherit from `RoboApplication` any more since that class is gone. If you wish to override the default !RoboGuice bindings, you may specify a custom module classname in a string-array resource called "roboguice\_modules" in `res/values/roboguice.xml`. eg.**

```xml
	<?xml version="1.0" encoding="utf-8"?>
	  <resources> 
	    <string-array name="roboguice_modules">
	    <item>com.mypackage.MyModule</item>
	  </string-array>
	</resources>
```

-   Any such module should extend AbstractModule rather than RoboModule and needs to have a no argument constructor since it will be created via reflection and newInstance. Alternately, you can use a single-argument constructor that takes a Context, if your module needs to have access to the application context.
-   If you used SharedPreferences, RoboGuice1 used to use a default prefs file named "default.xml". RoboGuice2 will now use the same prefs file as `PreferenceManager.getSharedPreferences()`, which is usually something like `com.yourpackage_preferences.xml`. If you would like to change back to the old filename (or any other filename), add this to your module: `bindConstant().annotatedWith(SharedPreferencesName.class).to("default");`
-   For situations such as testcases, you can avoid having to use a resource file by calling [RoboGuice.setApplicationInjector(Application,Module...)](http://code.google.com/p/roboguice/source/browse/roboguice/src/main/java/roboguice/RoboGuice.java#53) in the setup() portion of your test. You can also use this directly in your Application class if you wish to bypass the config file.
-   If you are injecting a context-scoped class using a provider into a non-context-scoped class, you must now use a ContextScopedProvider instead of a Provider to do so. If you don't, RoboGuice will throw an error when you call get().
-   Any Class that uses `@Inject Context` or `@Inject Provider<Context>` in a non-static field should now be marked `@ContextSingleton` or bound `in(ContextSingleton.class)`
-   Any Class that uses a `@ContextSingleton` class should also be `@ContextSinglton`ed.
-   The `@ContextScoped` annotation has changed name to `@ContextSingleton` in the most recent updates to the Roboguice 2 beta.
-   If you previously used the static injection pattern to inject providers into objects that were not created by RoboGuice (eg. created directly by you using new), you can still do that, but a better pattern is stop using static injection and instead simply call `RoboGuice.injectMembers()` from your object's constructor.

New in 2.0 RC2b
---------------

-   Fix a memory leak.
-   This release now enforces a constraint that injection can only be performed on contexts that extend from Robo base classes. This shouldn't impact most applications

New in 2.0 RC1
--------------

-   Bug fixes

New in 2.0b4
------------

-   Switch to compatibility library r6

New in 2.0b3
------------

-   AccountManager binding
-   Handlers now created on main looper thread by default
-   @InjectFragment
-   RoboGuice.injectMembers()
-   Rename ContextScoped to ContextSingleton
-   @ContentView
-   ensure event registrations are executed in the order they're created
-   switch back to compatibility-v4
-   For contributors: compatibility with sdk 13+

Snapshots
=========

Need a fix that hasn't been released into a beta or dot release yet? You can use a snapshot build if necessary. If you use Maven add this repository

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
      <version>2.0-SNAPSHOT</version>
    </dependency>
```

and update the roboguice version as required if snapshot versions change.