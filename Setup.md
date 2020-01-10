# Setup Using Maven

Add this to your `<repositories>` block:
```xml
        <repository>
            <id>github</id>
            <name>GitHub OWNER Apache Maven Packages</name>
            <url>https://maven.pkg.github.com/flexusma/JDA-CMDH</url>
        </repository>
```

Add this to your `<dependencies>` block:

```xml
<dependency>
  <groupId>com.github.flexusma</groupId>
  <artifactId>JDA-CMDH</artifactId>
  <version>1.0.1</version>
</dependency>
```


# Without A Dependency Manager
If you do not use a dependency manager, please download the latest versions of the following:

1. [JDA-CMDH](https://github.com/Flexusma/JDA-CMDH)
2. [JDA](https://github.com/DV8FromTheWorld/JDA)