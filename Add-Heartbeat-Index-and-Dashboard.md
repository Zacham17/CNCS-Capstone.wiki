[<-- Back to Project Replication Page](https://github.com/Zacham17/CNCS-Capstone/wiki/%F0%9F%94%97%E2%9C%8D%EF%B8%8FProject-Replication%E2%9C%8D%EF%B8%8F%F0%9F%94%97)


This guide will explore how to add the heartbeat index to the visualized elasticsearch dataset, and how to add a kibana dashboard to visualize the heartbeat data.

ℹ️ NOTE: All of the steps in this guide are performed from a browser window. I did this from a Firefox browser on my Kali Linux Management Virtual Machine. In order to complete this guide, please make sure the previous 2 stages have already been completed.

## Logging into Kibana
**Step 1: Browser Navigation**
In a browser, in the URL bar enter the information for your kibana server as follows: ```https://ELASTIC_SERVER_IP:5601```
> ℹ️ Replace "ELASTIC_SERVER_IP" with the IP address of your elastic stack server

**Step 2: Log In**
You should be met with an Elastic log in page. By default, the username is "elastic", and the password should be whatever you set it to be when manually resetting it in previous guides.

## Adding the Heartbeat Index:
**Step 1:** After logging into Kibana, in the left pane, under analytics, select "Discover"

**Step 2:** Click the dropdown that has the name of a beats index on it. Then select, "Create a Data View", as shown in the screenshot below:\
![image](https://github.com/Zacham17/CNCS-Capstone/assets/70924115/b9315b12-7e03-441f-a142-4071fd809bae)

**Step 3:** In the "index pattern" field, type ```heartbeat-*```. Then click "Save data view to kibana". This is shown in the image below:\
![image](https://github.com/Zacham17/CNCS-Capstone/assets/70924115/d5aefd98-f7f7-429b-8f6b-f18610ae0f75)


The heartbeat index should now be added to the dropdown in the discover page.

## Adding a heartbeat dashboard
**Step 1:** After logging into Kibana, in the left pane, under analytics, select "Dashboards" and click "Create Dashboard"

**Step 2:** Add any visualizations that you would like by clicking "Create Visualization".
1. I added two visualizations. A circle chart and a table to show service uptime.

2. After clicking Create Visualization, select Donut at the Visualization Type. For the index, select heartbeat. Then change the Slice by and Metrics values to reflect the screenshot below.\
![image](https://github.com/Zacham17/CNCS-Capstone/assets/70924115/652e6ddd-1488-4642-b2eb-006fcd3b1d53)


3. To create a table select Table at the Visualization Type. For the index, select heartbeat. Then change the Slice by and Metrics values to reflect the screenshot below.\
![image](https://github.com/Zacham17/CNCS-Capstone/assets/70924115/156afeed-51c8-4ebd-8e85-a37c1005c12b)

4. Make sure to save your changes.


### End Notes:
Congratulations! You've completed the third portion of replicating this project by adding the heartbeat index and dashboard. You can move onto the next main step of the project, for Django setup and configuration, on the [Project Replication Page](https://github.com/Zacham17/CNCS-Capstone/wiki/%F0%9F%94%97%E2%9C%8D%EF%B8%8FProject-Replication%E2%9C%8D%EF%B8%8F%F0%9F%94%97). 