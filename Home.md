Welcome to the snail4j wiki!

# Prerequisites

* java 8+
* maven
* npm
* ng
`pushd snail4j/src/main/web`
`npm install -g @angular/cli`


# Build

## Build Commands
To run both Angular and Spring Boot builds:

`mvn clean install`

To run just Angular build:

`cd snail4j/frontend/src/main/web`

`ng serve --open --port 8090`

To run just the Spring Boot build:

`cd snail4j/backend`
`mvn clean install`

To launch:

`cd snail4j/backend/target`

`java -jar backend-0.0.1-SNAPSHOT.jar`

## Quick Builds
Run the uber jar as shown above.
it will create user.home/.snail4j/snail4j.json
Set the following two parameters and kill/restart:
```
   "mavenOnline" : true,
   "snail4jMavenRepo" : false,
```

