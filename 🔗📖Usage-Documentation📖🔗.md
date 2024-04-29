[<-- Back to Wiki Main Page](https://github.com/Zacham17/CNCS-Capstone/wiki)

This page explains how to operate the finished product for this capstone project. If you would like to replicate this project and test out its features, you can find instructions on how to do so [here](https://github.com/Zacham17/CNCS-Capstone/wiki/%F0%9F%94%97%E2%9C%8D%EF%B8%8FProject-Replication%E2%9C%8D%EF%B8%8F%F0%9F%94%97).

Below, you can find the instructions for how to use the developed ticketing system with SIEM integration using the elastic stack.

## Making Sure Everything is Running
If you followed the guide to set up the capstone project, all the services that we configured should be running, except Apache2, which we do not want to be running yet. At this point, the ticketing system site may also not be running, which is okay as we will start it in this guide. Make sure that all services that we set up(except apache2) are running on the web server and elastic stack server. This can be done using the command format below:
```
systemctl status [SERVICE_NAME]
```
> 💡 Note: Replace [SERVICE_NAME] with the name of the service you want to check the status of.
The results of that command should show the service as active. If it does not, then run the command to start the service:
```
systemctl start [SERVICE_NAME]
```
Once everything is running, move on to the next step.

## Viewing the Ticketing System with SIEM Integration
**Step 1: Start the Web Application:**\
On the web server, run make sure you are in the python virtual environment by using ```cd ~/ticketingSystemTest/; source my_env/bin/activate```. Then change into the web application directory using ```cd ~/ticketingSystemTest/ticketSite```. Finally, run the command below to start the web application on port 8000:
```
python3 manage.py runserver [WEB_SERVER_IP]:8000
```
> 💡 Note: Replace [WEB_SERVER_IP] with the IP address of the web server.
You can stop the web application anytime by using Ctrl + C.

**Step 2: Navigate to the ticketing system website**\
In a browser on the management system, navigate to ```http://[WEB_SERVER_IP]:8000```. This should pull up the main page for the ticketing system, similar to what is seen in the screenshot below:\
![image](https://github.com/Zacham17/CNCS-Capstone/assets/70924115/9248512b-2126-4842-a666-bfa2ced0501f)

**Step 3: Adding Tickets**\
To add tickets to the website, you can navigate to the admin panel by clicking "Admin Site" in the top right of the page.  The login information was set when installing and configuring the Django application. In the admin panel, you can add tickets to the website.

**Step 4: Viewing Dashboards**\
To view the embedded Kibana dashboards, click on the "Show Kibana Dashboards" button. This will open a sliding window with options to view each embedded dashboard. The screenshot below shows the embedded heartbeat dashboard:\
![image](https://github.com/Zacham17/CNCS-Capstone/assets/70924115/42da4540-70e1-40df-aab8-151bbfc65264)


**Step 5: Running Elasticsearch query and parsing script**\
You may have noticed the section at the bottom of the page, there is a section showing the text that is stored in the output.txt file. To get this section to populate, you will need to the run the python scripts that query and parse through the elasticsearch data. Go to the web server and from the ElasticData directory, run either command below:
> ℹ️ For one day of data
```
python3 queryOneDay.py; python3 elasticParser.py

```
> ℹ️ For three days of data
```
python3 queryThreeDays.py; python3 elasticParser.py

```
After the commands both completely finish, go back to the ticketing website and click the refresh button under the list of tickets. You should now see updated contents showing the information that was output from the parsing script, showing information regarding to each index. The screenshot below shows an example of some of what you should see:\
![image](https://github.com/Zacham17/CNCS-Capstone/assets/70924115/0d55f948-249c-428d-9573-3ed0df35d8e7)


Having this information readily accessible at the bottom of the page and in a visualized form in the sliding window with embedded Kibana dashboards can be useful when resolving helpdesk tickets. For example, if someone reported that they couldn't access a website that is hosted by the apache server, we can quickly see that it is down in both the dashboard and reported data from the script query and parsing. This helps us instantly identify the issue reported in the ticket and allows for a quick resolution. Feel free to experiment with starting the Apache service to see how this updates the SIEM data shown in the ticketing system.


## Closing Notes
Thanks for following along with this project setup and usage! This project demonstrates how SIEM integration in a ticketing systems streamlines ticket resolution by helping with issue resolution. I hope you were able to explore this project, and feel free to explore the rest of the github project.
