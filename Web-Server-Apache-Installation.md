[<-- Back to Project Replication Page](https://github.com/Zacham17/CNCS-Capstone/wiki/%F0%9F%94%97%E2%9C%8D%EF%B8%8FProject-Replication%E2%9C%8D%EF%B8%8F%F0%9F%94%97)

In this project, the web server is hosting a basic apache2 server. This apache2 server is going to be monitored by the Elastic Stack(specifically the Heartbeat Monitor Service), to demonstrate how the Elastic Stack represents when services are reported as up and down. This guide explains how to install apache2 on the web server.

The following steps were taken to install Apache2 on the Web Server. They outline commands used to install and configure apache2. Please note that the commands were all run on the Web Server running ubuntu.

**Step 1: Update Packages**
```
sudo apt update
```
<br>  

**Step 2: Install Apache2**
```
sudo apt install apache2
```
<br> 
 
**Step 3: Enable Apache2 to run on startup**
```
sudo systemctl enable apache2
```
<br> 
 
**Step 4: Start the apache2 Service**
```
sudo systemctl start apache2
```
<br> 
 
**Step 5: Make sure Apache is running**
```
sudo systemctl enable apache2
```
💡 NOTE: The output of this command should show the status as active. To test web page functionality of apache, you can open a browser from the Kali Management VM and navigate to ```http://IP_OF_WEB_SERVER```, and you should see the default apache web page.
<br> 

### Next Steps
Apache has now been successfully installed on the Web Server and you can move onto Stage 1 of the Elastic Stack Server - Elastic Stack Configuration section on the [Project Replication Page](https://github.com/Zacham17/CNCS-Capstone/wiki/%F0%9F%94%97%E2%9C%8D%EF%B8%8FProject-Replication%E2%9C%8D%EF%B8%8F%F0%9F%94%97). 