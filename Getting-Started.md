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
    <version>0.1.2</version>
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
  compile "com.github.antag99.retinazer:retinazer:0.1.2"
}
```
Nightly builds can be obtained via `https://jitpack.io/` using `-SNAPSHOT` as
version.