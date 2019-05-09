# Running integration tests

## From top level build
They can take minutes to run, so are disabled by default.

### Basic execution:
> mvn install

### To run with all integration tests:
> mvn install -Pit

### To run only some integration tests (e.g. one module):
> mvn install -Pit -Dinvoker.test=test-jaxrs*

### To run with integration tests on a preset runtime:

Use `runtime=ol` for `io.openliberty:openliberty runtime` or `runtime=wlp` for `com.ibm.websphere.appserver.runtime:wlp-javaee7`. Set the runtime version using the `runtimeVersion` property. For example, to test on Open Liberty 18.0.0.3, use:

> mvn install -Pit -DboostRuntime=ol -DruntimeVersion=18.0.0.2

### To run with integration tests on a specific runtime:

Set the `runtimeGroupId`, `runtimeArtifactId`, and `runtimeVersion` properties. For example, to test on Open Liberty 18.0.0.3, use:

> mvn install -Pit -DruntimeGroupId=io.openliberty -DruntimeArtifactId=openliberty-runtime -DruntimeVersion=18.0.0.3

### To run against a remote Docker engine: 
> export DOCKER_HOST=tcp://myhost.com:2375; mvn install -Pit ...

## From build project (cd target/it/test-xxxx)

### Run tests

> mvn install  -DboostRuntime=ol -Dboost.http.port=9000

## THE REST IS OUTDATED

### NOTE: 

You may need to substitute in pom.xml for `<version>@pom.version@</version>` eg : `<version>0.1.2</version>`

### Run tests

> mvn install  -DruntimeVersion=18.0.0.3 -DruntimeGroupId=io.openliberty -DruntimeArtifactId=openliberty-runtime -Ddockerizer=liberty

### Debug the IT itself

> mvn install  -Dmaven.failsafe.debug   -DruntimeVersion=18.0.0.3 -DruntimeGroupId=io.openliberty -DruntimeArtifactId=openliberty-runtime -Ddockerizer=liberty

### Debug one IT (here DockerBuildIT.java)

> mvn install  -Dmaven.failsafe.debug   -DruntimeVersion=18.0.0.3 -DruntimeGroupId=io.openliberty -DruntimeArtifactId=openliberty-runtime -Ddockerizer=liberty -Dit.test=DockerBuildIT

### Debug the Maven build, not just the IT execution (of the child IT project)

> mvnDebug install -DruntimeVersion=18.0.0.3 -DruntimeGroupId=io.openliberty -DruntimeArtifactId=openliberty-runtime -Ddockerizer=liberty






# Eclipse

When importing the code into Eclipse, do it in two steps:

1.  Import the top-level project
> Import -> Maven (Existing Maven Projects)
>> "Root Directory" => repo home (_project.basedir_)

2.  Import the parent of the individual integration test projects
> Import -> Maven (Existing Maven Projects)
>> "Root Directory" => IT parent module home (_project.basedir_**/src/it**)

# Troubleshooting

## ITs (and Boost package) runs slow on Windows 10

Windows Defender can greatly slow down the unzip of a Liberty runtime performed in the **package** goal, currently from about 10s -> 80s.

Solution:  Follow steps like [these](https://www.windowscentral.com/how-exclude-files-and-folders-windows-defender-antivirus-scans) to take a subdirectory and remove it from scanning. 
