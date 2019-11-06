Welcome to the snail4j wiki!

# Prerequisites

* java 8+
* maven
* npm
* ng


# Build

## Quick Builds

```
   "mavenOnline" : true,
   "snail4jMavenRepo" : false,
```

## Build Commands
To run both Angular and Spring Boot builds:

`mvn clean package`

To run just Angular build:

`cd snail4j/frontend/src/main/web`

`ng serve --open --port 8090`

To run just the Spring Boot build:

`cd snail4j/backend`
`mvn clean package`

To launch:

`cd snail4j/backend/target`

`java -jar backend-0.0.1-SNAPSHOT.jar`

