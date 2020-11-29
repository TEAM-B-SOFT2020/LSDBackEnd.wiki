### Service description

The service must provide the functionality to see and book flights and manage bookings in terms of showing time schedules and booking constraints.

### Reliability

During an outage we expect a process handler to restart the service.  
The unexpected system shutdown should be monitored and logged, which will provide a more informative approach to solving the issue.  
If the system needs to be upgraded the service wouldn't be reachable for a short period of time as the service needs to be restarted.  
We expect the service to scale to fit the appropriate computational needs at any given time.

### Responsiveness

We expect the service to be fairly fast after deployment. The response time is primarily based on network bandwith and database I/O. A valid measurement on performance can't be obtained while running it locally so these measurements will first be determined post deployment.

### Procedure for reporting problems

In case of severe reported issues, a hotfix could be released as soon as possible. Minor issues will be a part of the next patch together with a changelog.

A report will be written in case of a system breach or data leak making sure a solution to the problem is initiated with a high priority.

If third party resources are out of service the client will be notified.

### Monitoring and reporting

This service uses the module [Express Status Monitoring](https://github.com/RafalWilinski/express-status-monitor).  
This monitoring consist of CPU Usage, Memory Usage, One Minute Load Average, Response Time etc.

Issues like server anomalies will be investigated and reported depending on the significance of the issue.

---

Uptime/availability (usually percentage of all time)
Mean response time (average time to serve answer)
Mean time to recover ( time to recover after outage)
Failure frequency (number of failures/ timeouts over time)
