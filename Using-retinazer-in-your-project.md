First of all, you'll want to get the latest retinazer artifacts into your project. Here is a guide to do that in either Maven or Gradle.

## Maven

##### Repository
```maven
<repositories>
    <repository>
        <id>jitpack</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

##### Dependency
```maven
<dependencies>
    <dependency>
        <groupId>com.github.antag99.retinazer</groupId>
        <artifactId>retinazer</artifactId>
        <version>-SNAPSHOT</version>
    </dependency>
</dependencies>
```

## Gradle

##### Repository
```gradle
repositories {
    maven {
        url "https://jitpack.io"
    }
}
```

##### Dependency
```gradle
dependencies {
    compile "com.github.antag99.retinazer:retinazer:-SNAPSHOT"
}
```
