
# Overview:
* load-test-in-a-box comes with two performance "scenario-puzzles" stored in markdown (.md) text files.  These are stories about performance challenges faced by development teams.  But you can create whatever kind of content you like, with Click-to-Fail links that launch your code.
* The markdown is displayed in load-test-in-a-box's Angular GUI by [ngx-markdown](https://www.npmjs.com/package/ngx-markdown) which is powered by https://marked.js.org/.
* The markdown files are stored in the same folder structure as the SUT.  The markdown files that come with load-test-in-a-box are [here](https://github.com/eostermueller/load-test-in-a-box_sut_sample/tree/master/src/main/resources/com/github/eostermueller/tjp2/markdown/part01). 
* The doc below will show you how to make special hyperlinks that your end users can click on to run your Java code.
* This doc will use the following screenshot for as an example.  
* There is a single 'Click-to-Fail' link in the bottom right of the screenshot -- it's the blue link with the text '(gomer)'
* The content for the material in the yellow rectangle comes from three markdown text files that must reside in a single folder. 
  ![image](https://user-images.githubusercontent.com/175773/224579592-4c11b331-3611-46b9-b1bd-86207ed5be0d.png)

# Markdown Tree Structure

* load-test-in-a-box's markdown tree is a very simple two-level tree.  In the above screenshot, "Part I" and "Part II" are both **first level** nodes.  The pages that begin with "Problem #1" and "Problem #2" are **second level** nodes.
* Each **first level** node
  * Each **first-level** node and all it's second-level children must be located in the same folder on the file system.
  * Each **first-level** node can have an unlimited number of **second level** (aka child) nodes.  
  * The text for the **first-level** node (ex:  'Part I' or 'Part II') must be in a file named index.md.  This means only a single index.md in each folder with markdown files.
* Only second level nodes can have markdown text content in them.
* Each markdown page uses the proprietary meta-data lines below to define the name of the page as it is displayed in the tree in the GUI and the sort order that orders both first and second level sibling nodes.  

  ```[meta]: # (sortOrder=1)```

  ```[meta]: # (displayName=Problem #1 - Low Earth Orbit)```

# Creating Markdown

1. Launch the load-test-in-a-box uber jar.  Open the browser GUI to http://localhost:8675, and start the SUT (system under test).  This fully unpacks the [prepackaged SUT](https://github.com/eostermueller/load-test-in-a-box_sut_sample) to your file system.  If you've already started the SUT, there's no need to do it again.
1. Create a folder where you will create markdown with your content -- downstream from: $HOME/.load-test-in-a-box/sutApp/src/main/resources.  EXAMPLE:  If your package is ```com.github.goofey```, create ```$HOME/.load-test-in-a-box/sutApp/src/main/resources/com/github/goofey```. 
1. Create a single index.md file in the folder.
1. Don't forget to define the sortOrder and displayName meta-data properties as defined above for all pages, first and second level.


# Creating Click-to-Fail Links to Run Your Java Code

1. Select the code that you want your end user to run and then get the encrypted key for that code from the load-test-in-a-box-gui.
  * Use the "Advanced / @Load Annotations" menu to select the code you want to run.
  * Navigate to the "Advanced / Workload" menu and select the button labeled "Copy to Clipboard ( Current Workload / Encrypted )"
  ![image](https://user-images.githubusercontent.com/175773/226243699-3d853aaa-32f1-4666-9bf0-7bf0cfef0b38.png)
1. Create a new line in the $HOME/.load-test-in-a-box/sutApp/src/main/resources/alias.properties in the form of "myAlias=encryptedKey", where "myAlias" is the word (no spaces) that you want the end user to click on to launch your code.  The following shows one example:
  ```nicola=0s458b4oBMq1ch7tO9LEi40B+j8wDBRYfU8zOaGS0PUdb3F6wdklgiFbsIgqig/q9C4f70iBWNmVj+77eHjaAwAIFcTxNalAyFEMjQNJArDGojncHnlZPSK4QOTK8klG0PsMgAFNvpfTUakjlcttRcwz3Ud8v20C4vayfZKyYBqOG4NCGyIAnNMaPyhsQjKgbfKp2agDrft7G7OLoaTptd56GgGqBJ9bmMFLkcp+uDbNk/FKmNYqEnikBfncqo6vGVdVj9oS+nDoiMeaK0gcve/8lVzaXvZGElk2Y44GW65ipsgdH0lrzmM43u2vIXiAA+3rSG0IFyph2J02TAK+lZu8VhK856nq8nN36Jr0A9x3amkYkJg68d63vhHhSSuzZOmy5VmYlozzgRZA5nRMCLWwHJp/c4tCn6VTLhltdUkJ1kSWxFVTc3MGQOUG/kdAOO0t+R1DGAw=```
1. Add the Click-to-Fail link in the markdown page.  The name of the alias must be surrounded by curly braces and preceded by an exclamation point.  Blank lines must come before and after as shown here: 
  ```
Click on the link below:

!{nicola}

Be sure to capture a thread dump using 'jstack <pid>' to understand the impact of this code.
```
1. The result should look like this:
  ![image](https://user-images.githubusercontent.com/175773/226246105-ee634e60-0480-4722-ae12-c20474bc745b.png)
1. Finally, test the Click-to-Fail link by capturing a thread dump and confirming the a stacktrace with the selected code.
  ```"http-nio-9675-exec-3" #62 daemon prio=5 os_prio=0 cpu=171.88ms elapsed=56.66s tid=0x00000109f7957800 nid=0x2348 waiting on condition  [0x00000007311fc000]
   java.lang.Thread.State: TIMED_WAITING (sleeping)
	at java.lang.Thread.sleep(java.base@14.0.2/Native Method)
	at com.github.goofey.MyPerfTest.thisIsFast(MyPerfTest.java:15)
	at jdk.internal.reflect.GeneratedMethodAccessor111.invoke(Unknown Source)
	at jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(java.base@14.0.2/DelegatingMethodAccessorImpl.java:43)
	at java.lang.reflect.Method.invoke(java.base@14.0.2/Method.java:564)
	at com.github.eostermueller.snail4j.workload.engine.MethodExecutorImpl.invoke(MethodExecutorImpl.java:69)
```