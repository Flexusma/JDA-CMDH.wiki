# Setup Using Maven

Add this to your `<repositories>` block:
```xml
	<repositories>
		<repository>
		    <id>jitpack.io</id>
		    <url>https://jitpack.io</url>
		</repository>
	</repositories>
```

Add this to your `<dependencies>` block and replace version with the newest version number:

VERSION: [![](https://jitpack.io/v/Flexusma/JDA-CMDH.svg)](https://jitpack.io/#Flexusma/JDA-CMDH)

```xml
	<dependency>
	    <groupId>com.github.Flexusma</groupId>
	    <artifactId>JDA-CMDH</artifactId>
	    <version>VERSION</version>
	</dependency>
```


# Without A Dependency Manager
If you do not use a dependency manager, please download the latest versions of the following:

1. [JDA-CMDH](https://github.com/Flexusma/JDA-CMDH)
2. [JDA](https://github.com/DV8FromTheWorld/JDA)