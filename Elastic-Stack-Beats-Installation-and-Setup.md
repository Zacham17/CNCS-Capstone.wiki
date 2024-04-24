[<-- Back to Project Replication Page](https://github.com/Zacham17/CNCS-Capstone/wiki/%F0%9F%94%97%E2%9C%8D%EF%B8%8FProject-Replication%E2%9C%8D%EF%B8%8F%F0%9F%94%97)

The following guide outlines how to install Metricbeat, Auditbeat, Heartbeat, and Filebeat for elasticsearch on the Elastic Stack server, for this project. The beats were installed in the following order:

**1.** [Metricbeat](https://github.com/Zacham17/CNCS-Capstone/wiki/Elastic-Stack-Beats-Installation-and-Setup#metricbeat)\
**2.** [Auditbeat](https://github.com/Zacham17/CNCS-Capstone/wiki/Elastic-Stack-Beats-Installation-and-Setup#auditbeat)\
**3.** [Filebeat](https://github.com/Zacham17/CNCS-Capstone/wiki/Elastic-Stack-Beats-Installation-and-Setup#filebeat)\
**4.** [Heartbeat](https://github.com/Zacham17/CNCS-Capstone/wiki/Elastic-Stack-Beats-Installation-and-Setup#heartbeat)

# Metricbeat:
Official Elastic Documentation for Metricbeat can be found [here](https://www.elastic.co/guide/en/beats/metricbeat/current/setup-repositories.html)

The following steps were taken to install Metricbeat on the Elastic Stack Server. They outline commands used to install and configure Metricbeat. Please note that the commands were all run on the Elastic Stack Server running ubuntu.

⚠️The following steps outline the installation and configuration of Metricbeat on a system that already has elasticsearch installed. If you haven't completed stage 1 of the Elastic Stack Configuration, please do so before moving forward.

**Step 1. Update System Packages:**
```
sudo apt-get update
```
<br>  

**Step 2. Install Metricbeat:**
```
sudo apt-get install -y metricbeat
```
<br>  

**Step 3. Change to the metricbeat directory:**
```
cd /etc/metricbeat
```
<br>  

**Step 4. Edit metricbeat configuration:**
```
nano metricbeat.yml
```
Make the following configuration changes within the metricbeat.yml file:
- Set “reload.enabled” to true
- Change “setup.dashboards.enabled:” to true
- Uncomment the host variable under the Kibana host section. Set the address to the system with Kibana on it.
- Make sure the host variable under the Elasticsearch Output section is set to the address of the system with Elasticsearch on it. Uncomment “protocol: https”
- In the Elasticsearch Output section, set the username and password variables to the administrator username and password for elasticsearch for now.
- Under the username and password variables, add “ssl.certificate_authorities: ["/etc/elasticsearch/certs/ca/ca.crt"]”
- Under the kibana section, add “ssl.certificate_authorities: ["/etc/kibana/certs/ca.crt"]”
<br>  

**Step 5. Change directory:**
```
cd /usr/share/metricbeat/bin/
```
<br>  

**Step 6. Test the configuration**
```
./metricbeat test config -c /etc/metricbeat/metricbeat.yml --path.data /var/lib/metricbeat
``` 
💡 The result of the command should say “Config OK”
<br>  


**Step 7. Test the connection connection:**
```
./metricbeat test output -c /etc/metricbeat/metricbeat.yml --path.data /var/lib/metricbeat
```
💡 There should be no errors when the command is run.
<br>  

**Step 8. Setup the dashboards:**
```
./metricbeat setup -c /etc/metricbeat/metricbeat.yml --path.data /var/lib/metricbeat -E "setup.dashboards.directory=/usr/share/metricbeat/kibana" 
```
💡 This sets up a kibana dashboard for metricbeat
<br>  

**Step 9. Enable and start metricbeat**
```
systemctl enable metricbeat
```
```
systemctl start metricbeat
```


***
<br>  


# Auditbeat:
Official Elastic Documentation can be found [here](https://www.elastic.co/guide/en/beats/auditbeat/current/setup-repositories.html). 

The following steps were taken to install Auditbeat on the Elastic Stack Server. They outline commands used to install and configure Auditbeat. Please note that the commands were all run on the Elastic Stack Server running ubuntu.

⚠️The following steps outline the installation and configuration of Auditbeat on a system that already has elasticsearch installed. If you haven't completed stage 1 of the Elastic Stack Configuration, please do so before moving forward.

**Step 1. Make sure packages are up to date:**
```
sudo apt-get update
```
<br>  

**Step 2. Install Auditbeat:**
```
sudo apt-get install -y auditbeat
```
<br>  

**Step 3. Change to the auditbeat directory:**
```
cd /etc/auditbeat
```
<br>  

**Step 4. Edit the configuration:**
```
nano auditbeat.yml
```
Make the following configuration changes within the auditbeat.yml file:
- Change “setup.dashboards.enabled:” to true
- Change “state.period:” to 5m
- Uncomment the host variable under the Kibana host section. Set the address to the system with Kibana on it.
- Make sure the host variable under the Elasticsearch Output section is set to the address of the system with Elasticsearch on it. Uncomment “protocol: https”.
- In the Elasticsearch Output section, set the username and password variables to the administrator username and password for elasticsearch for now.
- Under the username and password variables, add “ssl.certificate_authorities: ["/etc/elasticsearch/certs/ca/ca.crt"]”
- Under the kibana section, add “ssl.certificate_authorities: ["/etc/kibana/certs/ca.crt"]”

**Step 5. Change Directory:**
```
/usr/share/auditbeat/bin
```
<br>  

**Step 6. Test the configuration:**
```
./auditbeat test config -c /etc/auditbeat/auditbeat.yml  --path.data /var/lib/auditbeat
``` 
💡 The result should say “Config OK”
<br>  

**Step 7. Test the connection:**
```
./auditbeat test output -c /etc/auditbeat/auditbeat.yml  --path.data /var/lib/auditbeat
```
💡 There should be no errors when running the command.
<br>  

**Step 8. Setup dashboards:**
```
./auditbeat setup -c /etc/auditbeat/auditbeat.yml --path.data /var/lib/auditbeat -E "setup.dashboards.directory=/usr/share/auditbeat/kibana"
```
<br>  

**Step 9. Enable and start auditbeat**
```
systemctl enable auditbeat
```
```
systemctl start auditbeat
```
<br>  


***
<br>  



# Filebeat:
Official Elastic Documentation can be found [here](https://www.elastic.co/guide/en/beats/filebeat/current/setup-repositories.html)

The following steps were taken to install Filebeat on the Elastic Stack Server. They outline commands used to install and configure Filebeat. Please note that the commands were all run on the Elastic Stack Server running ubuntu.

⚠️The following steps outline the installation and configuration of Filebeat on a system that already has elasticsearch installed. If you haven't completed stage 1 of the Elastic Stack Configuration, please do so before moving forward.

**Step 1. Update packages:**
```
sudo apt-get update
```
<br>  

**Step 2. Install filebeat**
```
sudo apt-get install -y filebeat
```
<br>  

**Step 3. Change Directory:**
```
cd /etc/filebeat
```
<br>  

**Step 4. Edit filebeat configuration:**
``` 
nano filebeat.yml:
```
Make the following configuration changes within the filebeat.yml file:
- Under filebeat inputs section, set “enabled:” to true
- Under filebeat modules section, set “reload.enabled:” to true and uncomment “reload.period:”
- Change “setup.dashboards.enabled:” to true
- Uncomment the host variable under the Kibana host section. Set the address to the system with Kibana on it.
- Make sure the host variable under the Elasticsearch Output section is set to the address of the system with Elasticsearch on it. Uncomment “protocol: https”.
- In the Elasticsearch Output section, set the username and password variables to the administrator username and password for elasticsearch for now.
- Under the username and password variables, add “ssl.certificate_authorities: ["/etc/elasticsearch/certs/ca/ca.crt"]”
- Under the kibana section, add “ssl.certificate_authorities: ["/etc/kibana/certs/ca.crt"]”
<br>  

**Step 5. Change directory:**
```
cd /usr/share/filebeat/bin
```
<br>  

**Step 6. Test the configuration:**
```
./filebeat test config -c /etc/filebeat/filebeat.yml  --path.data /var/lib/filebeat
``` 
💡 The result should say “Config OK”
<br>  

**Step 7. Test the connection:**
```
./filebeat test output -c /etc/filebeat/filebeat.yml  --path.data /var/lib/filebeat
```
💡 There should be no errors when running the command
<br>  

**Step 8. Setup dashboards for filebeat:**
```
./filebeat setup -c /etc/filebeat/filebeat.yml  --path.data /var/lib/filebeat -E "setup.dashboards.directory=/usr/share/filebeat/kibana"
```
<br>  

**Step 9. Enable and start filebeat:**
```
 systemctl enable filebeat
```
```
systemctl start filebeat
```
<br>  

## Allow for System Logs to be read:
Filebeat requires some additional configuration in order to gather information from logs. For this project, filebeat is configured to gather information from system logs. The following steps outline this configuration

**Step 1. Edit configuration**
```
nano /etc/filebeat/modules.d/system.yml.disabled 
```
Make the following configuration changes to system.yml.disabled.
- Under #Syslog, change “enabled:” to  true
- Under Authorization logs, change “enabled:” to  true
Save and close the file.
<br>  

**Step 2. Rename the system.yml.disabled file to remove the “.disabled” extension(system.yml)**
```
mv /etc/filebeat/modules.d/system.yml.disabled /etc/filebeat/modules.d/system.yml
```
💡 This step tells filebeat to apply the system.yml configuration when it is run.

***
<br>  


# Heartbeat:
Official Elastic Documentation can be found [here](https://www.elastic.co/guide/en/beats/heartbeat/current/setup-repositories.html)

The following steps were taken to install heartbeat on the Elastic Stack Server. They outline commands used to install and configure heartbeat. Please note that the commands were all run on the Elastic Stack Server running ubuntu.

⚠️The following steps outline the installation and configuration of heartbeat on a system that already has elasticsearch installed. If you haven't completed stage 1 of the Elastic Stack Configuration, please do so before moving forward.

**Step 1. Update packages:**
```
sudo apt-get update
```
<br>  

**Step 2. Install heartbeat**
```
sudo apt-get install -y heartbeat-elastic
```
<br>  

**Step 3. Change directory:**
```
cd /etc/heartbear
```
<br>  

**Step 4. Edit configuration:**
```
nano heartbeat.yml
```
Make the following changes to the heartbeat.yml file:
- Under heartbeat.config.monitors section, set “reload.enabled:” to true and uncomment “reload.period:”
- Change the monitor config according to this example monitor config for basic http server shown below:  
![image](https://github.com/Zacham17/CNCS-Capstone/assets/70924115/4d218cdd-3b93-4fb6-8ccd-fd8970ea9e0b)
<br>  

- Change the elastic rest monitor configuration according to the example Elastic Rest monitor shown below:  
![image](https://github.com/Zacham17/CNCS-Capstone/assets/70924115/47f3abeb-cb1f-428c-874f-dcef1fa281d7)
<br>  

Continue to make following changes to the heartbeat.yml file:
- Change “setup.dashboards.enabled:” to true
- Uncomment the host variable under the Kibana host section. Set the address to the system with Kibana on it.
- Make sure the host variable under the Elasticsearch Output section is set to the address of the system with Elasticsearch on it. Uncomment “protocol: https”.
- In the Elasticsearch Output section, set the username and password variables to the administrator username and password for elasticsearch for now.
- Under the username and password variables, add “ssl.certificate_authorities: ["/etc/elasticsearch/certs/ca/ca.crt"]”
- Under the kibana section, add “ssl.certificate_authorities: ["/etc/kibana/certs/ca.crt"]”

Save and close the configuration file.

**Step 5. Change Directory:**
```
/usr/share/filebeat/bin
```
<br>  

**Step 6. Test the config:**
```
./heartbeat test config -c /etc/heartbeat/heartbeat.yml  --path.data /var/lib/heartbeat
```
💡 The result should say “Config OK”
<br>  

** Step 7. Test the connection:**
```
./heartbeat test output -c /etc/heartbeat/heartbeat.yml  --path.data /var/lib/heartbeat
```
💡 There should be no errors when running the command.
<br>  

**Step 8. Setup heartbeat monitors:**
```
./heartbeat setup -c /etc/heartbeat/heartbeat.yml  --path.data /var/lib/heartbeat
```
<br>  

**Step 9. Enable and start heartbeat:**
```
systemctl enable heartbeat-elastic
```
```
systemctl start heartbeat-elastic
```

### End Notes:
Congratulations! You've completed the second portion of replicating this project by installing beats. You can move onto the next main step of the project, for Django setup and configuration, on the [Project Replication Page](https://github.com/Zacham17/CNCS-Capstone/wiki/%F0%9F%94%97%E2%9C%8D%EF%B8%8FProject-Replication%E2%9C%8D%EF%B8%8F%F0%9F%94%97). 