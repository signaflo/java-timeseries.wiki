## Using

Binaries and dependency information is available at [Maven Central](http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22com.github.signaflo%22)

To add as a dependency using Maven:
```XML
<dependency>
    <groupId>com.github.signaflo</groupId>
    <artifactId>timeseries</artifactId>
    <version>0.4</version>
</dependency>
```

For Gradle:
```Groovy
compile 'com.github.signaflo:timeseries:0.4'
```

## Building

To build from source:

```Shell
$ git clone git@github.com:signaflo/java-timeseries.git
$ cd java-timeseries
$ ./gradlew clean build
```

Make sure Gradle is set to use JDK version 1.8 or above.

```Shell
$ export JAVA_HOME=/path/to/jdk/1.8+
```

If the streaming branch is checked out, then the JDK must be 9.0 or above.