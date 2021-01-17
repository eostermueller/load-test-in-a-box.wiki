This page shows you how to download and run the Performance Analysis Workbench.

Once you've got these prerequisites and the Java uber jar (a zip actually!) is downloaded, the install will take just a minute or so.
# Prerequisites

* Hardware requirements:
  * 8g RAM
  * At least 4 CPU cores, or 2 hyper-threaded cores.
* MS-Windows or Mac. Linux probably works, but need people to test it.
* Full Java JDK -- a JRE will not suffice.  1.8 or greater.
* 1.5g of available disk space.  Snail4j will install its own 1m record database, load generator, monitoring infrastructure, maven, etc... into this folder: c:\Users\MyUser\\.snail4j

# Download and Run
YouTube video coming soon!

1. Download [performanceAnalysisWorkbench_ALPHA-0.0.1.zip](https://github.com/eostermueller/performanceAnalysisWorkbench/releases/download/ALPHA-0.0.1/performanceAnalysisWorkbench_ALPHA-0.0.1.zip) -- This is a large file -- 300mb

1. Run 'java -jar performanceAnalysisWorkbench_ALPHA-0.0.1.zip' .... and wait for this message:

    ```
         _______. __    __    ______   ______  _______     _______.     _______.
        /       ||  |  |  |  /      | /      ||   ____|   /       |    /       |
       |   (----`|  |  |  | |  ,----'|  ,----'|  |__     |   (----`   |   (----`
        \   \    |  |  |  | |  |     |  |     |   __|     \   \        \   \
    .----)   |   |  `--'  | |  `----.|  `----.|  |____.----)   |   .----)   |
    |_______/     \______/   \______| \______||_______|_______/    |_______/
    ```
1. In your browser, navigate to http://localhost:8675 (tested on Chrome)

1. Start the SUT and load generator (both check boxes).

1. Chose which code to apply load to. "Step 2: Choose Workload"

1. Open a separate browser tab to http://localhost:12675 to view performance metrics.

1. [This wiki page](Startup-Troubleshooting) will help troubleshoot startup problems.
