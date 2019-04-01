Boost is an end-to-end packaging and dependency management plugin for Jakarta EE applications. To use Boost in your project, define the plugin and add the appropriate BOM and Booster dependencies to manage various Jakarta EE features. 

## Defining the plugin

### Maven

Add the following to the `<plugins>` section of your project's pom.xml:
```xml
  <plugin>
        <groupId>io.openliberty.boost</groupId>
        <artifactId>boost-maven-plugin</artifactId>
        <version>0.1.2</version>
        <executions>
          <execution>
                <phase>package</phase>
                <goals>
                      <goal>package</goal>
                </goals>
          </execution>
       </executions>
  </plugin>
```

### Gradle

Add the following to your build.gradle file:

```groovy
buildscript {
    dependencies {
        classpath 'io.openliberty.boost:boost-gradle-plugin:0.1.2-SNAPSHOT'
    }
}
```

## Execution goals

* Package - packages your project into an executable jar file

## Boost BOMs

The Boost BOM defines which version of Jakarta EE is required. This will influence which EE features are loaded as compile and runtime dependencies. 

### EE7-BOM

Defining the EE7 BOM ensures that all EE features comply with the EE7 specification.

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>io.openliberty.boosters</groupId>
            <artifactId>ee7-bom</artifactId>
            <version>0.1.3-SNAPSHOT</version>
	    <scope>import</scope>
	    <type>pom</type>
	 </dependency>
    </dependencies>
</dependencyManagement>
```

### EE8-BOM

Defining the EE8 BOM ensures that all EE features comply with the EE8 specification.

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>io.openliberty.boosters</groupId>
            <artifactId>ee8-bom</artifactId>
            <version>0.1.3-SNAPSHOT</version>
	    <scope>import</scope>
	    <type>pom</type>
	 </dependency>
    </dependencies>
</dependencyManagement>
```

## Boosters

Boost provides a set of dependencies called boosters for various Jakarta EE features. These Boosters will automatically pull in the appropriate compile and runtime dependencies needed for that EE feature. Depending on which BOM is defined, Boost will choose the appropriate versions for each EE feature.

### JAX-RS

```xml
<dependency>
    <groupId>io.openliberty.boosters</groupId>
    <artifactId>jaxrs</artifactId>
</dependency>
```

### JDBC

The JDBC Booster defaults to using a Derby database. A user can also explicitly define Apache Derby, MySQL, or IBM DB2 as a dependency and that database will be used instead. 

```xml
<dependency>
    <groupId>io.openliberty.boosters</groupId>
    <artifactId>jdbc</artifactId>
</dependency>
```

## Boost Properties

| Property | Description | Default value |
| ---------| ----------- | ------------- |
| boost.http.port | Sets the port for the application | Liberty: 9080 |
| boost.http.securePort | Sets the secure port for the application | Liberty: 9443 |
| boost.http.host | Sets the host for the application | Liberty: * |
| boost.db.databaseName | Defines the name of the database to use for this application | Derby: DerbyDB <br>Other: --|
| boost.db.portNumber | Defines the port number of the database instance | DB2: 50000 <br>Other: -- |
| boost.db.serverName | Defines the IP address or hostname of the database instance | DB2: localhost <br>Other: --|
| boost.db.user | Defines the user name of the database instance | -- |
| boost.db.password | Defines the password of the database instance| -- |
