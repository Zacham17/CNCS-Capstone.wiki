[<-- Back to Project Replication Page](https://github.com/Zacham17/CNCS-Capstone/wiki/%F0%9F%94%97%E2%9C%8D%EF%B8%8FProject-Replication%E2%9C%8D%EF%B8%8F%F0%9F%94%97)

Django is a web application framework that can be used to develop and host web applications. In this project it is used to develop and host the ticketing system web interface and incorporate the SIEM integration. It also comes with a SQLite database built in, which makes the ticketing system easy to implement by default. The following steps explain how to install Django on an Ubuntu Server.

The following steps were taken to install Django on the Web Server. They outline commands used to install and configure Metricbeat. Please note that the commands were all run on the Web Server running ubuntu.

**Step 1. Update Packages**
```
sudo apt update
```

**Step 2. Check Python Version**
```
python3 -V
```

**Step 3. Install pip and venv for the appropriate python version(the example is for python 3)** 
```
sudo apt install python3-pip python3-venv
```

**Step 4. Create Virtual Environment Location**
```
mkdir ~/ticketingSystemSite
cd ~/ticketingSystemSite
```

**Step 5. Create the virtual environment:**
```
python3 -m venv my_env
```

**Step 6. Activate the environment:**
```
source my_env/bin/activate
```

**Step 7. Install Django from within the active virtual environment:**
```
pip install django
```

You have now officially installed Django on the Web server. Please move on to Stage 2 of Django Ticketing System Web Application Development on the [Project Replication Page](https://github.com/Zacham17/CNCS-Capstone/wiki/%F0%9F%94%97%E2%9C%8D%EF%B8%8FProject-Replication%E2%9C%8D%EF%B8%8F%F0%9F%94%97) to set up Django application to host the ticketing system web application. 
