[<-- Back to Project Replication Page](https://github.com/Zacham17/CNCS-Capstone/wiki/%F0%9F%94%97%E2%9C%8D%EF%B8%8FProject-Replication%E2%9C%8D%EF%B8%8F%F0%9F%94%97)

The following guide will outline how to install Elasticsearch, Kibana, and Logstash, for this project, and configure them to use self signed certificates. This guide will also contain the steps to set up the use of self-signed certificates on the elastic stack.

# Elasticsearch Installation:
Official Elastic Documentation found [here](https://www.elastic.co/guide/en/elasticsearch/reference/8.10/deb.html)

The following steps were taken to install Elasticsearch on the Elastic Stack Server. They outline commands used to install and configure Elasticsearch. Please note that the commands were all run on the Elastic Stack Server running ubuntu.

**Step 1. Update the system:**
```
sudo apt get update
```
<br>  

**Step 2. Download the required keys from the elastic servers:**
```
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo gpg --dearmor -o /usr/share/keyrings/elasticsearch-keyring.gpg
```
<br>  

**Step 3. Install required packages for elasticsearch:**
```
sudo apt-get install apt-transport-https
```
<br>  

**Step 4. Save the repository definition to "/etc/apt/sources.list.d/elastic-8.x.list":**
```
echo "deb [signed-by=/usr/share/keyrings/elasticsearch-keyring.gpg] https://artifacts.elastic.co/packages/8.x/apt stable main" | sudo tee /etc/apt/sources.list.d/elastic-8.x.list
```
<br>  

**Step 5. Update packages again and Install Elasticsearch:**
```
sudo apt-get update && sudo apt-get install elasticsearch
```
💡 NOTE: The default user for elasticsearch is "elastic". When you install elasticsearch, you are given a password. Remember this password for later.
<br>  


**Step 6. Change the active user to root:**
```
sudo -i
```
<br>  

**Step 7. Change the the /etc/elasticsearch directory:**\
💡 This directory should have been created automatically when elasticsearch was installed. This directory is where the elasticsearch configuration file is located.
```
cd /etc/elasticsearch
```
<br>  

**Step 8. Edit the elasticsearch configuration:**
```
nano elasticsearch.yml
```

Change/uncomment options shown below:
```
	Cluster.name: capstone
	network.host: ELASTICSEARCH_HOST_IP
	Http.port: 9200
```
Save and close the file.
<br>  

**Step 9. Change the working directory:**\
💡 The /usr/share/elasticsearch/bin/ directory contains scripts to generate self-signed certificates. We will be using such scripts in the following steps.
```
cd /usr/share/elasticsearch/bin/
```
<br>  

**Step 10. Generate certificate authority certificates:**
```
./elasticsearch-certutil ca --pem --out /etc/elasticsearch/certs/ca.zip
```
<br>  

**Step 11. Change the the certs directory for elasticsearch:**
```
cd /etc/elasticsearch/certs/
```
<br>  

**Step 12. Install the zip program if not already installed:**
```
apt-get install -y zip
```
<br>  

**Step 13. Unzip the created zip archive that was created from the certificate generation command:**
```
unzip ca.zip
```
<br>  

**Step 14. Change the working directory:**
``` 
cd /usr/share/elasticsearch/bin
```
<br>  

**Step 15: Create Elasticsearch Certificates(Execute each line individually):**
```
./elasticsearch-certutil cert \
> --out /etc/elasticsearch/certs/elastic.zip \
> --name elastic \
> --ca-cert /etc/elasticsearch/certs/ca/ca.crt \
> --ca-key /etc/elasticsearch/certs/ca/ca.key \
> --dns 192.168.229.137 \
> --ip 192.168.229.137 \
> --pem
```
<br>  

**Step 16. Change directory:**
```
cd /etc/elasticsearch/certs/
```
<br>  

**Step 17. Unzip the newly created ZIP archive:**
```
unzip elastic.zip
```
<br>  

**Step 18. Change Directory**
```
cd /etc/elasticsearch
```
<br>  

**Step 19. Edit elasticsearch configuration:**
```
nano elasticsearch.yml
```
Change the following options to be the following:
```
xpack.security.http.ssl:
  enabled: true
  certificate: certs/elastic/elastic.crt
  key: certs/elastic/elastic.key
  certificate_authorities: certs/ca/ca.crt
```
💡 These options specify which certificates the elasticsearch service will use.
Save and close the file
<br>  


**Step 20. Change permissions of /etc/elasticsearch directory:**
```
chown -R elasticsearch:elasticsearch .
```
💡 This allows the elasticsearch service to own and access the directory.
<br>  

**Step 21. Enable, Start, and check the status of Elasticsearch**
```
Systemctl enable elasticsearch
```
```
Systemctl start elasticsearch
```
```
Systemctl status elasticsearch
```
💡 If successful, the output of the elasticsearch status check should show the service as "Active".
<br>  


### Manually Reset the Elastic Password:
The following steps outline how to manually reset the password used to access the elasticsearch service. This can also be done from within the web portal that we will set up later, but this is a surefire method of changing the password.

**Step 1. Change directory:**\
💡 Note: Before running the following commands, make sure you are sill the root user.
```
cd /usr/share/elasticsearch/bin/
```
<br>  

**Step 2. Run command to reset the password and follow the prompts**
```
./elasticsearch-reset-password -i -u elastic --url https://ELASTIC_HOST_IP:9200
```
⚠️NOTE: Do NOT put “$” in a password for elastic. For some reason this will make future steps more difficult/impossible when adding other elastic services.
<br>  

**Step 3. Test connection to the elasticsearch service with Curl:**
```
curl -X GET -u elastic:PASSWORD https://ELASTIC_SERVER_IP_ADDRESS_:9200/ --cacert /etc/elasticsearch/certs/ca/ca.crt
```

***

# Kibana Installation:
Official Elastic Kibana Documentation found [here](https://www.elastic.co/guide/en/kibana/8.12/deb.html) 

The following steps were taken to install Kibana on the Elastic Stack Server. They outline commands used to install and configure Kibana. Please note that the commands were all run on the Elastic Stack Server running ubuntu.

**Step 1. Update packages and install kibana:**
```
sudo apt-get update && sudo apt-get install kibana
```
💡 Since we already downloaded the necessary keys and packages for the elastic stack, we don't have to do that again. This is why we can just start installing Kibana.
<br>  

**Step 2. Change the the kibana directory:**
```
cd /etc/kibana
```
<br>  

**Step 3. Edit the Kibana configuration:**
```
nano kibana.yml
```
Now Change/uncomment options as shown below:
```
	Server.port: 5601
	Server.host: “0.0.0.0”
	server.publicBaseUrl: “https://KIBANA_HOST_IP:5601”
```
<br>  

**Step 4. Make a certs directory and move into it:**
```
mkdir certs
```
```
cd certs
```
💡 The current working directory should now be /etc/kibana/certs
<br>  

**Step 5. Make another directory for certificates:**
```
mkdir capstoneCert
```
💡 You can name this directory whatever you like, but make sure you remember the name of the directory when referencing it in configuration files.
<br>  

**Step 6. Change Directory:**
```
cd /usr/share/elasticsearch/bin
```
<br>  

**Step 7. Create Kibana Certificates(Execute each line individually):**
``` 
./elasticsearch-certutil cert \
> --out /etc/kibana/certs/capstoneCert/kibana.zip \
> --name kibana \
> --ca-cert /etc/elasticsearch/certs/ca/ca.crt \
> --ca-key /etc/elasticsearch/certs/ca/ca.key \
> --dns 192.168.229.137 \
> --ip 192.168.229.137 \
> --pem
```
<br>  

**Step 8. Change Directory:**
```
cd /etc/kibana/certs/capstoneCert/
```
<br>  

**Step 9. Extract the created ZIP archive:**
```
unzip kibana.zip
```
<br>  

**Step 10. Change directory:**
```
cd /etc/kibana
```
<br>  

**Step 11. Edit configuration:**
```
nano kibana.yml
```
Now Change/uncomment the options below:
```
server.ssl.enabled: true
server.ssl.certificateAuthorities: ["/etc/elasticsearch/certs/ca/ca.crt"]    
server.ssl.certificate: /etckibana/certs/capstoneCert/kibana/kibana.crt
server.ssl.key: /etc/kibana/certs/capstoneCert/kibana/kibana.crt

elasticsearch.hosts: ["https://192.168.229.137:9200"]
```
💡 These options specify which certificates elasticsearch will use to interact with kibana.
<br>  

**Step 12. Change Directory:**
```
cd /usr/share/elasticsearch/bin/
```
<br>  

**Step 13. Create a kibana token:**
```
./elasticsearch-service-tokens  create elastic/kibana kibana_token
```
❗ IMPORTANT: Save the token that is generated by this command for later
<br>  

**Step 14. Change permissions for the generated tokens:**
```
chown -R elasticsearch:elasticsearch service_tokens 
```
<br>  

**Step 15. Restart Elasticsearch to for configuration changes to take effect.:**
```
systemctl restart elasticsearch
```
<br>  

**Step 16. Test connection again using curl:**
```
curl -X GET -u elastic:PASSWORD https://ELASTIC_SERVER_IP:9200/ --cacert /etc/elasticsearch/certs/ca/ca.crt
```
💡 Replace "PASSWORD" with the password that you set for the elastic user earlier.
<br>  

**Step 17. Change directory:**
```
cd /usr/share/kibana/bin/
```
<br>  


**Step 18. Use the token to create a keystore:**
```
./kibana-keystore add elasticsearch.serviceAccountToken
```
❗ NOTE: When prompted for a token, use the one generated previously that we saved for later.
<br>  

**Step 19. Change directory:**
```
cd /etc/kibana
```
<br>  

**Step 20. Edit kibana configuration:**
```
nano kibana.yml
```
Now Change/uncomment the following options:
```
elasticsearch.ssl.certificateAuthorities: [ "/etc/elasticsearch/certs/ca.crt"]
	elasticsearch.ssl.verificationMode: full
```
<br>  

**Step 21. Edit permissions of the /etc/kibana directory to give the kibana user access:**
```
chown -R kibana:kibana ./
```
<br>  

**Step 22. Enable, start, and check the status of kibana:**
```
systemctl enable kibana
```
```
systemctl start kibana
```
```
systemctl status kibana
```
💡 If successful, the output of the Kibana status check should show the service as "Active".

***

# Logstash Installation:
Official Elastic Logstash Documentation found [here](https://www.elastic.co/guide/en/logstash/current/installing-logstash.html)

The following steps were taken to install Logstash on the Elastic Stack Server. They outline commands used to install Logstash. We will not be fully configuring Logstash for this project, as it is not a necessary component to demonstrate the functionality and purpose of the project. Please note that the commands outlined below were all run on the Elastic Stack Server running ubuntu.


**Step 1. Update packages and install logstash:**
```
sudo apt-get update && sudo apt-get install logstash
```
<br>  

**Step 2. Enable and start logstash:**
```
sudo systemctl enable logstash
```
```
Sudo systemctl start logstash
````

### End Notes:
Congratulations! You've completed the first portion of replicating this project. You can move onto the next stage of the Elastic Stack Configuration on the [Project Replication Page](https://github.com/Zacham17/CNCS-Capstone/wiki/%F0%9F%94%97%E2%9C%8D%EF%B8%8FProject-Replication%E2%9C%8D%EF%B8%8F%F0%9F%94%97). 