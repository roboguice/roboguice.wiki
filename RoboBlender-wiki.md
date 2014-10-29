RoboBlender is an annotation processor that has been introduced in RoboGuice 3 release.

With RoboBlender, you can expect from 35 to 70% speed improvements on application startup and around 30% of RAM saved.

RoboBlender can be enabled, both for libraries and applications.

## Configuring RoboBlender for a simple application

Put in a few words, it will work out of the box. If your application doesn't use any library that is based on Guice/RG. All you have to do is to enable the annotation processor in your `build.gradle` file : 

```groovy
project.dependencies {
  provided 'org.roboguice:roboblender:3.x.y'
}
```

## Configuring RoboBlender for a large application using libraries

## Configuring RoboBlender for tests

## Proguard instructions

There are no special instructions required to make RoboBlender work. As long as you apply the usual [proguard configuration for RG](https://github.com/roboguice/roboguice/wiki/ProGuard), your settings should work with RoboBlender too.

## Common pitfalls and trouble shooting

### Non-annotated injections

### Disabling RoboBlender

## How does it work ?

RoboBlender is an extension of Blender, in the same way as RoboGuice extends Guice. 

The main idea behind Blender is that Dependency Injection can be divided into 3 topics : 
1. creating bindings (what you do in a RG module)
2. finding injection points (all the @Inject -and siblings- annotated fields, constructor, methods...)
3. assigning bound values into injection points (actually setting the injected field value in the field).

Blender optimizes : 
* step 1, by filtering all the classes that are actually in use by your application / library. RoboGuice defines a lot of bindings, and only a subset of them is used by a given application. RoboBlender will simply discard the unused bindings to save some time at startup.
* step 2, by creating an *annotation database* (built at compile time) that contains all injection points in your application. By default Guice scans all your classes and all fields, methods and constructors to detect injection points. Thanks to RoboBlender, we know where those injection points are at compile time and we directly 'feed' the injection points to Guice to save time & RAM.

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

