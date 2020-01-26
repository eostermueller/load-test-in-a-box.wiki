# Build

1. Prerequisites:  Java jdk 1.9+, [Maven (tested with 3.6.3)](http://maven.apache.org/)
1. Clone or download this repo:  https://github.com/eostermueller/havoc2.git
1. Follow instructions in [this file](https://github.com/eostermueller/havoc2/blob/master/setenv_package.sh).  Inside the copy of this file on your desktop, don't forget to set all the variables in the file to the corresponding locations on your machine.  There are a few downloads and a "make database" step here -- this might take you 30 minutes.
1. run packagingMagic.sh
1. "mvn clean install" .  Keep in mind you might encounter [this defect](https://github.com/eostermueller/havoc2/issues/12).

# Advanced Build Instructions
`mvn clean install`

To run just Angular build:

`cd snail4j/frontend/src/main/web`

`ng serve --open --port 8090`

To run just the Spring Boot build:

`cd snail4j/backend`
`mvn clean install`



# Operating System Specific JUnit Tests

Java's [WORA support](https://en.wikipedia.org/wiki/Write_once,_run_anywhere) is unparalleled.  So much works on so many OS's.  But snail4j's heavy process management (launching multiple SUT processes to be load tested) and special install/packaging (a maven.zip and other files are unzipped into the user's home directory at java -jar startup) requires a bit of os-specific treatment.

So when your unit test and/or your code behaves differently on different platforms (like with file and/or process management) , write tests for all supported platforms:  Windows, Mac, and Linux.  Use the following techniques:

### Write one test for each platform, Windows, Mac, Linux.

Use JUnit 5's [@EnabledOnOs](https://junit.org/junit5/docs/current/api/org/junit/jupiter/api/condition/EnabledOnOs.html) to write a separate unit test for each support supported platform (three separate tests).  Better yet, many tests work fine on both Mac and Linux, but require a separate test for MS-Win (two separate tests).  
Example:

```
        @Test
        @EnabledOnOs({OS.LINUX, OS.MAC})
        public void canCreatePathsBasedOnInstallationHome_unixStyle() {		
        	Path tjpHome = Paths.get(unix_ABS_PATH_TO_TJP);
        	Path javaHome = Paths.get(this.unix_JAVA_HOME);
```


Here are a few examples:  [link](https://github.com/eostermueller/havoc2/blob/57573a01e46f99c20a46041d18d7796d3271bf27/backend/src/test/java/com/github/eostermueller/snail4j/launcher/agent/TestTheTestConfiguration.java#L186)

[link](https://github.com/eostermueller/havoc2/blob/57573a01e46f99c20a46041d18d7796d3271bf27/backend/src/test/java/com/github/eostermueller/snail4j/launcher/agent/TestTheTestConfiguration.java#L47)

### Write one test that supports multiple platforms.
Using the following API to determine which platform is currently executing.

For example, [this unit test](https://github.com/eostermueller/havoc2/blob/57573a01e46f99c20a46041d18d7796d3271bf27/backend/src/test/java/com/github/eostermueller/snail4j/launcher/agent/ConfigLookupTest.java#L71-L74) assumes Unix, but makes some changes if MS-Win.
```
        import com.github.eostermueller.snail4j.OS;
        ...
        if (OS.getOs().getOsFamily()==OS.OsFamily.Windows) {
    		myExpectedJavaHome = myExpectedJavaHome.replace("\\", "/");
    		myExpectedJavaHome = "/" + myExpectedJavaHome;
    	}
```