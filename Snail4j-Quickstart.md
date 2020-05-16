Once you've got the prerequisites and Snail4j uber jar is downloaded, the install will take less than 5 minutes. 
# Prerequisites

* Hardware requirements:
  * 12g RAM
  * At least 4 CPU cores, or 2 hyper-threaded cores.
* MS-Windows, support coming soon for Mac/Linux
* Full Java JDK -- a JRE will not suffice.  1.8 or greater.  The java executable must be in the system path.
* 1.5g of available disk space.  Snail4j will install its own 1m record database, load generator, monitoring infrastructure, maven, etc... into c:\Users\MyUser\.snail4j.

# Download and Run

1. Download [snail4j_ALPHA.0.0.2.zip](https://github.com/eostermueller/snail4j/releases/download/ALPHA.0.0.2/snail4j_ALPHA.0.0.2.zip)

1. Rename downloaded file, changing .zip to .jar

1. java -jar snail4j-ALPHA.0.0.2.jar

1. Navigate to http://localhost:8675

1. Start the SUT and load generator (both check boxes).

1. Chose which code to apply load to. "Step 2: Choose Workload"

1. Open a separate browser tab to http://localhost:12675 to view performance metrics.
