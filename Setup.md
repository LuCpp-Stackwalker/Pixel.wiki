## Setup

To use MinG, you have to add it as dependency for your project. For Maven use:

```
<dependencies>
	<dependency>
		<groupId>me.groot_23.ming</groupId>
		<artifactId>ming-api</artifactId>
		<version>0.1.1-SNAPSHOT</version>
	</dependency>
</dependencies>

<repositories>
	<repository>
		<id>github</id>
		<name>GitHub LuCpp-Stackwalker Apache Maven Packages</name>
		<url>https://maven.pkg.github.com/LuCpp-Stackwalker/MinG</url>
	</repository>
</repositories>
```

**Note that a copy of MinG as well as one of [NBT-Api](https://www.spigotmc.org/resources/nbt-api.7939/) has to be present on the server or it will give you an error!**

If you don't want that the users of your plugin have to install all of these you can use the **Shade-Plugin** and **relocate** the packages:

```
<build>
	<plugins>
		<plugin>
			<groupId>org.apache.maven.plugins</groupId>
			<artifactId>maven-shade-plugin</artifactId>
			<version>3.2.1</version>
			<executions>
				<execution>
					<id>shade</id>
					<phase>package</phase>
					<goals>
						<goal>shade</goal>
					</goals>
				</execution>
			</executions>
			<configuration>
				<relocations>
					<relocation>
						<pattern>de.tr7zw.changeme.nbtapi</pattern>
						<shadedPattern>YOUR_BASE_PACKAGE.libs.de.tr7zw.changeme.nbtapi</shadedPattern>
					</relocation>
					<relocation>
						<pattern>me.groot_23.ming</pattern>
						<shadedPattern>YOUR_BASE_PACKAGE.libs.mingapi</shadedPattern>
					</relocation>
				</relocations>
			</configuration>
		</plugin>
	</plugins>
</build>
```