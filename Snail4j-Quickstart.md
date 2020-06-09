Once you've got the prerequisites and Snail4j uber jar is downloaded, the install will take less than 5 minutes. 
# Prerequisites

* The JAVA_HOME env variable must be set [doc](https://github.com/eostermueller/snail4j/wiki/JDK-Setup)
* Hardware requirements:
  * 8g RAM
  * At least 4 CPU cores, or 2 hyper-threaded cores.
* MS-Windows and Mac, support coming soon for Linux
* Full Java JDK -- a JRE will not suffice.  1.8 or greater.  The java executable must be in the system path.
* 1.5g of available disk space.  Snail4j will install its own 1m record database, load generator, monitoring infrastructure, maven, etc... into c:\Users\MyUser\.snail4j.

# Download and Run
[This youtube video](https://www.youtube.com/watch?v=poIGApaZ38c) shows the detail.

1. Download [snail4j_ALPHA-0.0.4.zip](https://github.com/eostermueller/snail4j/releases/download/ALPHA.0.0.4/snail4j-ALPHA-0.0.4.zip)

1. Rename downloaded file, changing .zip to .jar

1. java -jar snail4j-ALPHA.0.0.4.jar
Wait for this "Install Finished" message:

        `2020-05-19 00:09:13.630  INFO 14772 --- [           main] c.g.e.snail4j.SpringBootSnail4J          : Install finished.  Ready to load test!`
        `2020-05-19 00:09:13.660  INFO 14772 --- [           main] c.g.e.snail4j.SpringBootSnail4J          : JMeter non-gui port is [4445].  Start [4445] and max port [4485].`
        `2020-05-19 00:09:14.663  INFO 14772 --- [           main] c.g.e.snail4j.SpringBootSnail4J          : Snail4j Port status: Name=Wiremock, Hostname=localhost,Property=wiremockPort,port=11675`

        `2020-05-19 00:09:15.663  INFO 14772 --- [           main] c.g.e.snail4j.SpringBootSnail4J          : Snail4j Port status: Name=H2, Hostname=localhost,Property=h2Port,port=10675`

        `2020-05-19 00:09:16.664  INFO 14772 --- [           main] c.g.e.snail4j.SpringBootSnail4J          : Snail4j Port status: Name=SUT, Hostname=localhost,Property=sutAppPort,port=9675`

        `2020-05-19 00:09:17.666  INFO 14772 --- [           main] c.g.e.snail4j.SpringBootSnail4J          : Snail4j Port status: Name=Glowroot, Hostname=localhost,Property=glowrootPort,port=12675`

1. Navigate to http://localhost:8675

1. Start the SUT and load generator (both check boxes).

1. Chose which code to apply load to. "Step 2: Choose Workload"

1. Open a separate browser tab to http://localhost:12675 to view performance metrics.
