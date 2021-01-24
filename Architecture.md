Performance Analysis Workbench is a load-test-in-a-box.  

It is distributed as a single Spring Boot uber jar (actually a .zip) file web app  that starts/stops the processes in the load test.
 
When you launch with "java -jar performanceAnalysisWorkbench.zip", the following install to the ".snail4j" folder under your home folder ($HOME or %USERPROFILE%) (much like [Jenkins ](https://www.jenkins.io/) )
* a load generator (jmeter)
* a sample spring boot application, 
* an H2 database with a few million rows of data.
* wiremock HTTP server that acts as a backend system.
* monitoring from glowroot.org
* a maven local repository for tighter control over dependencies, and a copy of maven itself.

___

![image](https://user-images.githubusercontent.com/175773/103445379-db88fe80-4c38-11eb-8513-271d8c500ada.png)
