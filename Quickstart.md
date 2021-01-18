This page shows you how to download and launch the Performance Analysis Workbench.  The only Java load-test-in-a-box!
After the download completes, this should take about 5-10 minutes.

Have a look at the [architecture](https://github.com/eostermueller/performanceAnalysisWorkbench/wiki/Architecture) wiki to see how this all works.
# The Video
Right click on this image / open in separate tab for a video walkthru of this wiki page:

[![Download and run](https://img.youtube.com/vi/zG2gbsr83gE/0.jpg)](https://www.youtube.com/watch?v=zG2gbsr83gE&feature=youtu.be "Download and run")

# Prerequisites

Make sure your machine meets these prerequisites:

* Hardware requirements:
  * 8g RAM
  * At least 4 CPU cores.
  * 1.5g of available disk space.  When you launch the uber zip (see below), it will install these things: 1m record database, load generator, monitoring infrastructure, maven, etc... into this folder: %USERPROFILE%\\.snail4j (Windows) or $HOME/.snail4j (Mac/Linux).
* MS-Windows or Mac. Linux probably works, but need people to test it.
* Full Java JDK -- a Java JRE will not suffice.  Need version 1.8 or greater.   [Differences between JRE/JDK](https://www.java.com/en/download/help/techinfo.html)
*  Make sure the java executable in "in the path" [link](https://explainjava.com/java-path/).  

# Download and Run

1. Download [performanceAnalysisWorkbench_ALPHA-0.0.1.zip](https://github.com/eostermueller/performanceAnalysisWorkbench/releases/download/ALPHA-0.0.1/performanceAnalysisWorkbench_ALPHA-0.0.1.zip) -- This is a large file -- 300mb

1. Run 'java -jar performanceAnalysisWorkbench_ALPHA-0.0.1.zip' .... and wait for the SUCCESS message.  The first time you run on any machine, this takes a minute or so, much faster on subsequent starts.

    ```
         _______. __    __    ______   ______  _______     _______.     _______.
        /       ||  |  |  |  /      | /      ||   ____|   /       |    /       |
       |   (----`|  |  |  | |  ,----'|  ,----'|  |__     |   (----`   |   (----`
        \   \    |  |  |  | |  |     |  |     |   __|     \   \        \   \
    .----)   |   |  `--'  | |  `----.|  `----.|  |____.----)   |   .----)   |
    |_______/     \______/   \______| \______||_______|_______/    |_______/
    ```
1. In your browser, navigate to http://localhost:8675 (tested on Chrome)

1. Check both of these boxes to start the SUT(system under test) and load generator.  It will take a few seconds (but not more than 30-ish) before the "Status: started" and "Status: applying load" messages display.

   <img src="https://user-images.githubusercontent.com/175773/104943899-0931af80-597c-11eb-8470-bc69b3c0aad4.png" height="200" >

1. Select the "Step 2: Choose Workload" tab.  Then chose which code to apply load to. Code in orange background (with check mark) is running.  Click [here](https://github.com/eostermueller/tjp2) for source code.  [Instructions](https://github.com/eostermueller/performanceAnalysisWorkbench/wiki/Run-Your-Own-Code) to run your own code in the Workbench. 

   <img src="https://user-images.githubusercontent.com/175773/104926974-73d7f080-5966-11eb-88f3-5f1b01bfda03.png" height="400">

1. Open a separate browser tab to http://localhost:12675 to view [glowroot.org](http://glowroot.org) performance metrics. [This localhost link](http://localhost:12675/transaction/average?transaction-type=Web&last=180000) shows just the most recent 3 minutes -- important because you'll want to see how performance changes as you select different code (above).

1. Finding the PID of the process under load from JMeter - very helpful for using tools that come with the JDK (jstack, jstat, jcmd etc...)  Here is the name of the process as it shows up in [jcmd](https://docs.oracle.com/en/java/javase/14/docs/specs/man/jcmd.html): 
    ```
    com.github.eostermueller.tjp2.PerformanceSandboxApp
    ```
    To find its process id, open cmd.exe/terminal and try "jcmd | findstr Sandbox" on Windows or "jcmd | grep Sandbox" on mac/linux.

   <img src="https://user-images.githubusercontent.com/175773/104939068-91f91d00-5975-11eb-8731-972b4198ec14.png" height="80" >

   Would love a PR for this enhancement [#57](../issues/57) to display the PID on the UI.


1. [This wiki page](Startup-Troubleshooting) will help troubleshoot startup/shutdown problems.

# Shutdown

As you could guess, this workbench will eat up CPU/RAM on your workstation when running, so be sure to shut it down after using it.

1. Stop both the SUT and load generator by removing the checkmarks.

1. Stop the uber zip by hitting Ctrl+C in the cmd.exe window where you launched "java -jar ....."
