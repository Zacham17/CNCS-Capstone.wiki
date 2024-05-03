<h1 align="center">
CNCS Capstone Wiki<br>
Ticketing System with SIEM Integration
</h1>

<p align="center">
Welcome to the CNCS-Capstone wiki!
</p>
<p align="center">
This wiki covers the capstone brainstorming, development, and execution processes for my CNCS Capstone Project, which is a proof of concept Ticketing System with SIEM System Integration. This page contains all capstone content, including the capstone design, capstone implementation, and the final project results.
</p>
<br>  

<h2 align="center">
Capstone Sections
</h2>

<div align="center">

| 🏠[Code Page](https://github.com/Zacham17/CNCS-Capstone) | 📓[Capstone Overview](https://github.com/Zacham17/CNCS-Capstone/wiki#capstone-overview) | 🧠[Capstone Design](https://github.com/Zacham17/CNCS-Capstone/wiki#capstone-design) | ✏️[Capstone Implementation](https://github.com/Zacham17/CNCS-Capstone/wiki#capstone-implementation) | 🏆[Final Results](https://github.com/Zacham17/CNCS-Capstone/wiki#final-results) |
| :--- | :---: | :---: | :---: | ---: |

</div>

<br>  

***

<h1 align="center">
Capstone Overview
</h1>
This capstone project is a Proof of Concept(POC) project, that aims to demonstrate how implementing the functionality of a SIEM system into a helpdesk ticketing system can improve ticket resolution times and problem identification. The inspiration for this project comes from the observations that I've made in helpdesk environments, noticing that sometimes it can be difficult to quickly identify the source of issues reported in tickets. This leads to unanswered and long lasting tickets sitting in a ticket queue. By incorporating SIEM functionality, sources of issues could be identified by the SIEM system and a visualization of this issue identification can be added to ticketing systems, directly presenting potential issue sources to the support team. This reduces the time searching for the sources of issues and leads to a more productive helpdesk environment.
<br>  

<br>  

This proof of concept project will demonstrate the integration of SIEM functionality into a ticketing system using a Django web application to simulate a ticketing system, and the Elastic Stack to integrate into the ticketing system. This will demonstrate how directly being able to view issue sources(such as downed systems or services), can improve ticket resolution times.

<h2 align="center">
Table of Contents
</h2>

<p align="center">
The table of contents below contains the links for the main sections of this project.
</p>

<div align="center">



| Main Project Sections | Primary Subsections |
|:--------|-------:|
| [Capstone Design](https://github.com/Zacham17/CNCS-Capstone/wiki#capstone-design) | [[Design Project 1 Complete]] <br><br> [[Design Project 2 Complete]] |
| [Capstone Implementation](https://github.com/Zacham17/CNCS-Capstone/wiki#capstone-implementation) | [[Dependency Table]] <br><br> [Sprint 1](https://github.com/Zacham17/CNCS-Capstone/wiki/Capstone-Implementation-%E2%80%90-Sprint-1) <br> [Sprint 2](https://github.com/Zacham17/CNCS-Capstone/wiki/Capstone-Implementation-%E2%80%90-Sprint-2) <br> [Sprint 3](https://github.com/Zacham17/CNCS-Capstone/wiki/Capstone-Implementation-%E2%80%90-Sprint-3) <br> [Sprint 4](https://github.com/Zacham17/CNCS-Capstone/wiki/Capstone-Implementation-%E2%80%90-Sprint-4) | 
| [Final Results](https://github.com/Zacham17/CNCS-Capstone/wiki#final-results) | [Project Replication](https://github.com/Zacham17/CNCS-Capstone/wiki/%F0%9F%94%97%E2%9C%8D%EF%B8%8FProject-Replication%E2%9C%8D%EF%B8%8F%F0%9F%94%97) <br><br> [Usage Documentation](https://github.com/Zacham17/CNCS-Capstone/wiki/%F0%9F%94%97%F0%9F%93%96Usage-Documentation%F0%9F%93%96%F0%9F%94%97) <br><br> [All References](https://github.com/Zacham17/CNCS-Capstone/wiki/%F0%9F%94%97%F0%9F%94%8DAll-References%F0%9F%94%8E%F0%9F%94%97)|
| [Project Code](https://github.com/Zacham17/CNCS-Capstone) | [**Final Code**](https://github.com/Zacham17/CNCS-Capstone/tree/main/Final%20Files) <br><br> [Sprint 1 Code](https://github.com/Zacham17/CNCS-Capstone/tree/main/Implementation%20Sprint%201) <br> [Sprint 3 Code](https://github.com/Zacham17/CNCS-Capstone/tree/main/Implementation%20Sprint%203) <br> [Sprint 4 Code](https://github.com/Zacham17/CNCS-Capstone/tree/main/Implementation%20Sprint%204) |

</div>

<h1 align="center">
Capstone Design
</h1>
Here you can find quick access to different stages of my Capstone Development process. Capstone Design involves the brainstorming and planning of the project. In this phase of the project, my ideas evolved to eventually lead the project to be a Ticketing System with SIEM System Integration. The following linked pages include the ideas, brainstorming, and processes that were involved in the design portion of this project. The milestones include work done and developments made along the way.

## Brainstorming

* [[Topic Ideas]] 
* [[Topic Decomposition - Bug Tracking System]] 
* [[Topic Decomposition - Ticketing System with SIEM System Integration]]

## Research
- [Bug Tracking - College Research Resources](https://github.com/Zacham17/CNCS-Capstone/wiki/College-Research-Resources-%E2%80%90-Bug-Tracking)
- [Ticketing System with SIEM System Integration - College Research Resources](https://github.com/Zacham17/CNCS-Capstone/wiki/Ticketing-System-with-SIEM-System-Integration---College-Research-Resources)

## Milestones
- [[Design Project 1 Complete]]
- [[Design Project 2 Complete]]


***

<br>  
<br>  

<h1 align="center">
Capstone Implementation
</h1>
Here you can find quick access to different stages of my Capstone Implementation process. Capstone implementation involves the setup, development, implementation, and execution of the project. This phase was split up across four sprints, each working closer towards the end of the project. The end goal of this phase is to have a Proof of concept system developed to demonstrate how SIEM integration into a ticketing system can help with ticket resolution and issue identification.
<br>  

Linked below is a dependency table, consisting of what the project will require in order to be successful.
- [[Dependency Table]]

## Sprints
The pages linked below outline progress made and weekly reflections for each sprint.
### [🔗Sprint 1](https://github.com/Zacham17/CNCS-Capstone/wiki/Capstone-Implementation-%E2%80%90-Sprint-1)
Sprint 1 consists of tasks to complete the setup and preparation of the testing environment, in addition to research regarding the future of the project. This primarily involved the installation of the elastic stack and its components.
### [🔗Sprint 2](https://github.com/Zacham17/CNCS-Capstone/wiki/Capstone-Implementation-%E2%80%90-Sprint-2)
Sprint 2 focused on updating the GitHub wiki for the capstone project, finishing elastic stack installation, and researching potential methods/skills needed for SIEM integration into the ticketing system
### [🔗Sprint 3](https://github.com/Zacham17/CNCS-Capstone/wiki/Capstone-Implementation-%E2%80%90-Sprint-3)
Sprint 3 entails the development of a keyword recognition script to gather information from the Elastic Stack, and then parse through it and sort it to be referenced by the ticketing system.
### [🔗Sprint 4](https://github.com/Zacham17/CNCS-Capstone/wiki/Capstone-Implementation-%E2%80%90-Sprint-4)
Sprint 4 consists of finalizing scripts to parse through gathered elasticsearch data and integrating the findings from the elasticsearch SIEM system into the ticketing system webpage. As the final sprint, this sprint also entails the created of a final project presentation and demonstration.

***

<h1 align="center">
Final Results
</h1>
The purpose of this capstone project is to demonstrate how adding SIEM functionality into a ticketing system can streamline ticket resolution by helping to identify the sources of issues reported in tickets. This is useful because issue identification is a required and major portion of the ticketing system experience. When issues are reported in a helpdesk ticket, one of the first courses of action is to identify the source of the issue. Sometimes this might involve communicating with someone else with more access to systems, or with a client themselves, and sometimes this takes a while, which can lead to tickets being forgotten or left clogging the queue. By having easy access to SIEM functionality, certain issues could be identified immediately, meaning resolving the ticket will be quicker and easier.

\
The following linked pages include information to setup and environment similar to what I have done for this project, develop a basic ticketing system with SIEM integration using the Elastic Stack, and use python scripts to query and parse through information from Elasticsearch.
<h2 align="center">
[[🔗✍️Project Replication✍️🔗]] 
</h2>

<h2 align="center">
[[🔗📖Usage Documentation📖🔗]]
</h2>

<h2 align="center">
[[🔗🔍All References🔎🔗]]
</h2>  
