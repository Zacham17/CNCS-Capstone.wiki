[<-- Back to Project Replication Page](https://github.com/Zacham17/CNCS-Capstone/wiki/%F0%9F%94%97%E2%9C%8D%EF%B8%8FProject-Replication%E2%9C%8D%EF%B8%8F%F0%9F%94%97)

This page covers the development of a script to parse through the data gathered from Elasticsearch and output important data in a readable format. The following steps were taken to create the parsing script on the Web Server. They outline commands used, and files created/edited. Please note that the steps taken all took place on the Web Server running ubuntu, unless otherwise specified.

❗ IMPORTANT: All steps outlined below are taken from within the python virtual environment. Make sure that you are operating from within the virtual environment before starting.

**Step 2: Make sure you are in the ElasticData directory**
```
cd ~/ElasticData
```

**Step 3: Create the Parsing File**\
The script to parse through the elasticsearch data uses multiple functions to read through the data and then, depending on which index the data came from, analyze it and select the desired information and output it into a file called output.txt in the main directory of the web application.
> ℹ️ You may remember that we made a placeholder output.txt file when setting up the web application

You can use ```nano``` to create and edit the parsing script. Add the code in the file linked below to the parsing script.

**Script to Parse through the data:** [elasticParser.py](https://github.com/Zacham17/CNCS-Capstone/blob/main/Final%20Files/ElasticData/elasticParser.py)

Once you have created and saved the script, running it will output the results into a file called output.txt in the root folder for the django web application. This file is read the web application and output on every page to show the elasticsearch data. Now that you have created the script to query the elastic data, you have completed the replication of this project. For a guide on how to use the scripts and web application, please refer to the [Usage Documentation](https://github.com/Zacham17/CNCS-Capstone/wiki/%F0%9F%94%97%F0%9F%93%96Usage-Documentation%F0%9F%93%96%F0%9F%94%97).
