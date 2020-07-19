Once you've got the prerequisites and Snail4j uber jar is downloaded, the install will take less than 5 minutes. 
# Prerequisites

* The JAVA_HOME env variable must be set ( [doc](https://github.com/eostermueller/snail4j/wiki/JDK-Setup) )
* Hardware requirements:
  * 8g RAM
  * At least 4 CPU cores, or 2 hyper-threaded cores.
* MS-Windows or Mac. Linux probably works, but need people to test it.
* Full Java JDK -- a JRE will not suffice.  1.8 or greater.
* 1.5g of available disk space.  Snail4j will install its own 1m record database, load generator, monitoring infrastructure, maven, etc... into this folder: c:\Users\MyUser\\.snail4j

# Download and Run
[This youtube video](https://www.youtube.com/watch?v=poIGApaZ38c) shows how to launch (and shutdown) a snail4j load test.

1. Download [snail4j-ALPHA-0.0.7.zip](https://github.com/eostermueller/snail4j/releases/download/ALPHA.0.0.7/snail4j-ALPHA-0.0.7.zip)

1. Run 'java -jar snail4j-ALPHA.0.0.7.zip' .... and wait for this message:

    ```
         _______. __    __    ______   ______  _______     _______.     _______.
        /       ||  |  |  |  /      | /      ||   ____|   /       |    /       |
       |   (----`|  |  |  | |  ,----'|  ,----'|  |__     |   (----`   |   (----`
        \   \    |  |  |  | |  |     |  |     |   __|     \   \        \   \
    .----)   |   |  `--'  | |  `----.|  `----.|  |____.----)   |   .----)   |
    |_______/     \______/   \______| \______||_______|_______/    |_______/
    ```
1. Navigate to http://localhost:8675

1. Start the SUT and load generator (both check boxes).

1. Chose which code to apply load to. "Step 2: Choose Workload"

1. Open a separate browser tab to http://localhost:12675 to view performance metrics.

1. [This wiki page](Startup-Troubleshooting) will help troubleshoot startup problems.
