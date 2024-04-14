[<-- Back to Sprint 4 Main Page](https://github.com/Zacham17/CNCS-Capstone/wiki/Capstone-Implementation-%E2%80%90-Sprint-4)

This reflection is for Week 2 of Sprint 4, which is also Week 13 of the Capstone Implementation Period.

## Accomplishments/Tasks
During Sprint 4 Week 1, I worked extensively on improving the parsing script to get it to a fully functional state, and I also spent a lot of time integrating the results of the parsing script and the SIEM functionality into the ticketing system website. There were certain parts of the parsing script that were not outputting the correct data, or interpreting information incorrectly, so I spent a good amount of time updating the script. I worked on embedding the results of the parsing script into the web page, so they are viewable when reading ticket contents. I did this by saving the output of my parsing script into a file and then having my django web application read the file and show its contents on the web page.

I additionally learned more about creating Kibana dashboards to visualize specific data. By default, the heartbeat index isn't visible in the discover tab of kibana and there are no heartbeat dashboards. I experimented with the kibana portal until I found a way to add the heartbeat index to the kibana discover tab and add a dashboard for heartbeat. I then embedded the heartbeat dashboard into the web page.

## Challenges
A challenge that I faced this week was reading through elasticsearch logs to understand how to get my script to parse through data. Elasticearch was build to be accessed using the web UI, so there are not many resources available to guide me through using python to query the data and read through the resulting JSON data. There is a lot of data that results from the queries, and my parsing script needs to read through it all and identify specific information to interpret and output. This is very difficult for me to do and takes a lot of trial and error, which takes time. To overcome this, I just kept experimenting with new approaches to writing the script and eventually ended with a decent result.

## Professional and Personal Development
This week, I practiced consistency. I tried to keep a steady work flow this week and work on tasks effectively until they were completed or until I deemed them out of scope and needed to change them. I am committed to deadlines, and this week really tested that commitment. The task that I worked on this week involved a lot more time and effort than initially anticipated, but I ultimately found the time in my schedule to make the commitment to making as much progress on the tasks as possible.

## Thoughts and Ideas
Moving forward, I aim to migrate my parsing script and querying script to my web server, as they are currently on my testing system. This should be a fairly easy task, as it is just the transferring of files. I will also create a final demonstration for my project, as well a presentation to conduct for my advisor and my peers. While working on those final objectives, I will be making sure that my Github is updated with all of the information for this project and upload all relevant files to the code section.