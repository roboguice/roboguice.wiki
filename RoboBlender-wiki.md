RoboBlender is an annotation processor that has been introduced in RoboGuice 3 release.

With RoboBlender, you can expect from 35 to 70% speed improvements on application startup and around 30% of RAM saved. You will also note that garbage collector runs much less often with RoboBlender.

RoboBlender can be enabled, both for libraries and applications. *RoboBlender is purely optional. If you don't set it up, RG will work, but you won't benefit from RG latest improvements.*

In this document, we only provide instructions for Gradle as it is becoming the de facto standard build system for Android. All of this would work for maven as well, but we don't provide support for it.

## Configuring RoboBlender for a simple application

Put in a few words, it will work out-of-the-box (Mike's favorite sentence ;)). If your application doesn't use any library that is based on Guice/RG, except RG itself. All you have to do is to enable the annotation processor in your `build.gradle` file : 

```groovy
project.dependencies {
  provided 'org.roboguice:roboblender:3.x.y'
}
```

## Configuring RoboBlender for a large application using libraries

For advanced projects, configuration is slightly different. Let's say you define a project like : 

```bash
+ root
+-- app
+-- libA
+-- libB
```

In that case, you want RoboBlender to generate 3 annotation databases (see below for more details about annotation databases). The only problem is to generate annotation databases in different packages so that they don't erase each other (or create dexing duplication problems). For this, we pass a parameter to the (Robo)Blender annotation processor, it has to be prefixed with '-A', don't forget it ! (That's a javac convention.)

In `app` project, add to your `build.gradle` : 
```groovy
project.tasks.withType(JavaCompile) { task ->
    options.compilerArgs << "-AguiceAnnotationDatabasePackageName=<your app package>"
}
```

In `libA` project, add to your `build.gradle` : 
```groovy
project.tasks.withType(JavaCompile) { task ->
    options.compilerArgs << "-AguiceAnnotationDatabasePackageName=<your libA package>"
}
```

In `libB` project, add to your `build.gradle` : 
```groovy
project.tasks.withType(JavaCompile) { task ->
    options.compilerArgs << "-AguiceAnnotationDatabasePackageName=<your libB package>"
}
```

Then, you need to indicate to RoboGuice in which package your annotation databases are located. For this, in the app `AndroidManifest.xml`, add the following : 

```xml
    <application ...>
        <meta-data android:name="roboguice.annotations.packages" android:value="<your app package>,<your libA package>,<your libB package>"/>
    </application>
``` 

The package names you define are arbitrary, *but they must be valid java package names.* 

## Configuring RoboBlender for tests

Based on the same principle, you can, for sure, use RG/RoboBlender in your tests. This applies both to standard Android tests or Robolectric tests. The only thing to care about is to create to different annotation databases in 2 different packages. One for the app annotation database, and one for the tests :

In `app` project, add to your `build.gradle` : 
```groovy
project.tasks.withType(JavaCompile) { task ->
  if (!task.name.contains('Test')) {
    options.compilerArgs << "-AguiceAnnotationDatabasePackageName=<your app package>"
  } else {
    options.compilerArgs << "-AguiceAnnotationDatabasePackageName=<your app package + '.test'>"
  }
}
```
## Proguard instructions

There are no special instructions required to make RoboBlender work. As long as you apply the usual [proguard configuration for RG](https://github.com/roboguice/roboguice/wiki/ProGuard), your settings should work with RoboBlender too.

## Common pitfalls and trouble shooting

### Non-annotated injections

In advanced RG based applications, it is sometimes desirable to use injections but without annotations like this (for instance) : 

```java
class A {
   A(Context context) {
      Foo foo = RoboGuice.getOrCreateBaseApplicationInjector(context).getInstance(Foo.class);
      foo.bar();
   }
}
```

If your class `Foo` is never injected via an annotation (i.e. `@Inject Foo foo`) inside your app, then RoboBlender will not honor the binding as it considers class `Foo` to be not bound. To force RG to bind the class `Foo`, you will have to use the `superbind` method of your *RG module* : 

```java
public class TestModule extends AbstractModule {
  public TestModule(Application application) {
  }
  @Override
  protected void configure() {
    superbind(Foo.class).to(FooImpl.class);  //note the superbind method invocation instead of bind
  }
}
```

### Wrong binding and injection

In RoboGuice 2, and it Guice at large, it is perfectly legitimate to inject an implementation class directly. For instance, it would be possible *with RG 2* to define a module : 

```java
public class TestModule extends AbstractModule {
  public TestModule(Application application) {
  }
  @Override
  protected void configure() {
    bind(Foo.class).to(FooImpl.class);  //note the superbind method invocation instead of bind
  }
}
```

And later, to inject the implementation class directly : 

```java
class A {
   @Inject FooImpl foo;
}
```

Nevertheless, this is not a good practice : you should gain abstraction and inject `Foo`, not its implementation. With RG 3, the above code would not work as `FooImpl`is not considered to be bound. *With RG3*, you *must* use : 

```java
class A {
   @Inject Foo foo;  //inject a Foo and let RG find the implementation class.
}
```

(As stated earlier, an alternative would be to use `superbind(FooImpl)`, but here, as we define an abstraction, the above code is the most virtuous solution).

### Disabling RoboBlender

It is always possible to disable RoboBlender, in your tests, or in your app. This allows to run the application without Blender and benchmark performance gains, or to get trouble shoot a potential bug in RoboBlender usage (or in RoboBlender itself). To disable RoboBlender, there are 2 ways : 

* using an environment variable : `roboguice.useAnnotationDatabases=false`. This can be useful for tests..
* by code `RoboGuice.setUseAnnotationDatabases(false)`. This must be done *before* creating the first injector, for instance inside an application class.

## Javadoc problems

By default RoboBlender creates the annotation database in the target classes directory of your build. This can prevent Javadoc or other technologies (like byte code weavers) to work properly.

In that case, you can tell RoboBlender to generate annotation databases into a different folder : 

```groovy
variants.all { variant ->
  variant.javaCompile.options.compilerArgs += ['-s', project.file('build/generated')]
}
```

## How does it work ?

RoboBlender is an extension of Blender, in the same way as RoboGuice extends Guice. 

The main idea behind Blender is that Dependency Injection can be divided into 3 topics : 
1. creating bindings (what you do in a RG module)
2. finding injection points (all the `@Inject` -and siblings- annotated fields, constructor, methods...)
3. assigning bound values into injection points (actually setting the value in the field).

Blender optimizes : 
* step 1, by filtering all the classes that are actually in use by your application / library. RoboGuice defines a lot of bindings, and only a subset of them is used by a given application. RoboBlender will simply discard the unused bindings to save some time at startup.
* step 2, by creating an *annotation database* (built at compile time) that contains all injection points in your application. By default Guice scans all your classes and all fields, methods and constructors to detect injection points. Thanks to RoboBlender, we know where those injection points are at compile time and we directly 'feed' the injection points to Guice to save time & RAM.

You can find a more in-depth presentation of RoboBlender on [speakerdeck](https://speakerdeck.com/stephanenicolas/blender-boosting-guice-with-annotation-processing). 

We are actively researching alternatives technological solutions to speed up Guice even more. You can access our [technology review page in the wiki](https://github.com/roboguice/roboguice/wiki/Alternatives-to-reflection-for-Android). Feel free to contribute to new ideas.

### The annotation database 

RoboBlender & Blender are annotation processors that create an annotation database at compile time.

The annotation database contains : 
* the name of all classes that are bound in your application. For instance, if you declare a class like : 
```java
public class A {
  @Inject String s;
}
```
Blender considers that the class `String` is bound.

* the descriptions (type of fields, signature of methods/constructor) that use an @Inject annotation. For instance, if you declare a class like : 

```java
public class A {
  @Inject String s;
}
```
Blender will create an entry for class `A`, field `s` of type `String`.

The annotation database is generated on a project basis. This means that if you use both a library that use RG and an application that uses RG itself, we will generate 2 annotation databases.

Annotation databases are not data structures.. They are expressed in the form of java code. The advantages of this technique are that : 
* it's easy to embed them in Android and Java apps, which have very different resource loading mechanisms.
* you can see the code of the annotation database and check it in last resort if you suspect a bug.
* databases are designed to be merged at runtime, thus we don't create a new data structure that will require to be merged as soon as it is created : we directly generate the code to merge them.

Note : we use [apache velocity](http://velocity.apache.org/) to create annotation databases, at compile time.

You can find the annotation database after RoboBlender has been activated in your project, look for a class named `AnnotationDatabaseImpl`. By default, it is located in the default java package, but this can be customized.

## Where is the RoboBlender / Blender codebase 

Blender is actually a fork of Guice based on Guice 4. It has recently been [submitted to the Guice team](https://groups.google.com/forum/#!topic/google-guice/ydkiSCMTSdU) and we should hear from them soon. 

You can find the source code of RoboBlender on our [fork repo on GH](https://github.com/stephanenicolas/google-guice/tree/snicolas-mburton-blender-after-merge).

## Future plans 

We started to work on RG 4 as soon as RG 3 has been released. RG 4 will include a gradle plugin that will configure RoboBlender and many other RG related things automatically for you.

Current state of RG can be found on our GH repo, branch `v4`.

## Wanna contribute ?

Please, do ! ;) 
RG team is glad to accept PRs of good quality, with tests and that pass our checkstyle.
