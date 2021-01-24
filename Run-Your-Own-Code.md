The Performance Analysis Toolkit (PAW) comes with its own examples of great/horrible performance.
But you can also compile/run your own code to get preconfigured monitoring, load generation and more.

### Step 1
Start the workbench [using the Quickstart](https://github.com/eostermueller/performanceAnalysisWorkbench/wiki/Quickstart).
#### Step 2
Add code that you like to load test to the maven project here: %USERPROFILE%\\.snail4j\\sutApp
You could point your Java IDE to %USERPROFILE%\\.snail4j\\sutApp\pom.xml and import it, and add code. 

### Step 3
Annotate your code with @Load like in [this example]((https://github.com/eostermueller/tjp2/blob/master/src/main/java/com/github/eostermueller/tjp2/alien/BackendHttpRequest.java#L30))
The dependency for this annotation is in %USERPROFILE%\\.snail4j\\sutApp\pom.xml.
The actual java classes that implement @Load are in the the maven "local" repository distributed with PAW, which is here: %USERPROFILE%\\.snail4j\\repository
### Step 4
Browser to localhost:8675, restart the system under test by removing the check box, adding to back.
TODO ADD SCREENSHOT
### Step 5
Also, in the UI, put a check box next to the code you want to run.
TODO ADD SCREENSHOT
