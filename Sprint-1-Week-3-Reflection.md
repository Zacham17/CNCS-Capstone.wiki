[<-- Back to Sprint 1 Main Page](https://github.com/Zacham17/CNCS-Capstone/wiki/Capstone-Implementation-%E2%80%90-Sprint-1)

This reflection is for Week 3 of Sprint 1, which is also Week 4 of the Capstone Implementation Period.

## Accomplishments/Tasks
For the third week of sprint 1, I rebuilt the elastic stack portion of my test environment. This included the reinstallation of Elasticsearch, Kibana, and Logstash, and the installation of Metricbeat, Auditbeat, Filebeat, and Heartbeat. For the rebuilding of the elastic stack system and its components, I used self signed certificates as to avoid certificate issues. With no more certificate errors, I was successful in the building of my test environment.

## Challenges
I ran into some challenges in my configuration of beats components for the elastic stack, but they were simple misconfigurations that were easily fixable. I had issues getting beats services to connect with elasticsearch and kibana, which I fixed by specifying the certificate authority in the configuration files.

## Professional and Personal Development
I feel that this week has helped me further my troubleshooting and issue identification knowledge and experience. I also learned a lot more about elastic stack as a whole and the beats components. I gained a better understanding of how beats monitor systems information and service status.

## Thoughts and Ideas
For the next sprint, I aim to finish setting up the elastic stack system by securing beats systems by adding users with less privileges for each beats service that can still report information to kibana and elasticsearch. I also plan to continue working on/finalize a plan for integrating the ticketing system and the SIEM system. The goal is to have the ticketing system show relevant elastic stack reports for each ticket to help with ticket resolution.