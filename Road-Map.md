# Performance Analysis Workbench (PAW) Priorities
The following types of bug fixes and enhancement requests will get the most priority.


### Performance Experimentation
### Performance Education
We'd like to enabled both self-paced and instructor-led performance education.
Do your best performance experts learn by just reading books?  Or have that repeatedly been integral in diagnosing and massive production performance/stability issues?
We'd like performance experts to use PAW to package and their experience to educate those who weren't fortunate enough to be in the [room where it happens](https://en.wikipedia.org/wiki/The_Room_Where_It_Happens).
Novice developers need to get their hands on contended sync blocks, slow unindexed SQL queries, slow backend requests, memory leaks, etc....so they know the tools required to diagnose the problems and implement optimizations.

### Sample Performance Defects for Assessing Monitoring Systems
Does your system's monitoring provide enough "actionable intelligence" to diagnose/fix perf problems?
Are your people trained to use the monitoring tools?
Would like to enable PAW to run through a script of defects that run underneath a prospective monitoring system, to verify all the right diagnostic information is available.  You could also assess your team's ability to understand/navigate the monitoring tool(s).
The script might look like the following.
[This load specification language from Taurus](https://gettaurus.org/docs/YAMLTutorial/) could be used/stolen/emulated.
```
Run defect A for 5 minutes.
Pause for 1 minute
Run defect B for 10 minutes (perhaps include some load parameters).
In parallel, run defects F,T,X,R and Z for 10 minutes
```
....etc

### docker/openshift
Monitoring containerized platforms is a complex task.

### Better Metrics
Need lots more load generator metrics for the end user, this is an absolute prerequisite for the "inter-cloud" enhancement below.
### Distribute-your-own
### inter-cloud
### Understanding Overhead of Load Generation and Monitoring.