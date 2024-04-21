[<-- Back to Wiki Main Page](https://github.com/Zacham17/CNCS-Capstone/wiki)


# Deliverable Statement
This page will be populated with information regarding the fourth sprint. The fourth sprint will focus on finalizing the parsing script and ticketing system and SIEM integration on the developed web page. Additionally, this sprint will focus on polishing github documentation for the project and creating a final project demonstration and presentation to showcase the progress that I made and what I have learned. By the end of this sprint, the project will have been finished(or completed as much as possible) and prepared for presentation.


# Objectives
The objectives for Sprint 2 of the project are as follows:
* Capstone Implementation Week 12 Reflection
* Capstone Implementation Week 13 Reflection
* Capstone Implementation Week 14 Reflection
* Meet with capstone Advisor to discuss progress and any last modifications before project completion
* Finalize parsing script to output certain events gathered from Elasticsearch Logs
* Finish implementation of SIEM elements into the ticketing system.
* Create a final Presentation to demonstrate the project and concepts learned.

The steps taken to reach the objectives above can be seen in the tasks section.

# Tasks
Tasks for Sprint 4 can be found on the [Project Kanban Board](https://github.com/users/Zacham17/projects/2/views/1?sliceBy%5Bvalue%5D=Capstone+Implementation+Sprint+4). They can also be found on the [Issues Page](https://github.com/Zacham17/CNCS-Capstone/milestone/6).

Tasks that were completed in this sprint so far are:
- [Kickoff Meeting(S4)](https://github.com/Zacham17/CNCS-Capstone/issues/40)
- [Create Heartbeat Kibana Dashboard](https://github.com/Zacham17/CNCS-Capstone/issues/79)
- [Update Meeting(S4)](https://github.com/Zacham17/CNCS-Capstone/issues/78)
- [Finalize Parsing Script](https://github.com/Zacham17/CNCS-Capstone/issues/73)
- [Embed Kibana Dashboards on Webpage](https://github.com/Zacham17/CNCS-Capstone/issues/74)
- [Week 1 Progress Report(S4)](https://github.com/Zacham17/CNCS-Capstone/issues/41)
- [Week 2 Progress Report(S4)](https://github.com/Zacham17/CNCS-Capstone/issues/42)
- [Add Parsing results into the ticketing system](https://github.com/Zacham17/CNCS-Capstone/issues/77)
- [Website Cosmetic Updates](https://github.com/Zacham17/CNCS-Capstone/issues/80)
- [Add Capstone Files to Github](https://github.com/Zacham17/CNCS-Capstone/issues/76)
- [Week 3 Progress Report(S4)](https://github.com/Zacham17/CNCS-Capstone/issues/43)
- [Progress Demonstration(S4)](https://github.com/Zacham17/CNCS-Capstone/issues/44)

## Progress
This section contains weekly progress updates and reflections made in this sprint.

### Sprint 4 Week 1
During Sprint 4 Week 1, I focused on brainstorming feasible methods of incorporating the SIEM elements into the ticketing system web page. I discovered a supported functionality in Kibana to embed dashboards into web pages, so this week, I updated the ticketing system website to included an embedded kibana dashboard for visualization. I made this functionality consistent throughout different pages of the ticketing system website for easy access. The full reflection for this week is linked below:

**Reflection:**
[[Sprint 4 Week 1 Reflection]]

***

### Sprint 4 Week 2
During Sprint 4 Week 2, I worked extensively on improving the parsing script to get it to a fully functional state, and I also spent a lot of time integrating the results of the parsing script and the SIEM functionality into the ticketing system website. I worked on embedding the results of the parsing script into the web page, so they are viewable when reading ticket contents. I additionally learned more about creating Kibana dashboards to visualize specific data. The full reflection for this week is linked below:

**Reflection:**
[[Sprint 4 Week 2 Reflection]]

***

### Sprint 4 Week 3
During Sprint 4 Week 2, I started by meeting with my capstone advisor to discuss my project and and closing tasks. We discussed working on making my website look nicer and polishing my github content. In this week, I heavily worked on improving the user experience of my capstone by implementing cosmetic enhancements to the web interface for the ticketing system and integrated SIEM components. I made visual improvements to how buttons look, how the results of my parsing script look in the website, and I added a dark mode to my website. I also made final improvements on my parsing script and I have begun a final presentation for this project. Additionally, I have started adding a page to my Capstone Project github to include all information on how to replicate the project. The meeting notes from my meeting with my capstone advisor, and the reflection for this week are linked below.

**Update Meeting Notes:** [[Sprint 4 Update Meeting Notes]]

**Reflection:**
[[Sprint 4 Week 3 Reflection]]

***

## Outcomes:
The outcomes of this sprint will be outlined below:
- Sprint 4, Week 1, 2, and 3 reflections/progress updates completed.
- Met with Capstone advisor to discuss project progress and future plans. This conversation focused on finishing touches and final presentation.
- The script to parse through Elasticsearch data is complete and fully functional.
  - The metricbeat function is now reliable
  - The script no longer fails when working with new datasets.
- The ticketing system website has been heavily updated and now includes:
  - Dark Mode toggle that stay persistent between pages
  - Visually improved buttons
  - A section to display the results of the Elasticsearch data parsing script.
  - A button to dynamically refresh the section showing the parsing script results without refreshing the whole page
  - Added "back" button on ticket pages to easily navigate back to the main view
- Final Presentation Begun
- Github polishing in progress.

Files for this sprint can be found [here](https://github.com/Zacham17/CNCS-Capstone/tree/main/Implementation%20Sprint%204).


## References/Resources:
- [Medium.com - Basic Web App with Django](https://medium.com/@gingerkirsch/basic-web-app-with-django-1cd947d16240)