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

### Monitoring and reporting

### Consequences for not meeting service obligations

### Escape clauses or constraints

If contaminated with covid-19 the assignment can be delayed.

---

Uptime/availability (usually percentage of all time)
Mean response time (average time to serve answer)
Mean time to recover ( time to recover after outage)
Failure frequency (number of failures/ timeouts over time)
