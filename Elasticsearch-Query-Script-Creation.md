[<-- Back to Project Replication Page](https://github.com/Zacham17/CNCS-Capstone/wiki/%F0%9F%94%97%E2%9C%8D%EF%B8%8FProject-Replication%E2%9C%8D%EF%B8%8F%F0%9F%94%97)

This page covers the development of a script to query data collected by Elasticsearch and stored in its indexes. The following steps were taken to create the querying script on the Web Server. They outline commands used, and files created/edited. Please note that the steps taken all took place on the Web Server running ubuntu, unless otherwise specified.

❗ IMPORTANT: All steps outlined below are taken from within the python virtual environment. Make sure that you are operating from within the virtual environment before starting.:

**Step 1: Create a directory to store the query script**
```
mkdir ~/ElasticData
```
<br>  


**Step 2: Move into the new directory**
```
cd ~/ElasticData
```

**Step 3: Transfer the Certificate Authority .crt file to the Web Server**
> ⚠️ IMPORTANT: This step is completed on the Elastic Stack Server.

From the Elastic Stack Server, run the following command:
```
scp /etc/elasticsearch/certs/ca/ca.crt [WEB_USER]@[WEB_SERVER_IP]:/home/[WEB_USER]/ElasticData
```
> ℹ️ Note: Replace "[WEB_USER]" with the user that you have been logged in on the web server as. Replace "[Web_SERVER_IP]" with the IP address of the Web server.
<br>  

**Step 4: Install Python Packages**
> ⚠️ IMPORTANT: This step is completed on the Web Server. Make sure that you are back on the web server in the ~/ElasticData directory.
Run the following commands:
```
python3 -m pip install elasticsearch; python3 -m pip install dateutil
```

**Step 5: Create the Query File**\
For this project, I created different versions of the query file to query for data ranging over different amounts of time. I have one script to query for the data from the past 24 hours, and I have another script to query the data from the past 3 days. To create the files, use the ```nano``` command to open the file editor then you can copy and past the code from either of the files linked below into the created file.

**Script to Query Past 24 Hours of Data:** [queryOneDay.py](https://github.com/Zacham17/CNCS-Capstone/blob/main/Final%20Files/ElasticData/queryOneDay.py)

**Script to Query Past 3 Days of Data:** [queryThreeDays.py](https://github.com/Zacham17/CNCS-Capstone/blob/main/Final%20Files/ElasticData/queryThreeDays.py)

Once you have created and saved the script, running it will output the results into a file called queryData.json. This file is read and parsed by the script made in the next stage. Now that you have created the script to query the elastic data, you can move onto the next stage to create the Elasticsearch Data Parsing Script. The next stage is on the [Project Replication Page](https://github.com/Zacham17/CNCS-Capstone/wiki/%F0%9F%94%97%E2%9C%8D%EF%B8%8FProject-Replication%E2%9C%8D%EF%B8%8F%F0%9F%94%97)
