[<-- Back to Sprint 4 Main Page](https://github.com/Zacham17/CNCS-Capstone/wiki/Capstone-Implementation-%E2%80%90-Sprint-4)

This reflection is for Week 2 of Sprint 4, which is also Week 14 of the Capstone Implementation Period.

## Accomplishments/Tasks
During Sprint 4 Week 2, I started by meeting with my capstone advisor to discuss my project and and closing tasks. We discussed working on making my website look nicer and polishing my github content. In this week, I heavily worked on improving the user experience of my capstone by implementing cosmetic enhancements to the web interface for the ticketing system and integrated SIEM components. I made visual improvements to how buttons look, how the results of my parsing script look in the website, and I added a dark mode to my website, which is toggleable. I also did one final revisit of my parsing script, and I greatly updated the metricbeat parsing function, as it was throwing errors whenever I generated a new dataset by querying elasticsearch. I then ran various tests with multiple datasets with my final website files, elasticsearch query file, and parsing file, and was consistently running everything successfully.

This week, I also started creating a final presentation and polishing my github. This included making sure uploaded files are up to date and I began creating a "one-stop-shop" github page for all the final documentation to implement my final product from beginning to end. I will be finishing this page in a couple days following the end of this week.

## Challenges
A challenge that I faced this week was finding a way to refresh the output show in the web page for the output of the parsing file. I wanted to implement a way to refresh the contents shown on the page for that output, but I didn't want to have to refresh the entire page. After some troubleshooting, I managed to do this by having django constantly update the contents in a separate page which the user does not see, and then in the main page that the user sees, I added a button to reference the contents of the constantly updated page to refresh what it shown on the main page. 

Another difficulty I faced was when doing final updated on my parser, I kept running into errors with the part of the script to parse through metricbeat data. I ended up having to redo the entire function, but by doing this, I learned more about how the metricbeat data is stored and I was able improve the script.


## Professional and Personal Development
This week, I learned more about web development. After implementing a dark mode and some new button functionality, I learned about referencing files in a web page, and the use of CSS and javascript to toggle between visuals. I also learned a lot more about the storage of elasticsearch data and how to gather specific information from elasticsearch query data (and other json data) using python.


## Thoughts and Ideas
I am nearing the end of this project for now, but some tasks that I have left to finish up after the sprint include finishing a presentation to demonstrate my capstone project, and adding a "one-stop-shop" github page to access all information on replicating the work that I have done for this project. After this project concludes, I may continue to work on it and improve on its functionality, by further developing the ticketing system web application and introducing functionality in environments other than Linux.