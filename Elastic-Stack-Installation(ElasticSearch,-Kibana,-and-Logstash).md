[<-- Back to Sprint 1 Main Page](https://github.com/Zacham17/CNCS-Capstone/wiki/Capstone-Implementation-%E2%80%90-Sprint-1)

The following guide will outline how to install Elasticsearch, Kibana, and Logstash, and configure them to use self signed certificates.

# Elasticsearch Installation:
Official Elastic Documentation found [here](https://www.elastic.co/guide/en/elasticsearch/reference/8.10/deb.html)

The following steps were taken to install Elasticsearch in Linux:

**1. Update the system:**
```
sudo apt get update
```
<br>  

**2. Download the required keys:**
```
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo gpg --dearmor -o /usr/share/keyrings/elasticsearch-keyring.gpg
```
<br>  

**3. Install required packaged:**
```
sudo apt-get install apt-transport-https
```
<br>  

**4. Save the repository definition to "/etc/apt/sources.list.d/elastic-8.x.list":**
```
echo "deb [signed-by=/usr/share/keyrings/elasticsearch-keyring.gpg] https://artifacts.elastic.co/packages/8.x/apt stable main" | sudo tee /etc/apt/sources.list.d/elastic-8.x.list
```
<br>  

**5. Update again and Install Elasticsearch:**
```
sudo apt-get update && sudo apt-get install elasticsearch
```
NOTE: The default user for elasticsearch is "elastic". When you install elasticsearch, you are given a password. Remember this password for later.
<br>  

**6. Change to root:**
```
sudo -i
```
<br>  

**7. Change directory:**
```
cd /etc/elasticsearch
```
<br>  

**8. Edit configuration:**
```
nano elasticsearch.yml
```

Change/uncomment options shown below:
```
	Cluster.name: capstone
	network.host: ELASTICSEARCH_HOST_IP
	Http.port: 9200
```
Close and save the file
<br>  

**9. Change directory:**
```
cd /usr/share/elasticsearch/bin/
```
<br>  

**10. Generate certificate authority certificates:**
```
./elasticsearch-certutil ca --pem --out /etc/elasticsearch/certs/ca.zip
```
<br>  

**11. Change directory:**
```
cd /etc/elasticsearch/certs/
```
<br>  

**12. Install zip program:**
```
apt-get install -y zip
```
<br>  

**13. Unzip the created archive:**
```
unzip ca.zip
```
<br>  

**14. Change directory:**
``` 
cd /usr/share/elasticsearch/bin
```
<br>  

**15: Create Elasticsearch Certificates(Execute each line individually):**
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

**16. Change directory:**
```
cd /etc/elasticsearch/certs/
```
<br>  

**17. Unzip the created archive:**
```
Unzip elastic.zip
```
<br>  

**18. Change Directory**
```
cd /etc/elasticsearch
```
<br>  

**19. Edit configuration:**
```
nano elasticsearch.yml
```
Change the following options:
```
xpack.security.http.ssl:
  enabled: true
  certificate: certs/elastic/elastic.crt
  key: certs/elastic/elastic.key
  certificate_authorities: certs/ca/ca.crt
```
Save and close the file
<br>  


**20. Change permissions of /etc/elasticsearch directory:**
```
chown -R elasticsearch:elasticsearch .
```
<br>  

**21. Enable, Start, and check the status of Elasticsearch**
```
Systemctl enable elasticsearch
```
```
Systemctl start elasticsearch
```
```
Systemctl status elasticsearch
```
<br>  


### To Manually reset Elastic Password:

**1. Change directory:**
```
cd /usr/share/elasticsearch/bin/
```
<br>  

**2. Run command to reset the password and follow the prompts**
```
./elasticsearch-reset-password -i -u elastic --url https://ELASTIC_HOST_IP:9200
```
NOTE: Do NOT put “$” in a password for elastic. For some reason this will make future steps more difficult/impossible.
<br>  

**3. Test with Curl:**
```
curl -X GET -u elastic:PASSWORD https://192.168.229.137:9200/ --cacert /etc/elasticsearch/certs/ca/ca.crt
```

***

# Kibana Installation:
Official Elastic Kibana Documentation found [here](https://www.elastic.co/guide/en/kibana/8.12/deb.html) 

The following steps were taken to install Kibana in Linux:

**1. Update packages and install kibana:**
```
sudo apt-get update && sudo apt-get install kibana
```
<br>  

**2. Change directory:**
```
cd /etc/kibana
```
<br>  

**3. Edit configuration:**
```
nano kibana.yml
```
Change/uncomment options as shown below:
```
	Server.port: 5601
	Server.host: “0.0.0.0”
	server.publicBaseUrl: “https://KIBANA_HOST_IP:5601”
```
<br>  

**4. Make a certs directory and move into it:**
```
mkdir certs
```
```
cd certs
```
<br>  

**5. Make another directory for certificates:**
```
mkdir capstoneCert
```
<br>  

**6. Change Directory:**
```
cd /usr/share/elasticsearch/bin
```
<br>  

**7. Create Kibana Certificates(Execute each line individually):**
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

**8. Change Directory:**
```
cd /etc/kibana/certs/capstoneCert/
```
<br>  

**9. Extract the created archive:**
```
unzip kibana.zip
```
<br>  

**10. Change directory:**
```
cd /etc/kibana
```
<br>  

**11. Edit configuration:**
```
nano kibana.yml
```
Change/uncomment the options below:
```
server.ssl.enabled: true
server.ssl.certificateAuthorities: ["/etc/elasticsearch/certs/ca/ca.crt"]    
server.ssl.certificate: /etckibana/certs/capstoneCert/kibana/kibana.crt
server.ssl.key: /etc/kibana/certs/capstoneCert/kibana/kibana.crt

elasticsearch.hosts: ["https://192.168.229.137:9200"]
```
<br>  

**12. Change Directory: **
```
cd /usr/share/elasticsearch/bin/
```
<br>  

**13. Created a kibana token:**
```
./elasticsearch-service-tokens  create elastic/kibana kibana_token
```
NOTE: Save the token that is generated by this command for later
<br>  

**14. Change permissions:**
```
chown -R elasticsearch:elasticsearch service_tokens 
```
<br>  

**15. Restart Elasticsearch:**
```
systemctl restart elasticsearch
```
<br>  

**16. Test connection again using curl:**
```
curl -X GET -u elastic:PASSWORD https://192.168.229.137:9200/ --cacert /etc/elasticsearch/certs/ca/ca.crt
```
<br>  

**17. Change directory:**
```
cd /usr/share/kibana/bin/
```
<br>  


**18. Use the token to create the keystore:**
```
./kibana-keystore add elasticsearch.serviceAccountToken
```
NOTE: When prompted for a token, use the one generated previously.
<br>  

**19. Change directory:**
```
cd /etc/kibana
```
<br>  

**20. Change configuration:**
```
nano kibana.yml
```
Change/uncomment the following options:
```
elasticsearch.ssl.certificateAuthorities: [ "/etc/elasticsearch/certs/ca.crt"]
	elasticsearch.ssl.verificationMode: full
```
<br>  

**21. Edit permissions:**
```
chown -R kibana:kibana ./
```
<br>  

**22. Enable, start, and check the status of kibana:**
```
systemctl enable kibana
```
```
systemctl start kibana
```
```
systemctl stayus kibana
```

***

# Logstash Installation:
Official Elastic Logstash Documentation found [here](https://www.elastic.co/guide/en/logstash/current/installing-logstash.html)

The following steps were taken to install Logstash in Linux:

**1. Update packages and install logstash:**
```
sudo apt-get update && sudo apt-get install logstash
```
<br>  

**2. Enable and start logstash:**
```
sudo systemctl enable logstash
```
```
Sudo systemctl start logstash
````