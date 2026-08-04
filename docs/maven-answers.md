# Maven Lifecycle Answers

## B2.1 List the Maven lifecycle phases that run automatically when you execute `mvn package` (in order).
- validate
- compile
- test
- package

## B2.2 What is the difference between mvn install and mvn package?

mvn package compiles the code, runs tests, and creates the JAR file. Whereas mvn install does all of what mvn package do and also installs the built artifact into the local Maven repository so other local projects can use it.

## B2.3 Why should a testing library like JUnit use test scope rather than the default compile scope?

Because JUnit is only needed for writing and running tests. So, by using test scope we ensure to keeps it out of the final application, this will also remove unecessary dependencies in the real production build.
