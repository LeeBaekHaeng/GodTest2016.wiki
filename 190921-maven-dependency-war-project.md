190921 maven dependency war project

1. /god.test19-com380/pom.xml 부모

```xml
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-war-plugin</artifactId>
				<version>3.2.3</version>
				<configuration>
					<attachClasses>true</attachClasses>
				</configuration>
			</plugin>

		</plugins>
	</build>
```

mvn clean install

----------

2. /god.test19-com380-war/pom.xml 자식
```xml
		<dependency>
			<groupId>god</groupId>
			<artifactId>test19-com380</artifactId>
			<version>1.0.0</version>
			<classifier>classes</classifier>
		</dependency>

	</dependencies>
```

----------

3. /god.test19-com380-war/pom.xml 자식
```xml
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-war-plugin</artifactId>
				<version>3.2.3</version>
				<configuration>
					<attachClasses>true</attachClasses>
				</configuration>
			</plugin>

		</plugins>
	</build>
```

mvn clean install

----------

4. /god.test19-com380/pom.xml 부모
```xml
		<dependency>
			<groupId>god</groupId>
			<artifactId>test19-com380-war</artifactId>
			<version>1.0.0</version>
			<type>war</type>
		</dependency>

	</dependencies>
```
