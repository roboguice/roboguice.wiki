#### Install RoboGuice for Non-Maven Projects

# Installation for Non-Maven Projects


Download the following jar files and add them to your lib directory:

-   [RoboGuice 2.0](http://repo1.maven.org/maven2/org/roboguice/roboguice/2.0/roboguice-2.0.jar)
-   [Guice 3.0-no\_aop](http://repo1.maven.org/maven2/com/google/inject/guice/3.0/guice-3.0-no_aop.jar)
-   [jsr330](http://repo1.maven.org/maven2/javax/inject/javax.inject/1/javax.inject-1.jar) javax.inject (JSR-330 support)
-   [jsr305](http://repo1.maven.org/maven2/com/google/code/findbugs/jsr305/1.3.9/jsr305-1.3.9.jar) *(optional support for [@Nullable annotation](http://code.google.com/p/google-guice/wiki/UseNullable), if desired)*

Configure your IDE to add these libraries to your project.

We also recommend that you configure your IDE to find the source jars for these projects. This is optional, but it makes debugging easier should you need to see what any of these libraries is doing. The sources can be found in these directories:

-   [RoboGuice Directory](http://repo1.maven.org/maven2/org/roboguice/roboguice/)
-   [Guice Directory](http://repo1.maven.org/maven2/com/google/inject/guice/)
-   [jsr305 Directory](http://repo1.maven.org/maven2/com/google/code/findbugs/jsr305/)
-   [jsr330 Directory](http://repo1.maven.org/maven2/javax/inject/javax.inject/1/)