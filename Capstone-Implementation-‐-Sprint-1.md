[<-- Back to Wiki Main Page](https://github.com/Zacham17/CNCS-Capstone/wiki)
# Deliverable Statement
The first sprint will focus on finalizing any project aspects determined in the design portion of the capstone project, and developing a more technical plan/strategy for implementing the project. The purpose of Sprint 1 is to finalize the needs and end goal for the capstone project, as well as finish installation of the Elastic Stack into the testing environment. This sprint is primarily focused on finalizing planning and logistics for the project implementation.

# Objectives
The objectives for Sprint 1 of the project are as follows:
* Capstone Implementation Week 2 Reflection
* Capstone Implementation Week 3 Reflection
* Capstone Implementation Week 4 Reflection
* Finish Elastic Stack Component Installation in the testing environment
* Finalize planning for the integration of SIEM and the Ticketing System.

The steps taken to reach the objectives above can be seen in the tasks section.

# Tasks
Tasks for Sprint 1 can be found on the [Project Kanban Board](https://github.com/users/Zacham17/projects/2/views/1?sliceBy%5Bvalue%5D=Capstone+Implementation+Sprint+1). They can also be found on the [Issues Page](https://github.com/Zacham17/CNCS-Capstone/milestone/3).

Tasks that were completed in this sprint are:
- [Kickoff Meeting(S1)](https://github.com/Zacham17/CNCS-Capstone/issues/25)
- [Week 1 Progress Report(S1)](https://github.com/Zacham17/CNCS-Capstone/issues/26)
- [Week 2 Progress Report(S1)](https://github.com/Zacham17/CNCS-Capstone/issues/27)
- [Update Meeting(S1)](https://github.com/Zacham17/CNCS-Capstone/issues/57)
- [Reinstall Elasticsearch](https://github.com/Zacham17/CNCS-Capstone/issues/58)
- [Reinstall Kibana](https://github.com/Zacham17/CNCS-Capstone/issues/59)
- [Reinstall Logstash](https://github.com/Zacham17/CNCS-Capstone/issues/60)
- [Install Metricbeat in the Test Environment](https://github.com/Zacham17/CNCS-Capstone/issues/54)
- [Install Auditbeat in Test Environment](https://github.com/Zacham17/CNCS-Capstone/issues/51)
- [Install Filebeat in the Test Environment](https://github.com/Zacham17/CNCS-Capstone/issues/52)
- [Install Heartbeat in the Testing Environment](https://github.com/Zacham17/CNCS-Capstone/issues/53)
- [Progress Demonstration(S1)](https://github.com/Zacham17/CNCS-Capstone/issues/29)
- [Week 3 Progress Report(S1)](https://github.com/Zacham17/CNCS-Capstone/issues/28)

## Progress
This section will contain weekly progress updates made in this sprint.

### Sprint 1 Week 1
Sprint 1 Week 1 consisted primarily of updating GitHub content and ensuring that pages are functioning as intended. This involved examining all GitHub pages and their contents. The written reflection for this week can be found below.

**Reflection:**
[[Sprint 1 Week 1 Reflection]]

***

### Sprint 1 Week 2
Sprint 1 Week 2 consisted of continuing the configuration of my test environment. This included the installation of beats components and APM for Elastic Stack, however I ran into installation and configuration issues when attempting to install the beats components. I found that this was likely an early configuration issue with certificates and found that it would be more efficient to restart the setup of the Elastic Stack as a whole, but setting up with SSL the next time. I also met with my capstone advisor this week and we talked about the progress of the project and my goals and future plans. The update meeting notes can be found below.

**Update Meeting Notes**
[[Sprint 1 Update Meeting Notes]]

The written reflection for this week can be found below

**Reflection:**
[[Sprint 1 Week 2 Reflection]]

***

### Sprint 1 Week 3
Sprint 1 Week 3 consisted of rebuilding the elastic stack portion of my test environment. This included the reinstallation of Elasticsearch, Kibana, and Logstash, and the installation of Metricbeat, Auditbeat, Filebeat, and Heartbeat. For the rebuilding of the elastic stack system and its components, I used self signed certificates as to avoid certificate issues. With no more certificate errors, I was successful in the building of my test environment.

The written reflection for this week can be found below.

**Reflection:**
[[Sprint 1 Week 3 Reflection]]

***

## Documentation
The following Documentation was written in this sprint:
- [[Elastic Stack Installation(ElasticSearch, Kibana, and Logstash)]]
- [[Elastic Beats(Metricbeat, Auditbeat, Filebeat, Heartbeat) Installation]]

***

## Outcomes:
The outcomes of this sprint are outlined below:
* Sprint 1, Week 1,2, and 3 reflections/progress updates completed
* Met with Capstone advisor to discuss project progress and future plans. This conversation inspired ideas surrounding keyword recognition for ticketing and SIEM integration.
* Elastic Stack system rebuilt using self signed certificates. Metricbeat, Auditbeat, Filebeat, and Heartbeat were successfully installed and functioning properly.
* Identified unmet tasks and what still needs to be worked on for the beginning of next sprint. This includes installing APM on the elastic stack system, planning out ticketing and SIEM integration, and increasing security for the beats services for the elastic stack.

## References:
- [Elastic Stack Documentation](https://www.elastic.co/guide/index.html?utm_campaign=Google-B-Amer-US&utm_content=Brand-Core-Documentation-EXT&utm_source=google&utm_medium=cpc&device=c&utm_term=elasticsearch%20docs&gad_source=1&gclid=CjwKCAiA_aGuBhACEiwAly57MUIG0wXyoxlAKs_W5VFrfexLbbi3FwJ9Vl4poyay7z_6rEeK9_lQbBoCVC0QAvD_BwE)
- [Evermight Tech Beats Video Tutorials](https://www.youtube.com/playlist?list=PLPatHYWw1RVvx7Zk6QXTOxv-BQXFTksMB)


