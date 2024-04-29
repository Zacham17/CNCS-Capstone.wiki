[<-- Back to Wiki Main Page](https://github.com/Zacham17/CNCS-Capstone/wiki)

This page contains various guides on how to replicate the final result for this capstone project. 

## Requirements
The following list of requirements are systems that I used to develop this project. You are welcome to experiment with using different systems, but I would recommend using the systems listed below to ensure functionality of the project. I used VMWare Workstation Pro to build the environment for this project. The VMs I used, and their specifications are listed below. The steps outlined in this page rely on having an environment already set up.

### Web Server 🌐 
- **Operating System:** Ubuntu 22.04.3(Jammy Jellyfish)
- **Disk Space:** 60 GB
- **Memory:** 8 GB
- **Network Adapter:** NAT

### Elastic Stack Server 🖥️ 
- **Operating System:** Ubuntu 22.04.3(Jammy Jellyfish)
- **Disk Space:** 40 GB
- **Memory:** 8 GB
- **Network Adapter:** NAT

### Management System ✏️ 
- **Operating System:** Kali Linux 2023.3
- **Disk Space:** 30 GB
- **Memory:** 8 GB
- **Network Adapter:** NAT

***

# 1️⃣ Elastic Stack Server - Elastic Stack Configuration
Before getting started, some pre-configuration in the environment involves setting up the Web Server to host a basic Apache Web Server. This is to provide an external service for the Elastic Stack to monitor for testing and demonstration purposes. The guide linked below involves the steps to install a basic apache web server on the Web Server.
<br>  

**Preliminary Web Setup**: [[Web Server Apache Installation]]\
<br>  

To begin the configuration of the Elastic Stack, the three main components, "Elasticsearch", "Kibana", and "Logstash" should be installed and configured. Use the guide linked below for instructions on how this was done for this project.
<br>  

**Stage 1:** [[Elastic Stack (ELK) Installation]]\
<br>  

Next, we will install the Beats services for the Elastic Stack. These are services that monitor different aspects of the monitored elastic stack. The beats that we will be installing are Auditbeat, Metricbeat, Heartbeat, and Filebeat. Use the guide linked below for instructions on how this was done for this project.
<br>  

**Stage 2:** [[Elastic Stack Beats Installation and Setup]]\
<br>  

Next, we want to add the heartbeat index to the elasticsearch dataset and create a dashboard for it. Use the guide linked for instructions on how to do this.
<br>  

**Stage 3:** [[Add Heartbeat Index and Dashboard]]


# 2️⃣ Web Server - Django Ticketing System Web Application Development
The first step of setting up the ticketing system web application is to install and setup Django. Django is a web application framework that can be used to create and host applications. Use the guide linked below to install and setup Django:
<br>  

**Stage 1:** [[Django Installation and Setup]]\
<br>  

The second step in setting up the ticketing system is to actually develop the website components for the ticketing system. This makes up the user frontend for the project. Use the guide linked below to finish configuring the ticketing system web application and build the website components.
<br>  

**Stage 2:** [[Ticketing System Website Development]]\
<br>  


# 3️⃣ Web Server - Python Elasticsearch Query and Data Parsing Implementation
One of the primary features of this project is a python script to query the data stored in Elasticsearch and another python script to parse through the data find specific information and save the output to be shown in the ticketing system website. The first step is to create the script to query the elasticsearch data.

The first step in this section is to develop a python script to query elasticsearch data to later be queried and output into the website. The guide linked below includes steps to create the script used to do this:
<br>  

**Stage 1:** [[Elasticsearch Query Script Creation]]\
<br>  

The second step in this section is to develop a python script to read through and interpret the elasticsearch data into a readable output that shows useful information that is specified in the script. The guide linked below includes steps to create the script used to do this:
<br>  

**Stage 2:** [[Elasticsearch Data Parsing Script]]\
<br>  


## Resources
Below is a list of resources covering concepts associated with the implementation of this project, and resources used as inspiration and as guides.
| Entry | Citation |
|-------|----------------------|
| 1     | Auditbeat Reference. (n.d.). In Elastic. Retrieved April 29, 2024, from [https://www.elastic.co/guide/en/beats/auditbeat/](https://www.elastic.co/guide/en/beats/auditbeat/) |
| 2     | Elasticsearch - Beats - YouTube. (n.d.). In www.youtube.com. Retrieved April 29, 2024, from [https://www.youtube.com/playlist?list=PLPatHYWw1RVvx7Zk6QXTOxv-BQXFTksMB](https://www.youtube.com/playlist?list=PLPatHYWw1RVvx7Zk6QXTOxv-BQXFTksMB) |
| 3     | Evermight Tech. (2023). Install Elasticsearch + Kibana 8.x with Self-Signed SSL. In YouTube. YouTube. [https://www.youtube.com/watch?v=OYS0hzPDgp4](https://www.youtube.com/watch?v=OYS0hzPDgp4) |
| 4     | Filebeat Reference. (n.d.). In Elastic. Retrieved April 29, 2024, from [https://www.elastic.co/guide/en/beats/filebeat/](https://www.elastic.co/guide/en/beats/filebeat/) |
| 5     | gingerkirsch/ticketApp. (2023). [https://github.com/gingerkirsch/ticketApp](https://github.com/gingerkirsch/ticketApp) |
| 6     | Heartbeat Reference. (n.d.). In Elastic. Retrieved April 29, 2024, from [https://www.elastic.co/guide/en/beats/heartbeat/](https://www.elastic.co/guide/en/beats/heartbeat/) |
| 7     | Install Elasticsearch with Debian Package. (n.d.). In Elastic. Retrieved April 29, 2024, from [https://www.elastic.co/guide/en/elasticsearch/reference/8.10/deb.html](https://www.elastic.co/guide/en/elasticsearch/reference/8.10/deb.html) |
| 8     | Install Kibana with Debian package. (n.d.). In Elastic. Retrieved April 29, 2024, from [https://www.elastic.co/guide/en/kibana/8.12/deb.html](https://www.elastic.co/guide/en/kibana/8.12/deb.html) |
| 9     | Kibana—your window into Elastic. (n.d.). In Elastic. Retrieved April 29, 2024, from [https://www.elastic.co/guide/en/kibana/8.10/introduction.html](https://www.elastic.co/guide/en/kibana/8.10/introduction.html) |
| 10    | Logstash Introduction. (n.d.). In Elastic. Retrieved April 29, 2024, from [https://www.elastic.co/guide/en/logstash/8.10/introduction.html](https://www.elastic.co/guide/en/logstash/8.10/introduction.html) |
| 11    | Metricbeat Reference. (n.d.). In Elastic. Retrieved April 29, 2024, from [https://www.elastic.co/guide/en/beats/metricbeat/](https://www.elastic.co/guide/en/beats/metricbeat/) |
| 12    | Overview. (n.d.). In Elastic. Retrieved April 29, 2024, from [https://www.elastic.co/guide/en/elastic-stack/current/overview.html](https://www.elastic.co/guide/en/elastic-stack/current/overview.html) |
| 13    | Sankova, S. (2021). Basic web app with Django. In Medium. [https://medium.com/@gingerkirsch/basic-web-app-with-django-1cd947d16240](https://medium.com/@gingerkirsch/basic-web-app-with-django-1cd947d16240) |
| 14    | What are Beats? (n.d.). In Elastic. Retrieved April 29, 2024, from [https://www.elastic.co/guide/en/beats/libbeat/8.10/beats-reference.html](https://www.elastic.co/guide/en/beats/libbeat/8.10/beats-reference.html) |
| 15    | What is Elasticsearch? (n.d.). In Elastic. Retrieved April 29, 2024, from [https://www.elastic.co/guide/en/elasticsearch/reference/8.10/elasticsearch-intro.html](https://www.elastic.co/guide/en/elasticsearch/reference/8.10/elasticsearch-intro.html) |


