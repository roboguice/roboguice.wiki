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

If you'd like to be able to mark certain injections as Nullable, you'll want to add the optional [@Nullable annotation](http://code.google.com/p/google-guice/wiki/UseNullable) as well.  You may not use this, but if you'd like to:

```xml
        <!-- For the optional Nullable annotation -->
        <dependency>
            <groupId>com.google.code.findbugs</groupId>
            <artifactId>jsr305</artifactId>
            <version>1.3.9</version>
        </dependency>
```


