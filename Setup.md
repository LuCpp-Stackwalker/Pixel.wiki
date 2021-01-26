## Setup

To use Pixel, you have to add it as dependency for your project. Currently, there is no release available since the Api is not finished! However if this changes and the wiki is not updated you can use something like this:

```
<dependencies>
	<dependency>
		<groupId>me.groot_23.pixel</groupId>
		<artifactId>pixel-api</artifactId>
		<version>CURRENT_VERSION</version>
	</dependency>
</dependencies>

<repositories>
	<repository>
		<id>github</id>
		<name>GitHub LuCpp-Stackwalker Apache Maven Packages</name>
		<url>https://maven.pkg.github.com/LuCpp-Stackwalker/Pixel</url>
	</repository>
</repositories>
```

**Note that a copy of PixelPlugin as well as one of [NBT-Api](https://www.spigotmc.org/resources/nbt-api.7939/) and Vault has to be present on the server or it will give you an error!**
