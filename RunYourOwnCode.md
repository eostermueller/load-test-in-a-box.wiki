Compile/run your own code inside the Performance Analysis Toolkit.

Why spend the time?
* Easy way to compare performance of different implementations of the same use case.
* Load generator and monitoring are pre-configured.
* Nice way to document and share performance analysis with others, like in a code review that includes load test results.




#### Step 0
[Follow these instructions](https://github.com/eostermueller/performanceAnalysisWorkbench/wiki/Quickstart) to launch snail4j.
#### Step 1
Add code that you like to load test to the maven project here: %USERPROFILE%\\.snail4j\\sutApp

#### Step 2
Annotate your code with @Load like in [this example]((https://github.com/eostermueller/tjp2/blob/master/src/main/java/com/github/eostermueller/tjp2/alien/BackendHttpRequest.java#L30))
#### Step 3
Browser to localhost:9876, restart the system under test by removing the check box, adding to back.
TODO ADD SCREENSHOT
#### Step 4
Also, in the UI, put a check box next to the code you want to run.
TODO ADD SCREENSHOT
## Quick Build D2: System Under Test (SUT) / Contributing to Snail4j
Wanna see your own code run in snail4j?  
Quick Build D1 is for experimenting for yourself. 

Quick Build D2 is for making a PR to add code that will be distributed with snail4j.   <<<<<< THIS SECTION


