# Run Your Own Sample Java Code

1. Launch the load-test-in-a-box uber jar.  In the browser GUI at http://localhost:8675,  and start the SUT (system under test).  This fully unpacks the [prepackaged SUT](https://github.com/eostermueller/load-test-in-a-box_sut_sample) to your file system.
1. Create a folder for the package for your new java file here: $HOME/.load-test-in-a-box/sutApp/src/main/java.  EXAMPLE:  If your package is ```com.github.goofey```, create ```$HOME/.load-test-in-a-box/sutApp/src/main/java/com/github/goofey```. 
1. Add a java class with a no-arg constructor and one or more public methods to the package you created above.  When fully configured, the load-test-in-a-box will re-instantiate your class every time the load generator makes a call, very much like 
[Spring protocol scope](https://docs.spring.io/spring-framework/docs/current/reference/html/core.html#beans-factory-scopes-prototype)
1. As shown in the screenshot below ( [or copy/paste from this link](https://github.com/eostermueller/load-test-in-a-box_sut_sample/blob/51a04fdc68d4584de05376cdb40619c269684720/src/main/java/com/github/eostermueller/tjp2/misc/BusyProcessor.java#L30-L33) ), annotate the Java method(s) you want the load generator to invoke.  This annotation is designed to help you compare the performance of multiple **implementations** of the same **use case**.  For example, "Breadth First" and "Depth First" are two **implementations** of a [tree traversal](https://en.wikipedia.org/wiki/Tree_traversal) **use case**.
    ![image](https://user-images.githubusercontent.com/175773/224467280-075425b3-d2e9-4127-b1f3-07fc9c24743a.png)
1. Edit $HOME/.load-test-in-a-box/load-test-in-a-box.json.  Make sure the following property points to the package of the class you created in the above step.  Currently only one package is supported.  Without this, load-test-in-a-box would have to search then entire classloader, a super slow and memory-intensive task, even when using the incredible [classgraph](https://github.com/classgraph/classgraph) library.
    ```
      "useCaseSearchCriteria" : "com.github.goofey",
    ```
1. Stop the SUT, restart the uber jar, and start the SUT.  This will compile your new class.  Look in ```$HOME/.load-test-in-a-box/log/sutApp.log``` for compiler success/failure messages.
1. Select "Advanced / @Load Annotations" and select the method you want to run (as shown in the right half of the above screenshot).
1. Start the Load Generator ('Main' page).  To confirm that your class ies running, use the pre-installed glowroot or just stack traces from the JDK's jstack executable.  For jstack, you'll need the PID of the SUT, which you can find by hovering over "SUT" health indicator in the GUI (bottom left).

    
# H2
This section shows how/why to add code to connect to the H2 db that launches with the load-test-in-a-box SUT.

How close does performance in your test environment match that in production?  load-test-in-a-box comes with an [H2 db](https://h2database.com/) with 3+ million rows of data, for a little production realism.  

Most of the time, SQL response times in development environment databases are super-fast because there are so few records -- no more than a few thousand rows in most of the tables.  But when row counts balloon in production, we discover quickly (at the end users' expense) which SQL need indexes and other tuning.
[This basic lesson on H2 query optimization](https://ostermueller.blogspot.com/2017/05/is-my-h2-query-slow-because-of-missing.html) gives developers important experience required to optimize SQL before the system is deployed in production. You can give your load-test-in-a-box end users this experience of troubleshooting/fixing slow queries.  How?  Just add your own code that executes the slow query detailed in the above blog post.

## Java code to get a connection to H2
The following shows how to add Java code to execute SQL against the load-test-in-a-box H2 database.

1. Create a class like MyPerfTest.java, shown above.
1. Then add [this code highlighted in yellow](https://github.com/eostermueller/load-test-in-a-box_sut_sample/blob/master/src/main/java/com/github/eostermueller/tjp2/dataaccess_2/AccountMgr2.java#L23-L54) to it.
1. Then add code like this to retrieve the JDBC connection:
    ```java.sql.Connection myConnection = this.getConnection();```

## 3+ Million Row Database
Starting the SUT also starts a disk-based H2 db in a JVM separate from the SUT.  It's schema is roughly modeled after Postgres "PGBENCH" ([doc](https://www.postgresql.org/docs/current/pgbench.html), [source code](https://github.com/postgres/postgres/blob/master/src/bin/pgbench/pgbench.c) ).  
[Here is the part of the build](https://github.com/eostermueller/load-test-in-a-box/blob/8b46301e0070867c4af9b3fe59ac292cc0d45b6f/build/buildDeps.sh#L10-L12) that creates the schema and loads all the data into the H2 data.  This happens when the uber jar is created -- long before y'all download it.  

## Tale of Two Schemas
The structure of the S01 and S02 schemas is largely the same.  However, S01 has smaller record counts than S02.  Even though S01 has significantly fewer records, some indexes are intentionally missing and query times can be super slow -- a great troubleshooting moment to share with your end users.

## SQL Client

Below are instructions to use ```https://squirrel-sql.sourceforge.io/``` to view the schemas/data in the db.  These instructions are for MS-Win, but Squirrel runs on Mac and Linux also.

Be sure to replace ```MY_WINDOWS_USER``` with your windows user.  For example, when I enter ```echo %USERPROFILE%``` from cmd.exe, I get ```C:\Users\eoste```, so replace ```MY_WINDOWS_USER``` with ```eoste```.
1. [Download Squirrel](https://squirrel-sql.sourceforge.io/#installation) -- an open source java JDBC client
1. Configure the h2 jdbc driver to use this jar file:  ```C:/Users/MY_WINDOWS_USER/.load-test-in-a-box/repository/com/h2database/h2/1.4.191/h2-1.4.191.jar```
1. Use this JDBC URL:  ```jdbc:h2:tcp://localhost:10675/C:/Users/MY_WINDOWS_USER/.load-test-in-a-box/data/perfSandboxDb;SCHEMA=S02;AUTO_SERVER=TRUE```
![image](https://user-images.githubusercontent.com/175773/224514043-485407bd-9844-45f3-8075-8ee330d127a4.png)

# Wiremock
The following is output from running "jstack 9999", where 9999 is the process id of the load-test-in-a-box SUT.  The jstack executable is located in the JDK's 'bin' folder.  What does this mean when you see this from a thread dump captured from a system under load?
```
"http-nio-9675-exec-10" #67 daemon prio=5 os_prio=0 tid=0x000002e65baad800 nid=0x6018 runnable [0x000000eb1ecfc000]
   java.lang.Thread.State: RUNNABLE
	at java.net.SocketInputStream.socketRead0(Native Method)
   >> SNIP!! <<
```
This means that the SUT is waiting on a network response from some other 'alien' process/system over tcp. The instance of Wirmock.org that launches with the SUT enables load-test-in-a-box end users to see this dreaded ```socketRead0```.

1. Start with the same "AppContext" code from the above H2 example.
1. Just like in [this example](https://github.com/eostermueller/load-test-in-a-box_sut_sample/blob/master/src/main/java/com/github/eostermueller/tjp2/alien/BackendHttpRequest.java#L30-L38) use this code to create the URL used to access wiremock with the path ```/noDelay```:
    ```this.getAppContext().getWiremockBaseUrl() + "/noDelay"```
1. Modify the json files in this folder:  ```$HOME/.load-test-in-a-box/wiremock/src/main/resources/mappings``` according to [this Wiremock doc](https://wiremock.org/docs/running-standalone/).  Just look for the section titled ```JSON file configuration```.