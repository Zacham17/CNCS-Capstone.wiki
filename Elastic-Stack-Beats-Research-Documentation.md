[<-- Back to Design Project 2 Landing Page](https://github.com/Zacham17/CNCS-Capstone/wiki/Design-Project-2-Complete)<br>
<br>
# Overview 
Beats are used with the Elastic Stack to send data from machines to be logged and analyzed in Elasticsearch, Logstash, and Kibana. They incorporate logging, event management, and data visualization.

# Auditbeat:
### Resource Links
- https://www.elastic.co/guide/en/beats/auditbeat/8.11/auditbeat-installation-configuration.html 
- https://www.elastic.co/beats/auditbeat 

### What is it?
Auditbeat communicates directly with the Linux audit framework, collects the same data as auditd, and sends the events to the Elastic Stack in real time. Auditd is responsible for collecting and writing audit log file records to the disk. Audit logs record events that can help build a timeline for system outages. Related auditbeat messages are grouped into a single event to prevent repetitive logging. Directories can also be observed using filebeat

### Will I use it and Why?
Auditbeat will be used, as it can build a timeline for system outages, which could be useful in the ticketing system. If tickets come in regarding accessibility, auditbeat may be useful in identifying a solution to the tickets or a reason why they were submitted.

***

# Filebeat
### Resource Links
- https://www.elastic.co/guide/en/beats/filebeat/8.11/filebeat-installation-configuration.html 
- https://www.elastic.co/beats/filebeat 

### What is it?
Filebeat focuses on log and file forwarding and centralization. Logs are aggregates and viewable in a UI, where searches can be performed. Filebeat also remembers where it left off reading logs if a file or system were to go offline. Filebeat uses inputs and harvesters to read specified logs. If filebeat goes down, it ensures that all logs are sent by sending any logs again that were not yet acknowledged by the receiving system.

### Will I use it and Why?
Filebeat will be used because system logs can provide useful information regarding system events. This information may prove useful in identifying causes for issues reported in tickets.


***

# Heartbeat
### Resource Links
- https://www.elastic.co/guide/en/beats/heartbeat/8.11/heartbeat-installation-configuration.html 
- https://www.elastic.co/observability/aiops 
- https://www.elastic.co/guide/en/beats/heartbeat/current/heartbeat-overview.html 


### What is it?
Heartbeat is a daemon that checks the status of services and determines if they are available. Heartbeat tracks access to services as well. Heartbeat is also capable of checking load balanced servers. This can be useful in determining service uptime and in ensuring that the correct users can access certain services.

### Will I use it and Why?
Heartbeat will be used. Checking the status and availability of services is very useful in identifying the root of certain issues. This can prove quite useful in determining if issues reported in tickets are related to services going down or if the issue lies elsewhere.


***

# Metricbeat
### Resource Links
- https://www.elastic.co/guide/en/beats/metricbeat/8.11/metricbeat-installation-configuration.html 
- https://www.elastic.co/beats/metricbeat 

### What is it?
Metricbeat is used to gather metrics for systems. It also can determine the status of a system(up or down). It can record statistics such as CPU usage, memory, file system, disk IO, and network IO statistics. Metricbeat also has modules to make it compatible with various services.

### Will I use it and Why?
Metricbeat will be used. By measuring system metrics, metricbeat can determine the status of a system. If tickets are submitted regarding system outages or something relating to such an event, Metricbeat will show if any systems are down.


***

# Packetbeat
### Resource Links
- https://www.elastic.co/guide/en/beats/packetbeat/8.11/packetbeat-installation-configuration.html 
- https://www.elastic.co/beats/packetbeat 

### What is it?
Packetbeat is used to analyze network packets. Packetbeat provides data relating to web application latency and errors, response times, SLA performance, user access patterns and trends, and more. It captures network traffic, decodes network protocols, correlates requests with response, and extracts fields like response times and status, and aggregates data in a JSON format to be shown in Elasticsearch.

### Will I use it and Why?
Packetbeat may be used. Since it analyzes network packets, packetbeat could be used to identify any network outages or latency over the network. Such information could be useful in identifying causes for issues reported in submitted tickets.

***

# Winlogbeat
### Resource Links
- https://www.elastic.co/guide/en/beats/winlogbeat/8.11/winlogbeat-installation-configuration.html 
- https://www.elastic.co/beats/winlogbeat 

### What is it?
Winlogbeat can read any logs on a Windows device and aggregate all read information into a dashboard. Any events that are recorded on a windows system can be included and read by winlogbeat. Some such information includes application events, hardware events, security events, and system events.

### Will I use it and Why?
Winlogbeat may be used or some sort of optional installation can be provided. Winlogbeat requires Windows devices in order for it to properly function, so the presence of Windows systems will determine if Winlogbeat is used. It gathers all windows logs which could be useful in correlating system events to issues that have been reported in tickets.


