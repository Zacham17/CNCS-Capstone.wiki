[<-- Back to Sprint 1 Main Page](https://github.com/Zacham17/CNCS-Capstone/wiki/Capstone-Implementation-%E2%80%90-Sprint-1)

This reflection is for Week 2 of Sprint 1, which is also Week 3 of the Capstone Implementation Period.

## Accomplishments/Tasks
For the second week of sprint 1, I worked on finishing setting up the testing environment. Currently, a basic ticketing system was implemented using a web server and a virtual machine to simulate a user and interact with the ticketing system/SIEM system was created. For this sprint, I worked on completing the installation of beats and APM components of the Elastic Stack for the project, but ran into some difficulties, so I plan to restart the installation and configuration for the Elastic Stack as a whole. I also met with my capstone advisor to discuss the state of the project and my future plans.

## Challenges
This week I ran into issues when installing beats for the elastic stack. When testing my configuration for beats configuration, there were errors coming up when the beats were trying to access the Elasticsearch service. After much troubleshooting and changes in configuration, I determined that I issue I was encountering was likely a certificate issues, which is likely from primary setup during the capstone design process. To resolve this, I will use self-signed certificated when performing the installation and setup for the elastic stack again.

## Professional and Personal Development
I feel that this week has helped me further my troubleshooting and issue identification knowledge and experience, as well as weighing the benefits and risks of making certain decisions in a project scenario.

## Thoughts and Ideas
Moving forward, I aim to focus on restarting and completing the elastic stack installation in the test environment. This work will be done in a virtual machine, and new documentation will be made. I will be using self signed certificated this time, as to hopefully remediate the issues encountered in this week. If feasible, I may also look into virtualization for easier access to my work environment if I find that accessing my test environment from only my local device becomes troublesome.