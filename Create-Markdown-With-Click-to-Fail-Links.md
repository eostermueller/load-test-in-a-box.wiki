
# Overview:
* load-test-in-a-box comes with two performance "scenario-puzzles" stored in markdown (.md) text files.  These stories about performance challenges faced by development teams.  But you can create whatever kind of content you like.  
* The markdown is displayed in load-test-in-a-box's Angular GUI by [ngx-markdown](https://www.npmjs.com/package/ngx-markdown) which is powered by https://marked.js.org/.
* The markdown files are stored in the same folder structure as the SUT.
* The doc below will show you how to make special hyperlinks that your end users can click on to run your Java code..
* This doc will use the following screenshot for as an example.  The content for the material in the yellow rectangle comes from three markdown text files (three editor boxes on the left of the screenshot) located in a single folder.
  ![image](https://user-images.githubusercontent.com/175773/224579592-4c11b331-3611-46b9-b1bd-86207ed5be0d.png)

# Markdown Tree Structure

* load-test-in-a-box's markdown tree is a very simple two-level tree.  In the above screenshot, "Part I" and "Part II" are both **first level** nodes.  The pages that begin with "Problem #1" and "Problem #2" are **second level** nodes.
* Each **first level** node
  * can have an unlimited number of **second level** (aka child) nodes.  
  * must be in a file named index.md.  This means only a single index.md in each folder used for markdown.
  * Each **first-level** node and all it's second-level children must be located in the same folder on the file system.
* Only second level nodes can have text content in them.
* Each markdown page uses the proprietary meta-data lines below to define the name of the page as it is displayed in the tree in the GUI and the sort order that orders both first and second level sibling nodes.  

  ```[meta]: # (sortOrder=1)```

  ```[meta]: # (displayName=Problem #1 - Low Earth Orbit)```

# Creating Markdown

1. Launch the load-test-in-a-box uber jar.  Open the browser GUI to http://localhost:8675, and start the SUT (system under test).  This fully unpacks the [prepackaged SUT](https://github.com/eostermueller/load-test-in-a-box_sut_sample) to your file system.  If you've already started the SUT, there's no need to do it again.
1. Create a folder where you will create markdown with your content -- downstream from: $HOME/.load-test-in-a-box/sutApp/src/main/resources.  EXAMPLE:  If your package is ```com.github.goofey```, create ```$HOME/.load-test-in-a-box/sutApp/src/main/resources/com/github/goofey```. 
1. Create a single index.md file in the folder.
1. Don't forget to define the sortOrder and displayName meta-data properties as defined above for all pages, first and second level.


# Creating Click-to-Fail Links to Run Your Java Code
y