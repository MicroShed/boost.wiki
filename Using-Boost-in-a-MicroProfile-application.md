Boost is an end-to-end packaging and dependency management plugin for Jakarta EE applications. To use Boost in your project, define the plugin and add the appropriate BOM and Booster dependencies to manage various MicroProfile features. 

## Defining the plugin

### Maven

Add the following to the `<plugins>` section of your project's pom.xml:
```xml
  <plugin>
        <groupId>org.microshed.boost</groupId>
        <artifactId>boost-maven-plugin</artifactId>
        <version>0.2.0</version>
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
        classpath 'boost:boost-gradle-plugin:0.2.0'
    }
}
```

## Execution goals

* Package - packages your project into an executable jar file

## Boost BOMs

The Boost BOMs define which version of Jakarta EE or MicroProfile is required. This will influence which features are loaded as compile and runtime dependencies. 

### EE7-BOM

Defining the EE7 BOM ensures that all EE features comply with the EE7 specification.

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.microshed.boost.boosters</groupId>
            <artifactId>ee7-bom</artifactId>
            <version>0.2.0</version>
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
            <groupId>org.microshed.boost.boosters</groupId>
            <artifactId>ee8-bom</artifactId>
            <version>0.2.0</version>
	    <scope>import</scope>
	    <type>pom</type>
	 </dependency>
    </dependencies>
</dependencyManagement>
```

### MP20-BOM

Defining the MP20 BOM ensures that all MicroProfile features comply with the 2.0 specification.

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.microshed.boost.boosters</groupId>
            <artifactId>mp20-bom</artifactId>
            <version>0.2.0</version>
	    <scope>import</scope>
	    <type>pom</type>
	 </dependency>
    </dependencies>
</dependencyManagement>
```
### MP21-BOM

Defining the MP21 BOM ensures that all MicroProfile features comply with the 2.1 specification.

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.microshed.boost.boosters</groupId>
            <artifactId>mp21-bom</artifactId>
            <version>0.2.0</version>
	    <scope>import</scope>
	    <type>pom</type>
	 </dependency>
    </dependencies>
</dependencyManagement>
```
### MP22-BOM

Defining the MP22 BOM ensures that all MicroProfile features comply with the 2.2 specification.

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.microshed.boost.boosters</groupId>
            <artifactId>mp22-bom</artifactId>
            <version>0.2.0</version>
	    <scope>import</scope>
	    <type>pom</type>
	 </dependency>
    </dependencies>
</dependencyManagement>
```
### MP30-BOM

Defining the MP30 BOM ensures that all MicroProfile features comply with the 3.0 specification.

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.microshed.boost.boosters</groupId>
            <artifactId>mp30-bom</artifactId>
            <version>0.2.0</version>
	    <scope>import</scope>
	    <type>pom</type>
	 </dependency>
    </dependencies>
</dependencyManagement>
```

## Boosters

Boost provides a set of dependencies called boosters for various Jakarta EE and MicroProfile features. These Boosters will automatically pull in the appropriate compile and runtime dependencies needed for that feature. Depending on which BOM is defined, Boost will choose the appropriate versions for each feature.

### JAX-RS

```xml
<dependency>
    <groupId>org.microshed.boost.boosters</groupId>
    <artifactId>jaxrs</artifactId>
</dependency>
```

### JDBC

The JDBC Booster defaults to using a Derby database. A user can also explicitly define Apache Derby, MySQL, or IBM DB2 as a dependency and that database will be used instead. 

```xml
<dependency>
    <groupId>org.microshed.boost.boosters</groupId>
    <artifactId>jdbc</artifactId>
</dependency>
```

### CDI

```xml
<dependency>
    <groupId>org.microshed.boost.boosters</groupId>
    <artifactId>cdi</artifactId>
</dependency>
```

### JPA

```xml
<dependency>
    <groupId>org.microshed.boost.boosters</groupId>
    <artifactId>jpa</artifactId>
</dependency>
```
### JSONB

```xml
<dependency>
    <groupId>org.microshed.boost.boosters</groupId>
    <artifactId>jsonB</artifactId>
</dependency>
```

### JSONP

```xml
<dependency>
    <groupId>org.microshed.boost.boosters</groupId>
    <artifactId>jsonp</artifactId>
</dependency>
```
### Bean Validation

```xml
<dependency>
    <groupId>org.microshed.boost.boosters</groupId>
    <artifactId>bean-validation</artifactId>
</dependency>
```

### MP Health

```xml
<dependency>
    <groupId>org.microshed.boost.boosters</groupId>
    <artifactId>mp-health</artifactId>
</dependency>
```

### MP Config

```xml
<dependency>
    <groupId>org.microshed.boost.boosters</groupId>
    <artifactId>mp-config</artifactId>
</dependency>
```

### MP Rest Client

```xml
<dependency>
    <groupId>org.microshed.boost.boosters</groupId>
    <artifactId>mp-rest-client</artifactId>
</dependency>
```
### MP Fault Tolerance

```xml
<dependency>
    <groupId>org.microshed.boost.boosters</groupId>
    <artifactId>mp-fault-tolerance</artifactId>
</dependency>
```
### MP Open API

```xml
<dependency>
    <groupId>org.microshed.boost.boosters</groupId>
    <artifactId>mp-openapi</artifactId>
</dependency>
```
### MP JWT

```xml
<dependency>
    <groupId>org.microshed.boost.boosters</groupId>
    <artifactId>mp-jwt</artifactId>
</dependency>
```
### MP Metrics

```xml
<dependency>
    <groupId>org.microshed.boost.boosters</groupId>
    <artifactId>mp-metrics</artifactId>
</dependency>
```
### MP Open Tracing

```xml
<dependency>
    <groupId>org.microshed.boost.boosters</groupId>
    <artifactId>mp-open-tracing</artifactId>
</dependency>
```
## Runtimes

Boost provides a set of runtimes that can be used to run your application. To use Boost, you must define one of the supported runtime dependencies. 

### Open Liberty

```xml
<dependency>
    <groupId>org.microshed.boost.runtimes</groupId>
    <artifactId>openliberty</artifactId>
</dependency>
```

### TomEE

```xml
<dependency>
    <groupId>org.microshed.boost.runtimes</groupId>
    <artifactId>tomee</artifactId>
</dependency>
```


## Properties

For a list of supported properties, see the wiki page [Supported Boost Properties](https://github.com/OpenLiberty/boost/wiki/Supported-Boost-Properties)