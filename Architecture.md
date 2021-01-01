Snail4j is a load-test-in-a-box.  It comes distributed as a single uber jar file.
Here's how its implemented:
A Spring Boot Uber Jar web app starts/stops processes that are installed to your desktop's home directory (much like [Jenkins ](https://www.jenkins.io/) )
 
* The processes launched are part of a load test.
   * a load generator (jmeter)
   * a sample spring boot application, 
   * an H2 database with a few million rows of data.
   * wiremock HTTP server that acts as a backend system.
   * as well as glowroot.org monitoring.


