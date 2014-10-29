## Installation for Gradle Projects

Add the following pom to your `<dependencies>` list in your pom.xml:

```groovy
    project.dependencies {
        compile 'org.roboguice:roboguice:3.+'
        provided 'org.roboguice:roboblender:3.+'
    }
 ```

If you'd like to be able to mark certain injections as Nullable, you'll want to add the optional [@Nullable annotation](http://code.google.com/p/google-guice/wiki/UseNullable) as well.  You may not use this, but if you'd like to:

```groovy  
    project.dependencies {
        // For the optional Nullable annotation
        compile 'com.google.code.findbugs:jsr305:1.3.9'
    }
```

