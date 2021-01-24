The Performance Analysis Toolkit (PAW) comes with its own examples of great/horrible performance.
But you can also compile/run your own code to get preconfigured monitoring, load generation and more.

### Step 1
Start the workbench [using the Quickstart](https://github.com/eostermueller/performanceAnalysisWorkbench/wiki/Quickstart).
#### Step 2
When the workbench starts for the first time on your machine, it will copy a maven/java project to this folder on your machine:
```  
%USERPROFILE%\.snail4j\sutApp  -- on linux, look for $HOME/.snail4j/sutApp
```
To run your own code in the Workbench, import %USERPROFILE%\\.snail4j\\sutApp\pom.xml into your favorite IDE and code away.

### Step 3
Annotate your code with the @Load annotation like in [this example](https://github.com/eostermueller/tjp2/blob/master/src/main/java/com/github/eostermueller/tjp2/alien/BackendHttpRequest.java#L30).

### Step 4
Browse to localhost:8675 and restart the system under test.  Do this by removing the SUT check box, adding to back.
TODO ADD SCREENSHOT
### Step 5
In the workbench UI, select "Step 2: Choose Workload".
Put a check box next to the code you want to run.
TODO ADD SCREENSHOT
