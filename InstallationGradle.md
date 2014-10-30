## Installation for Gradle Projects

Add the following pom to your `<dependencies>` list in your pom.xml:

```groovy
    project.dependencies {
        compile 'org.roboguice:roboguice:3.+'
        provided 'org.roboguice:roboblender:3.+'
    }
 ```

If you'd like to be able to mark certain injections as Nullable, you'll want to add the optional [@Nullable annotation](http://code.google.com/p/google-guice/wiki/UseNullable) as well. Any annotation, from any package/jar, whose name is "Nullable" will work, for instance, you can use findbugs jars like this :

```groovy  
    project.dependencies {
        // For the optional Nullable annotation
        compile 'com.google.code.findbugs:jsr305:1.3.9'
    }
```

But any other Nullable annotation would work, like those contained in [android support annotations](http://tools.android.com/tech-docs/support-annotations), though it is not available on maven central but only in your local android sdk maven repo.

