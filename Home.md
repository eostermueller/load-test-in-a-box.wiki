Welcome to the snail4j wiki!




# Prerequisites

* java 8+
* maven
* npm
* ng
`pushd snail4j/src/main/web`
`npm install -g @angular/cli`


# Build
## Build Prerequisites
* npm/node
* [Maven](http://maven.apache.org/)
* java 8 or higher
* git
* To build on windows, install [msys2](https://www.msys2.org/) -- this is because the build scripts are in bash. (got time to port these scripts to apache ANT? [link](https://github.com/eostermueller/snail4j/issues/23) )
## Full Build (takes 30-ish minutes)
Why does this take 30-ish minutes? Building a 700mb db and downloading large packages like jmeter and glowroot.
```
git clone https://github.com/eostermueller/snail4j
cd snail4j/build
chmod +x *.sh
./cleanAndBuild.sh
```

That said, I normally put the build in the background and direct output to a file like this:
```
./cleanAndBuild.sh 1> build.log 2>&1 &
```

## Quick Builds
Run the uber jar as shown above.
it will create user.home/.snail4j/snail4j.json
Set the following two parameters and kill/restart:
```
   "mavenOnline" : true,
   "snail4jMavenRepo" : false,
```

