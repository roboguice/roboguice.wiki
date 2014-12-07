## Installation for Gradle Projects

Add the following pom to the `dependencies` section of your gradle build file :

```groovy
    project.dependencies {
        compile 'org.roboguice:roboguice:3.+'
        provided 'org.roboguice:roboblender:3.+'
    }
 ```

If you'd like to be able to mark certain injections as Nullable, you can either use the [android support annotations](http://tools.android.com/tech-docs/support-annotations) in your local Android SDK, or you can add the optional [@Nullable annotation](http://code.google.com/p/google-guice/wiki/UseNullable) like this :

```groovy  
    project.dependencies {
        // For the optional Nullable annotation
        compile 'com.google.code.findbugs:jsr305:1.3.9'
    }
```

(Any annotation whose name is "Nullable" will work.)