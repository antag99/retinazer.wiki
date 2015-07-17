First of all, you'll want to get the latest retinazer artifacts into your project. The preferred way of doing this is using a build system like Maven or Gradle, but it is also possible to download JARs directly from the [Maven repository](https://github.com/antag99/retinazer/tree/gh-pages/maven/com/github/antag99/retinazer).

## Maven

##### Repository
```maven
<repositories>
    <repository>
        <id>retinazer</id>
        <url>https://antag99.github.io/retinazer/maven</url>
    </repository>
</repositories>
```

##### Dependency
```maven
<dependencies>
    <dependency>
        <groupId>com.github.antag99.retinazer</groupId>
        <artifactId>retinazer</artifactId>
        <version>0.1.0-SNAPSHOT</version>
    </dependency>
</dependencies>
```

## Gradle

##### Repository
```gradle
repositories {
    maven {
        url "https://antag99.github.io/retinazer/maven"
    }
}
```

##### Dependency
```gradle
dependencies {
    compile "com.github.antag99.retinazer:retinazer:0.1.0-SNAPSHOT"
}
```
