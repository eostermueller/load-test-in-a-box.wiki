Welcome to the snail4j wiki!

# Running Snail4j
[Download](https://github.com/eostermueller/snail4j/releases) the snail4j Spring Boot uber jar file.
Run "java -jar snail4j.jar" and browse to http://localhost:8675

If you want to build your own uber jar, keep reading :-)

# Prerequisites to Build Snail4j

* [git ](https://git-scm.com/downloads) / git must be in the path
* java 8+ / java must be in the path
* [Maven](http://maven.apache.org/) / mvn must be in the path
* [node](https://nodejs.org) / npm and node must be in the path
* Angular 9 / ng must be in the path  (not sure if this is req'd: `npm install -g @angular/cli` )
* To build on windows, install [msys2](https://www.msys2.org/) -- this is because the build scripts are in bash. (got time to port these scripts to apache ANT? [link](https://github.com/eostermueller/snail4j/issues/23) )

# Build

## Full Build (takes 30-ish minutes)
Why does this take 30-ish minutes? Building a 700mb db and downloading large packages like jmeter, glowroot, others.
Once a full build is done, simpleBuild.sh takes about 1-2 minutes to run -- it builds the angular UI and the Snail4j java agent.
```
git clone https://github.com/eostermueller/snail4j
cd snail4j/build
chmod +x *.sh
./cleanAndBuild.sh
```
The above instructions just produced a EBADPLATFORM error and I got around it by doing two things:
* use this [workaround](https://github.com/eostermueller/snail4j/issues/12#issuecomment-557909687)
* ...and then proceeded with the Quick Build instructions below.

## Quick Build
Once the full build is done, all Java and Angular changes in snail4j folder can be built like this:
```
cd snail4j
mvn clean install
```
...and the output is the Spring Boot uber jar file in snail4j/backend/target/
 
# Angular with Live Reload
If you're running all of snail4j from the uber jar, you have to re-run the entire build to see even trivial UI changes.
ugh I can't stand waiting that long.
This approach shows you how to run snail4j in development and git your UI code to refresh immediately when you make even trivial changes.
Technique stolen from [here](https://stackoverflow.com/a/51750684/2377579).  For details, see ./frontend/src/main/web/proxy.conf.json.


Step 1: Start the backend spring boot on port 8679:
```
cd snail4j\build
java -jar ..\backend\target\backend-0.0.2-SNAPSHOT.jar
```

Step 2: Start the Angular UI in "--liveReload" mode.  Live changes to the angular project will be automatically rendered.
```
cd snail4j/frontend/src/main/web
npm start
```
... and this will open the browser to localhost:4200



```
http://localhost:4200
```