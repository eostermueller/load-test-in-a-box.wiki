# Problem #1: java executable is from a JRE instead of a JDK
```
########################################
########################################
####
#### Start of Snail4j Install
####
####
#### INFO:  Sure looks like you launched a JRE.  Snail4j requires a JDK.  Path to JRE that was used::
####                    C:\java\jre8\bin
#### INFO:  Attempting to use JAVA_HOME value to locate Java Compiler executable.
####                     JAVA_HOME=C:\java\java-1.8.0-openjdk-1.8.0.252-2.b09.ojdkbuild.windows.x86_64\java-1.8.0-openjdk-1.8.0.252-2.b09.ojdkbuild.windows.x86_64
#### ERROR: Mismatched JAVA_HOME error.  The java executable and JAVA_HOME environment variable are from different java installations.
JAVA_HOME=C:\java\java-1.8.0-openjdk-1.8.0.252-2.b09.ojdkbuild.windows.x86_64\java-1.8.0-openjdk-1.8.0.252-2.b09.ojdkbuild.windows.x86_64
Current Java=C:\java\jre8\bin
#### INFO:  Number if install issues: 1
####
####
#### Snail4j Install Failed
####
####
########################################
########################################
 _______    ___       __   __
|   ____|  /   \     |  | |  |
|  |__    /  ^  \    |  | |  |
|   __|  /  /_\  \   |  | |  |
|  |    /  _____  \  |  | |  `----.
|__|   /__/     \__\ |__| |_______|
```

# Problem #2: Snail4j is already started
```
***************************
APPLICATION FAILED TO START
***************************

Description:

Web server failed to start. Port 8675 was already in use.

Action:

Identify and stop the process that's listening on port 8675 or configure this application to listen on another port.

```
## FIX:
Either navigate to http://localhost:8675/ to use the snail4j that's already running.
Or, type "jcmd" from the prompt to get a list of running java process IDs (pids) and then kill the snail4j pid and restart.
To kill the process use 'taskkill /PID <myPid>' (Windows) or 'kill <myPid>' on linux and mac.

# Problem #3
```
 java.lang.ClassFormatError: Incompatible magic value 1937075759 in class file sun/reflect/Reflection
```
On a mac, JAVA_HOME and java executable are different versions.
## FIX:

[Use these instructions](https://stackoverflow.com/questions/21964709/how-to-set-or-change-the-default-java-jdk-version-on-os-x/24657630#24657630) to point JAVA_HOME to the java executable you want to run.