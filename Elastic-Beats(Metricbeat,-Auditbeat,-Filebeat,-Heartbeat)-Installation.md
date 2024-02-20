# Metric Beat:
Official Elastic Documentation can be found [here](https://www.elastic.co/guide/en/beats/metricbeat/current/setup-repositories.html)

In the elastic dashboard, select monitor this stack. Then choose to monitor using metricbeat. For the nodes that you want metricbeat click “Monitor with Metricbeat” to see installation instructions. The following steps outline the installation and configuration of Metricbeat on a system that already has elasticsearch installed.

1. Update Packages:
```
sudo apt-get update
```
<br>  

2. Install metricbear:
```
sudo apt-get install -y metricbeat
```
<br>  

3. Change directory:
```
cd /etc/metricbeat
```
<br>  

4. Edit configuration:
```
nano metricbeat.yml
```
- Set “reload.enabled” to true
- Change “setup.dashboards.enabled:” to true
- Uncomment the host variable under the Kibana host section. Set the address to the system with Kibana on it.(https://192.168.229.137
- Make sure the host variable under the Elasticsearch Output section is set to the address of the system with Elasticsearch on it. Uncomment “protocol: https”
- In the Elasticsearch Output section, set the username and password variables to the administrator username and password for elasticsearch for now.
- Under the username and password variables, add “ssl.certificate_authorities: ["/etc/elasticsearch/certs/ca/ca.crt"]”
- Under the kibana section, add “ssl.certificate_authorities: ["/etc/kibana/certs/ca.crt"]”
<br>  

5. Change directory:
```
cd /usr/share/metricbeat/bin/
```
<br>  

6. Test the configuration
```
./metricbeat test config -c /etc/metricbeat/metricbeat.yml --path.data /var/lib/metricbeat
``` 
The result should say “Config OK”
<br>  


7. Test the connection connection:
```
./metricbeat test output -c /etc/metricbeat/metricbeat.yml --path.data /var/lib/metricbeat
```
There should be no errors when the command is run.
<br>  

8. Setup the dashboards:
```
./metricbeat setup -c /etc/metricbeat/metricbeat.yml --path.data /var/lib/metricbeat -E "setup.dashboards.directory=/usr/share/metricbeat/kibana" 
```
<br>  

9. Enable and start metricbeat
```
systemctl enable metricbeat
```
```
systemctl start metricbeat
```


***
<br>  


# Auditbeat:
Official Elastic Documentation can be found [here](https://www.elastic.co/guide/en/beats/auditbeat/current/setup-repositories.html). Official documentation 
https://www.elastic.co/guide/en/beats/auditbeat/current/monitoring-metricbeat-collection.html#:~:text=Install%20Metricbeat%20on%20the%20same,beat%2Dxpack%20module%20in%20Metricbeat. 

Installation:


Sudo apt-get update

Sudo apt-get install -y auditbeat

In /etc/auditbeat/auditbeat.yml:
Change “setup.dashboards.enabled:” to true
Change “state.period:” to 5m
Uncomment the host variable under the Kibana host section. Set the address to the system with Kibana on it.
Make sure the host variable under the Elasticsearch Output section is set to the address of the system with Elasticsearch on it. Uncomment “protocol: https”.
In the Elasticsearch Output section, set the username and password variables to the administrator username and password for elasticsearch for now.
Under the username and password variables, add “ssl.certificate_authorities: ["/etc/elasticsearch/certs/ca/ca.crt"]”
Under the kibana section, add “ssl.certificate_authorities: ["/etc/kibana/certs/ca.crt"]”

Navigate to /usr/share/auditbeat/bin

Run the command to test the config:

./auditbeat test config -c /etc/auditbeat/auditbeat.yml  --path.data /var/lib/auditbeat
 The result should say “Config OK”





Runt to test the connection:
./auditbeat test output -c /etc/auditbeat/auditbeat.yml  --path.data /var/lib/auditbeat
There should be no errors

Runt to setup dashboards:
./auditbeat setup -c /etc/auditbeat/auditbeat.yml --path.data /var/lib/auditbeat -E "setup.dashboards.directory=/usr/share/auditbeat/kibana"

Run systemctl enable metricbeat and systemctl start metricbeat


***
<br>  



Filebeat:
Official Elastic Documentation can be found [here](https://www.elastic.co/guide/en/beats/filebeat/current/setup-repositories.html)

Installation:



Sudo apt-get update

Sudo apt-get install -y filebeat

In /etc/filebeat/filebeat.yml:
Under filebeat inputs section, set “enabled:” to true
Under filebeat modules section, set “reload.enabled:” to true and uncomment “reload.period:”
Change “setup.dashboards.enabled:” to true
Uncomment the host variable under the Kibana host section. Set the address to the system with Kibana on it.
Make sure the host variable under the Elasticsearch Output section is set to the address of the system with Elasticsearch on it. Uncomment “protocol: https”.
In the Elasticsearch Output section, set the username and password variables to the administrator username and password for elasticsearch for now.
Under the username and password variables, add “ssl.certificate_authorities: ["/etc/elasticsearch/certs/ca/ca.crt"]”
Under the kibana section, add “ssl.certificate_authorities: ["/etc/kibana/certs/ca.crt"]”

Navigate to /usr/share/filebeat/bin

Run the command to test the config:

./filebeat test config -c /etc/filebeat/filebeat.yml  --path.data /var/lib/filebeat
 The result should say “Config OK”





Runt to test the connection:
./filebeat test output -c /etc/filebeat/filebeat.yml  --path.data /var/lib/filebeat
There should be no errors

Runt to setup dashboards:
./filebeat setup -c /etc/filebeat/filebeat.yml  --path.data /var/lib/filebeat -E "setup.dashboards.directory=/usr/share/filebeat/kibana"

Run systemctl enable filebeat and systemctl start filebeat

Allow for System Logs to be read:

nano /etc/filebeat/modules.d/system.yml.disabled 

Under #Syslog, change “enabled:” to  true
Under Authorization logs, change “enabled:” to  true

Rename the file to remove the “.disabled” extension


***
<br>  



Heartbeat:
Official Elastic Documentation can be found [here](https://www.elastic.co/guide/en/beats/heartbeat/current/setup-repositories.html)

Installation:

Sudo apt-get update

Sudo apt-get install -y heartbeat-elastic


In /etc/heartbeat/heartbeat.yml:
Under heartbeat.config.monitors section, set “reload.enabled:” to true and uncomment “reload.period:”
Example monitor config for basic http server shown below:


Example Elastic Rest monitor shown below 


Change “setup.dashboards.enabled:” to true
Uncomment the host variable under the Kibana host section. Set the address to the system with Kibana on it.
Make sure the host variable under the Elasticsearch Output section is set to the address of the system with Elasticsearch on it. Uncomment “protocol: https”.
In the Elasticsearch Output section, set the username and password variables to the administrator username and password for elasticsearch for now.
Under the username and password variables, add “ssl.certificate_authorities: ["/etc/elasticsearch/certs/ca/ca.crt"]”
Under the kibana section, add “ssl.certificate_authorities: ["/etc/kibana/certs/ca.crt"]”

Navigate to /usr/share/filebeat/bin

Run the command to test the config:

./heartbeat test config -c /etc/heartbeat/heartbeat.yml  --path.data /var/lib/heartbeat
 The result should say “Config OK”





Runt to test the connection:
./heartbeat test output -c /etc/heartbeat/heartbeat.yml  --path.data /var/lib/heartbeat
There should be no errors

Runt to setup dashboards:
./heartbeat setup -c /etc/heartbeat/heartbeat.yml  --path.data /var/lib/heartbeat

Run systemctl enable heartbeat-elastic and systemctl start heartbeat-elastic
