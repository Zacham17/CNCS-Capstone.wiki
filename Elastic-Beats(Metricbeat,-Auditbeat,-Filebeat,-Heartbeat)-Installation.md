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
Official Elastic Documentation can be found [here](https://www.elastic.co/guide/en/beats/auditbeat/current/setup-repositories.html). Official documentation for metricbeat integration is [here](https://www.elastic.co/guide/en/beats/auditbeat/current/monitoring-metricbeat-collection.html#:~:text=Install%20Metricbeat%20on%20the%20same,beat%2Dxpack%20module%20in%20Metricbeat)

The following steps outline the installation and configuration of Metricbeat on a system that already has elasticsearch and kibana installed.

1. Update packages:
```
sudo apt-get update
```
<br>  

2. Install Auditbeat:
```
sudo apt-get install -y auditbeat
```
<br>  

3. Change directory:
```
cd /etc/auditbeat
```
<br>  

4. Edit the configuration:
```
nano auditbeat.yml
```
- Change “setup.dashboards.enabled:” to true
- Change “state.period:” to 5m
- Uncomment the host variable under the Kibana host section. Set the address to the system with Kibana on it.
- Make sure the host variable under the Elasticsearch Output section is set to the address of the system with Elasticsearch on it. Uncomment “protocol: https”.
- In the Elasticsearch Output section, set the username and password variables to the administrator username and password for elasticsearch for now.
- Under the username and password variables, add “ssl.certificate_authorities: ["/etc/elasticsearch/certs/ca/ca.crt"]”
- Under the kibana section, add “ssl.certificate_authorities: ["/etc/kibana/certs/ca.crt"]”

5. Change Directory: 
```
/usr/share/auditbeat/bin
```
<br>  

6. Test the configuration:
```
./auditbeat test config -c /etc/auditbeat/auditbeat.yml  --path.data /var/lib/auditbeat
``` 
The result should say “Config OK”
<br>  

7. Test the connection:
```
./auditbeat test output -c /etc/auditbeat/auditbeat.yml  --path.data /var/lib/auditbeat
```
There should be no errors
<br>  

8. Setup dashboards:
```
./auditbeat setup -c /etc/auditbeat/auditbeat.yml --path.data /var/lib/auditbeat -E "setup.dashboards.directory=/usr/share/auditbeat/kibana"
```
<br>  

9. Enable and start auditbeat 
```
systemctl enable metricbeat
```
```
systemctl start metricbeat
```
<br>  


***
<br>  



# Filebeat:
Official Elastic Documentation can be found [here](https://www.elastic.co/guide/en/beats/filebeat/current/setup-repositories.html)


1. Update packages:
```
sudo apt-get update
```
<br>  

2. Install filebeat
```
sudo apt-get install -y filebeat
```
<br>  

3. Change Directory:
```
cd /etc/filebeat
```
<br>  

4. Edit configuration:
``` 
nano filebeat.yml:
```
- Under filebeat inputs section, set “enabled:” to true
- Under filebeat modules section, set “reload.enabled:” to true and uncomment “reload.period:”
- Change “setup.dashboards.enabled:” to true
- Uncomment the host variable under the Kibana host section. Set the address to the system with Kibana on it.
- Make sure the host variable under the Elasticsearch Output section is set to the address of the system with Elasticsearch on it. Uncomment “protocol: https”.
- In the Elasticsearch Output section, set the username and password variables to the administrator username and password for elasticsearch for now.
- Under the username and password variables, add “ssl.certificate_authorities: ["/etc/elasticsearch/certs/ca/ca.crt"]”
- Under the kibana section, add “ssl.certificate_authorities: ["/etc/kibana/certs/ca.crt"]”
<br>  

5. Change directory:
```
cd /usr/share/filebeat/bin
```
<br>  

6. Test the configuration:
```
./filebeat test config -c /etc/filebeat/filebeat.yml  --path.data /var/lib/filebeat
``` 
The result should say “Config OK”
<br>  

7. Test the connection:
```
./filebeat test output -c /etc/filebeat/filebeat.yml  --path.data /var/lib/filebeat
```
There should be no errors
<br>  

8. Setup dashboards:
```
./filebeat setup -c /etc/filebeat/filebeat.yml  --path.data /var/lib/filebeat -E "setup.dashboards.directory=/usr/share/filebeat/kibana"
```
<br>  

9. Enable and start filebeat:
```
 systemctl enable filebeat
```
```
systemctl start filebeat
```
<br>  

## Allow for System Logs to be read:

1. Edit configuration
```
nano /etc/filebeat/modules.d/system.yml.disabled 
```
- Under #Syslog, change “enabled:” to  true
- Under Authorization logs, change “enabled:” to  true
Save and close the file.
<br>  

2. Rename the system.yml.disabled file to remove the “.disabled” extension(system.yml)



***
<br>  


# Heartbeat:
Official Elastic Documentation can be found [here](https://www.elastic.co/guide/en/beats/heartbeat/current/setup-repositories.html)


1. Update packages:
```
sudo apt-get update
```
<br>  

2. Install heatbeat
```
sudo apt-get install -y heartbeat-elastic
```
<br>  

3. Change directory:
```
cd /etc/heartbear
```
<br>  

4. Edit configuration:
```
nano heartbeat.yml
```
- Under heartbeat.config.monitors section, set “reload.enabled:” to true and uncomment “reload.period:”
- Example monitor config for basic http server shown below:  
![image](https://github.com/Zacham17/CNCS-Capstone/assets/70924115/4d218cdd-3b93-4fb6-8ccd-fd8970ea9e0b)
<br>  

- Example Elastic Rest monitor shown below:  
![image](https://github.com/Zacham17/CNCS-Capstone/assets/70924115/47f3abeb-cb1f-428c-874f-dcef1fa281d7)
<br>  

- Change “setup.dashboards.enabled:” to true
- Uncomment the host variable under the Kibana host section. Set the address to the system with Kibana on it.
- Make sure the host variable under the Elasticsearch Output section is set to the address of the system with Elasticsearch on it. Uncomment “protocol: https”.
- In the Elasticsearch Output section, set the username and password variables to the administrator username and password for elasticsearch for now.
- Under the username and password variables, add “ssl.certificate_authorities: ["/etc/elasticsearch/certs/ca/ca.crt"]”
- Under the kibana section, add “ssl.certificate_authorities: ["/etc/kibana/certs/ca.crt"]”

5. Change Directory:
```
/usr/share/filebeat/bin
```
<br>  

6. Test the config:
```
./heartbeat test config -c /etc/heartbeat/heartbeat.yml  --path.data /var/lib/heartbeat
```
 The result should say “Config OK”
<br>  

7. Test the connection:
```
./heartbeat test output -c /etc/heartbeat/heartbeat.yml  --path.data /var/lib/heartbeat
```
There should be no errors.
<br>  

8. Setup heartbeat monitors:
```
./heartbeat setup -c /etc/heartbeat/heartbeat.yml  --path.data /var/lib/heartbeat
```
<br>  

9. Enable and start heartbeat:
```
systemctl enable heartbeat-elastic
```
```
systemctl start heartbeat-elastic
```