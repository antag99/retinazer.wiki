First of all, you'll need to get retinazer on your classpath.
Snapshot artifacts are available from [JitPack.io](https://jitpack.io).
No release is available yet.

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
