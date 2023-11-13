[<-- Back to Design Project 2 Landing Page](https://github.com/Zacham17/CNCS-Capstone/wiki/Design-Project-2-Complete)<br>
<br>

# Overview
Elastic Stack, previously known as ELK Stack is a collection of services that are used to gather and analyze information that is gathered from systems in order to provide useful statistics and security recommendations. The common components of Elastic Stack are Elasticsearch, Kibana, Logstash, Beats, APM, and Elasticsearch Hadoop. This documentation covers the installation of these components. The order of installation is as follows:

1. Elasticsearch
2. Kibana
3. Logstash
4. Beats
5. APM
6. Elasticsearch Hadoop

***

# Elasticsearch Installation

1. Check for updates:
```
sudo apt update
``` 

2. Download the necessary GPG keys for the installation.
```
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo gpg --dearmor -o /usr/share/keyrings/elasticsearch-keyring.gpg
```

3. Install the apt-transport-https package
```
sudo apt-get install apt-transport-https
```

4. Save the repository definition:
```
echo "deb [signed-by=/usr/share/keyrings/elasticsearch-keyring.gpg] https://artifacts.elastic.co/packages/8.x/apt stable main" | sudo tee /etc/apt/sources.list.d/elastic-8.x.list
```

5. Check for updates again:
```
sudo apt update
```

6. Install elasticsearch
```
sudo apt-get install elasticsearch
```

7. Start and enable the elasticsearch service:
```
sudo /bin/systemctl daemon-reload
sudo /bin/systemctl enable elasticsearch.service
sudo systemctl start elasticsearch.service
```

Now that the initial install of an elastic stack component has been completed, installing the other components is very streamlined and simple. 

***


# Kibana Installation

1. Check for updates:
```
sudo apt update
``` 

2. Install Kibana
```
sudo apt install kibana
```

3. Start and enable the kibana service:
```
sudo systemctl enable kibana
sudo systemctl start kibana
```



***


# Logstash Installation:

1. Check for updates:
```
sudo apt update
``` 

2. Install Logstash
```
sudo apt install logstash
```

3. Start and enable the logstash service:
```
sudo systemctl enable logstash.service
sudo systemctl start logstash.service
```

NOTE: This page is currently in progress and will continue to be updated as the project progresses.