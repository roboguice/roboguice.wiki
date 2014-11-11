## Introduction

If you're a user of RoboGuice, you will probably not need to read this documentation.  However, if you're a developer of RoboGuice, this page will be useful to you.

## Requirement

 * Java SDK installed
 * Android SDK installed
 * Apache Maven installed

## How to Build the Source

  * Install Apache Maven from http://maven.apache.org/
  * Install the Android SDK including all platform versions and all extras
  * Run ```mvn clean install -P default,guice``` from the root directory to build the embedded version of guice, roboguice and the sample astroboy.
  * After you have build the guice fork once, you don't need to rebuild it except if you modify it, you can then just use ```mvn clean install```
  * Deploy astroboy on a connected device/emulator with
```
  cd astroboy
  mvn android:deploy  # Deploy
  mvn android:run     # Run
```

## Common Build Targets in roboguice folder (library code)

  * `mvn` or `mvn package`- build jar
  * `mvn install` - install jars to your local ~/.m2 directory and do full build including any tests
  * `mvn javadoc:javadoc` - build javadocs
  * `mvn source:jar` - build sources jar file
  * `mvn deploy` - build and deploy the jar to oss.sonatype.org to stage before making publicly available

## Common Build Targets in sample folder (Astroboy example code) 

 * `mvn install` to build the apk
 * `mvn android:deploy` to deploy the apk to a running emulator or device
 * `mvn android:run` to run astroboy inside the emulator or device

## Common Build Targets in tests folder (instrumentation code) 

To run the test you will have to have a running emulator or connected device

  * `mvn tests` or `mvn install` to build and run the tests

## Style Guide 

RoboGuice follows some fairly established java style conventions, and some that are less established. 

RoboGuice uses a checkstyle file that describes its style. Run `mvn checkstyle` to ensure your code and/or contributions follow our coding style.

## Help

For help with build refer to the documentation for the Maven Android Plugin and Maven itself and feel free to post to the mailing list.

## Virtual Infrastructure
Build Status: [![Build Status](https://travis-ci.org/roboguice/roboguice.png)](https://travis-ci.org/roboguice/roboguice)

We use github to host our revision control and our wiki.  Currently our bug tracking is on our old provider, Google Code.

We use oss.sonatype.org to host our maven repository.

Our official releases are available at http://repo1.maven.org/maven2/org/roboguice/roboguice/

Our developer SNAPSHOT releases are available at https://oss.sonatype.org/content/repositories/snapshots/org/roboguice/.  Snapshots are built and uploaded automatically by Travis for passing builds.

We use Travis-CI to provide our continuous integration server.

## Getting Started with IntelliJ
1.  File -> New Project...
1.  Import project from existing model (Maven)
1.  Import using [these settings](https://img.skitch.com/20110107-k8r63aid278g4ni6picx4aryi6.jpg)
1.  Import all three found projects (roboguice, astroboy, tests)