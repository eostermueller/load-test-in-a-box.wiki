This page shows you how to download and launch the Performance Analysis Workbench.

# Prerequisites

Make sure your machine meets these prerequisites:

* Hardware requirements:
  * 8g RAM
  * At least 4 CPU cores.
* MS-Windows or Mac. Linux probably works, but need people to test it.
* Full Java JDK -- a Java JRE will not suffice.  Need version 1.8 or greater.  Make sure the java executable in "in the path" [link](https://explainjava.com/java-path/).  [This link](https://www.java.com/en/download/help/techinfo.html) details the diff between JDK and JRE.
* 1.5g of available disk space.  When you launch the uber zip (see below), it will install these things: 1m record database, load generator, monitoring infrastructure, maven, etc... into this folder: %USERPROFILE%\\.snail4j (Windows) or $HOME/.snail4j (Mac/Linux).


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

# Shutdown

As you could guess, this workbench will eat up CPU/RAM on your workstation when running, so be sure to shut it down after using it.

1. Stop both the SUT and load generator by removing the checkmarks.

1. Stop the uber zip by hitting Ctrl+C in the cmd.exe window where you launched "java -jar ....."
