# Running integration tests

They can take minutes to run, so are disabled by default.

### Basic execution:
> mvn install

### To run with all integration tests:
> mvn install -Pit

### To run only some integration tests (e.g. one module):
> mvn install -Pit -Dinvoker.test=test-jaxrs*

# Eclipse

When importing the code into Eclipse, do it in two steps:

1.  Import the top-level project
> Import -> Maven (Existing Maven Projects)
>> "Root Directory" => repo home (_project.basedir_)

2.  Import the parent of the individual integration test projects
> Import -> Maven (Existing Maven Projects)
>> "Root Directory" => IT parent module home (_project.basedir_**/src/it**)