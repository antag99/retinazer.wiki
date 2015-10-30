Retinazer can be obtained via [bintray](https://bintray.com/antag99/maven/retinazer/view).

## Maven
```xml
<repositories>
  <repository>
    <snapshots>
      <enabled>false</enabled>
    </snapshots>
    <id>bintray-antag99-maven</id>
    <name>bintray</name>
    <url>http://dl.bintray.com/antag99/maven</url>
  </repository>
</repositories>

<dependencies>
  <dependency>
    <groupId>com.github.antag99.retinazer</groupId>
    <artifactId>retinazer</artifactId>
    <version>0.2.0</version>
  </dependency>
</dependencies>
```

## Gradle
```groovy
repositories {
  maven {
    name "bintray-antag99-maven"
    url "http://dl.bintray.com/antag99/maven"
  }
}

dependencies {
  compile "com.github.antag99.retinazer:retinazer:0.2.0"
}
```
Snapshot builds can be obtained via `https://jitpack.io/` using `-SNAPSHOT` as
version.