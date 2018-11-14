## Running integration tests


Scenarios

* Run a single test

    `./gradlew build -Druntime=wlp -DruntimeVersion=18.0.0.3 --stacktrace --info  -Dtest.single=DockerBuildDockerizerClasspath20Test`

* Run a single test in debug mode

    `./gradlew build -Druntime=wlp -DruntimeVersion=18.0.0.3 --stacktrace --info -Dtest.single=DockerBuildDockerizerClasspath20Test -Dtest.debug`

* Run all tests in debug mode

    `./gradlew build -Druntime=wlp -DruntimeVersion=18.0.0.3 --stacktrace --info -Dtest.debug`

* Force rerun of tests (that already succeeded)

    `./gradlew cleanTest build`