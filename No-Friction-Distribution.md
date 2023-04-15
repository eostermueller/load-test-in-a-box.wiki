load-test-in-a-box aims for quick-and-easy, ‘no-friction’ distribution to quickly reach the largest audience.
Dump a 1.8+ jdk and the [load-test-in-a-box uber jar file](https://github.com/eostermueller/load-test-in-a-box/releases) on a thumb drive and you're good to go -- no further downloads required. 

* Besides a 1.8 or greater JDK, there is just one file to download: the load-test-in-a-box uber jar.  Just "java -jar" to launch, and then you can use the load-test-in-a-box UI at http://localhost:8675 to orchestrate/run load tests.  
* load-test-in-a-box is pure-java, to avoid installation hassles.  load-test-in-a-box must not use [jni](https://docs.oracle.com/javase/8/docs/technotes/guides/jni/), [jna](https://github.com/java-native-access/jna), etc...
  All foundational performance concerns can be demonstrated without these.
* after the uber jar is downloaded onto a machine:
  * will install and run within < 5 minutes.

  * running load-test-in-a-box requires no internet access -- great for sharing on a usb thumb drive in classroom setting, or a conference hall with spotty wireless.  

# 'No Friction' and Code Contributions
When contributing code to load-test-in-a-box, here is what "No Friction" means for you:
* pr's that use jni/jna will not be accepted.
* All Maven dependencies (and other ones too :-) ), except for a 1.8 jdk or greater, must be pre-packaged in the load-test-in-a-box uber jar.  During a full build ([[doc here|build]]), [this build script](https://github.com/eostermueller/load-test-in-a-box/blob/master/build/packageMavenRepo.sh) zips your default dev Maven repo into src/main/resources/repository.zip, which gets included in the load-test-in-a-box uber jar, and is unzipped to $HOME\.load-test-in-a-box\repository or %USERPROFILE%\.load-test-in-a-box\repository during spring boot startup.

See the [Build](https://github.com/eostermueller/load-test-in-a-box/wiki/Build) page for more details.

# Exceptions
Documentation for any features that violate this policy will specifically mention the violation.
