snail4j aims for a no-friction distribution to quickly reach the largest audience.
So when contributing code to snail4j, keep these things in mind:

* pure-java, to avoid installation hassles.  snail4j must not use [jni](https://docs.oracle.com/javase/8/docs/technotes/guides/jni/), [jna](https://github.com/java-native-access/jna), etc...

* after the snail4j uber jar is downloaded onto a machine that meets the [[hardware requirements|Snail4j Quickstart]]:

  * snail4j will install and run within < 5 minutes.

  * running snail4j requires no internet access -- great for sharing on a usb thumb drive in classroom setting.  This means that all Maven dependencies must be pre-packaged in the snail4j uber jar.  **For a developer contributing code to snail4j:** 
 During a full build, [this build script](https://github.com/eostermueller/snail4j/blob/master/build/packageMavenRepo.sh) zips your default dev Maven repo into src/main/resources/repository.zip, which gets included in the snail4j uber jar, and is unzipped to C:\Users\MyUser\.snail4j\repository during spring boot startup.