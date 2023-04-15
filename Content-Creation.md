This page is for people who want to write/run/distribute their own code inside load-test-in-a-box and create "scenario-puzzles" or other markdown curriculum that end users and read/navigate.  In the markdown, you can create "Click-to-Fail" links that end users can use to launch your code.

# Step 1:  Add your own code and run it in load-test-in-a-box

[This link](Run-Your-Own-Sample-Code) shows how to author your own Java code and run it inside load-test-in-a-box with jmeter load generation and glowroot.org monitoring.

# Step 2:  Create your own Scenario-Puzzles

[These instructions help you](Create-Markdown-With-Click-to-Fail-Links) author your own quizzes or stories or other content with Click-to-Fail links that launch code that you've written.  load-test-in-a-box- comes with scenario-puzzles about teams struggling with performance that challenge end users to examine and understand the processing/performance characteristics of specific Java workloads (see Step 1).

# Step 3:  Distribute

Instructions on how using the load-test-in-a-box original uber jar file to download a github repository with your code.

After following Steps 1 & 2 above, on your own workstation, you should have you own code running inside load-test-in-a-box and a click-to-fail link working and tested.
1. Stop the SUT and the uber jar (aka the agent).  
1. Add everything downstream from ```$HOME/.load-test-in-a-box/sutApp``` into a new github repository.  Would be helpful to exclude ```sutApp/log``` and ```sutApp/target```.  Just to be clear, the folder ```sutApp``` must NOT be in the repo -- just its child files/folders.

    ```IMPORTANT NOTE:  Unfortunately, this repo won't build on its own, because it has a dependency on com\github\eostermueller\workload\0.0.4\workload-0.0.4.jar which currently is only distributed in the uber jar, and it gets unpacked to $HOME/.load-test-in-a-box\repository\com\github\eostermueller\workload\0.0.4\workload-0.0.4.jar.  Someday, this should be made available on mvnrepository.com.```
1. Restart the uber jar with the parameters below.  WARNING:  this will delete all files downstream from ```$HOME/.load-test-in-a-box/sutApp``` and replace them with the contents of the specified github repo. And yes, the retrieval of this github repository abandons the [No Friction Distribution policy](https://github.com/eostermueller/load-test-in-a-box/wiki/No-Friction-Distribution).

    ```java -Dcom.github.eostermueller.snail4j.sutGitCloneUrl=<my github url> -Dcom.github.eostermueller.snail4j.delete.sut=true -jar load-test-in-a-box_agent-0.0.4.jar```

# Advanced SUT Configuration

### Add SUT Dependent Jars
Want to distribute your own code that depends on jar files not already in load-test-in-a-box?
1. Place your dependencies in the ```<dependencies>``` section of the pom.xml in the repository created above.
1. Switch from "offline" mode to "online" mode.

    In $HOME/.load-test-in-a-box/load-test-in-a-box.json change the following to true.

    ```  "mavenOnline" : false,```

    IMPORTANT NOTE:  Enabling maven to download jars like this abandons the [No Friction Distribution policy](https://github.com/eostermueller/load-test-in-a-box/wiki/No-Friction-Distribution).

### Bigger Changes

If you want to make/distribute changes not detailed above, [use these instructions](https://github.com/eostermueller/load-test-in-a-box/wiki/Build) to build uber jar from scratch.  For example, you may want to launch additional backend systems, say a [Kafka](https://kafka.apache.org/) or ActiveMQ server.  Have a look at [processManager](https://github.com/eostermueller/load-test-in-a-box/tree/master/processManager) to launch Kafka or ActiveMQ processes.  Also consider adding methods to the SUT's ```AppContext``` to get connection strings to the new servers you're launching.  For example, AppContext dishes out connections to both H2 and Wiremock.


