After following "Content Creation" Steps 1 & 2 [detailed here](https://github.com/eostermueller/load-test-in-a-box/wiki/Content-Creation) on your own workstation, you should have your own code running inside load-test-in-a-box and a click-to-fail link working and tested.

The following steps show how to distribute those changes so others can run them.

# Distribution Approach #1

1. Make sure the SUT is stopped (uncheck the "System Under Test" checkbox).  Also stop the uber jar (aka the agent).  
1. Most all content creation happens downstream from ```$HOME/.load-test-in-a-box/sutApp```.  Add everything downstream from ```sutApp``` into a new github repository.  Would be helpful to exclude ```sutApp/log``` and ```sutApp/target```.  Just to be clear, the folder ```sutApp``` must NOT be in the repo -- just its child files/folders.

    ```IMPORTANT NOTE:  Unfortunately, this repo won't build on its own because it has a dependency on com\github\eostermueller\workload\0.0.4\workload-0.0.4.jar which currently is only distributed in the uber jar, and it gets unpacked to $HOME/.load-test-in-a-box\repository\com\github\eostermueller\workload\0.0.4\workload-0.0.4.jar.  Someday, this should be made available on mvnrepository.com.```
1. Restart the uber jar with the parameters below.  WARNING:  this will delete all files downstream from ```$HOME/.load-test-in-a-box/sutApp``` and replace them with the contents of the specified github repo. And yes, the retrieval of this github repository abandons the [No Friction Distribution policy](https://github.com/eostermueller/load-test-in-a-box/wiki/No-Friction-Distribution).

    ```java -Dcom.github.eostermueller.snail4j.sutGitCloneUrl=<my github url> -Dcom.github.eostermueller.snail4j.delete.sut=true -jar load-test-in-a-box_agent-0.0.4.jar```
# Distribution Approach #2 -- A Bit Hacky
If you do not like the above github.com repo approach, perhaps because you don't want to violate the No Friction Policy, you could instead 

1. Zip your version of ```$HOME/.load-test-in-a-box/sutApp``` and name the zip file  'sutApp.zip'.  As mentioned above, the folder ```sutApp``` must not be in the zip -- just that folder's child files & folders.
1. Update the uber jar by surgically overwriting the default zip ```BOOT-INF/classes/sutApp.zip``` with the one made above.
1. Rename the Uber jar file so people know it's yours and not ours.
1. Keep in mind that the -D parameter ```com.github.eostermueller.snail4j.delete.sut=true``` mentioned above does the following:
    1. At uber jar startup time...
    1. It will delete the ```$HOME/.load-test-in-a-box/sutApp``` folder
    1. and the main installation process that runs with each uber jar startup will unpack sutApp.zip inside the Uber jar to ```$HOME/.load-test-in-a-box/sutApp```.

# Advanced SUT Configuration

### Add SUT Dependent Jars
Want to distribute your own code that depends on jar files not already in load-test-in-a-box?
1. Place your dependencies in the ```<dependencies>``` section of the pom.xml in the repository created above.
1. Switch from "offline" mode to "online" mode.

    In $HOME/.load-test-in-a-box/load-test-in-a-box.json change the following to true.

    ```  "mavenOnline" : false,```

    IMPORTANT NOTE:  Enabling maven to download jars like this abandons the [No Friction Distribution policy](https://github.com/eostermueller/load-test-in-a-box/wiki/No-Friction-Distribution).
1. The next time you check the checkbox to launch the SUT, maven will download the newly-added dependent .jar files to ```.load-test-in-a-box/repository``` (load-test-in-a-box's local maven repo).

### Bigger Changes

If you want to make/distribute changes not detailed above, [use these instructions](https://github.com/eostermueller/load-test-in-a-box/wiki/Build) to build uber jar from scratch.  

#### Launching Additional Process
For example, let's say you want to launch additional backend systems, say a [Kafka](https://kafka.apache.org/) or ActiveMQ server.  You would update the [processManager](https://github.com/eostermueller/load-test-in-a-box/tree/master/processManager) to launch Kafka or ActiveMQ processes.  

#### Avoiding TCP Port Conflicts

Of course your code could hard-code the host/port in connection strings to these processes. But what if end users have tcp port conflicts? 

To change the default tcp port (9867) for the uber jar, just launch ```java -Dserver.port=8888 -jar myJar.jar```.   For all other ports mentioned on the [architecture diagram](https://github.com/eostermueller/load-test-in-a-box#architecture), parameters in ```$HOME/.load-test-in-a-box/load-test-in-a-box.json``` configure the ports in case of conflicts.  

The SUT's [AppContext](https://github.com/eostermueller/load-test-in-a-box_sut_sample/blob/master/src/main/java/com/github/eostermueller/tjp2/AppContext.java) assembles connection strings using the ports configured in load-test-in-a-box.json.  In the future, this 'dynamic connection string' approach might be enhanced to enable the user to select which machine a particular component runs on, which would be fantastic for comparing performance between two processes that are co-located on a single machine to the same processes deployed across longer/slower network segments.
