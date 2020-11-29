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

_In case of severe reported issues, a hotfix will be released as soon as possible. Minor issues will be a part of the next patch together with a changelog._

_A report will be written in case of a system breach or data leak making sure a solution to the problem is initiated with a high priority._ 

_If third party resources are out of service the client will be notified._

### Monitoring and reporting

_This service uses AWS Cloud Computing services for deployment and **passive? Active?** monitoring. This monitoring consist of **{stuff}** and additional logging._

_Issues like server anomalies will be investigated and reported depending on the significance of the issue._

### _Consequences for not meeting service obligations_

_Skal vi have denne her?_

### _Escape clauses or constraints_

_If contaminated with covid-19 the assignment can be delayed._

---

Uptime/availability (usually percentage of all time)
Mean response time (average time to serve answer)
Mean time to recover ( time to recover after outage)
Failure frequency (number of failures/ timeouts over time)
