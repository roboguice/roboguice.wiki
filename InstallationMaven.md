## Installation for Maven Projects

Add the following pom to your `<dependencies>` list in your pom.xml:

```xml
        <dependency>
            <groupId>org.roboguice</groupId>
            <artifactId>roboguice</artifactId>
            <version>x.y.z</version>
        </dependency>
        <!-- If you use RG 3, you can optionally add RoboBlender (advised) -->
        <dependency>
            <groupId>org.roboguice</groupId>
            <artifactId>roboblender</artifactId>
            <scope>provided</scope>
            <version>x.y.z</version>
        </dependency>
```

If you'd like to be able to mark certain injections as Nullable, you'll want to add the optional [@Nullable annotation](http://code.google.com/p/google-guice/wiki/UseNullable) as well.  Any annotation, from any package/jar, whose name is "Nullable" will work, for instance, you can use findbugs jars like this :

```xml
        <!-- For the optional Nullable annotation -->
        <dependency>
            <groupId>com.google.code.findbugs</groupId>
            <artifactId>jsr305</artifactId>
            <version>1.3.9</version>
        </dependency>
```

But any other Nullable annotation would work, like those contained in [android support annotations](http://tools.android.com/tech-docs/support-annotations), though it is not available on maven central but only in your local android sdk maven repo (you can import them locally using [maven sdk deployer](https://github.com/mosabua/maven-android-sdk-deployer)).
