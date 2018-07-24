There are multiple ways a Maven build can break.

## Dependency Resolution
Builds failing by failing to resolve dependencies.
## Test Execution Failed
* Unit - Build failing when unit tests are failing
* Integration - Build failing when integration tests are failing
## Compilation Failed
* Production - Failure occurs due to compilation issues in production code
* Test - Failure occurs due to compilation issues in test code
## Goal Failed
* Pre-processing
* Static-Analysis
* Dynamic-Analysis
* Validation
* Packaging
* Documentation
* Release Preparation
* Deployment - Remote
* Deployment - Local
* Support
* Ant inside Maven - Build failing when executing `maven-antrun-plugin`
* Run system/Java program - Build failing when executing `exec-maven-plugin`
* Run Jetty server - Build failing when executing `jetty-console-maven-plugin`
* Manage Ruby Gems - Build failing when executing `gem-maven-plugin`
* Polyglot for Maven - Build failing when executing `tesla-polyglot-maven-plugin`
## Broken Outside Maven
* No Log available - Build was canceled before it started executing.
* Failed Before Maven - Failure occurs due to some other reason beyond Maven and appears before the build reaches any Maven commands.
* Failed After Maven - Failure occurs due to some other reason beyond Maven and appears in the log after the Maven build successfully completes.
* Travis Aborted
* Travis Cancelled - Build was stopped by a user action