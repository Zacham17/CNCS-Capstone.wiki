[<-- Back](https://github.com/Zacham17/CNCS-Capstone/wiki/Design-Project-2-Complete)<br>
<br>
This page includes potential capstone topics and brief explanations of the topics.

Topic Idea List:
- [Bug Tracking](https://github.com/Zacham17/CNCS-Capstone/wiki/Topic-Ideas#bug-tracking)
- [Security Information and Event Management(SIEM) System](https://github.com/Zacham17/CNCS-Capstone/wiki/Topic-Ideas#security-information-and-event-managementsiem-system)
- [Traffic-based Continuous Asset Inventory](https://github.com/Zacham17/CNCS-Capstone/wiki/Topic-Ideas#traffic-based-continuous-asset-inventory)

# Bug Tracking
## Overview:
Simply put, Bug Tracking is the process of logging bugs and errors in software and systems. Sometimes it is referred to as defect tracking or issue tracking. The idea is to track bugs found by users who report them using the bug tracking system, and administrators or assigned individuals will work on fixing the bugs.

## Why I’m Interested:
I think it is important to keep track of issues with systems, especially in an environment where a lot of people use said systems, but sometimes it can be difficult to find bugs individually and fix them. Bug Tracking is a good solution to this problem, as it lets users help report bugs, which can save a lot of time finding them. I am interested in developing a bug tracking system because it could be beneficial to anyone who chooses to use it.

## Features/Objectives:
- Virtual Machines will be needed for testing
- Web Server(Linux)
- User machines(Windows or Linux)
- Development of a User Interface in order to interact with the bug tracking system
  - Most likely a web interface, which would have account login. There would be user login and admin logins.
  - Users would be able to report bugs, where admins would be able to view reported bugs.
- A database that contains users for the web interface and recorded bugs.
- The bug tracking system will rank bugs on severity.
- In the administrator account view, bugs will appear like in a ticketing system and will have statuses, such as:
  - Active
  - In Progress
  - Test
  - Verified
  - Closed
  - Reopened
- Optional: Implement security to prevent exploitation of XSS, Command Injection, etc. on the web server




# Security Information and Event Management(SIEM) System
## Overview:
A Security Information and Event Management System(SIEM) System is a tool that is used to identify potential security threats and vulnerabilities and address them. SIEM focuses on aspects such as logs, system events, processes, compliance measures, and more to increase the security of a system.

## Why I’m Interested:
I find myself to be interested in pursuing a career in the defensive side of cybersecurity over the offensive side. Developing a SIEM system is a defensive measure that covers a lot of bases, so I think developing one would not only be useful, but also fun and challenging.

## Features/Objectives:
- Virtual Machines will be needed to create a testing environment
- Development of a User Interface in order to interact with the SIEM system
- A database to store logged events and SIEM users.
- Incorporate the SIEM system with risk assessment and analysis
- Potential Ideas to Involve:
  - Include a New Tab in the User Interface with updates on recent known threats and vulnerabilities
  - Include a suggestions tab to include suggestions for how to  increase systems security based on the SIEM system analysis.



# Traffic-based Continuous Asset Inventory
## Overview:
A Traffic-based Continuous Asset Inventory keeps track of assets in an enterprise, or organization. Assets could include things such as devices, applications, services, and more. This is important because knowing what you have and when you got it can be an important security practice.

## Why I’m Interested:
I think knowing more about Traffic-Based Continuous Asset Inventory could be very useful in my future. Most companies and organizations would find such a system very useful, which is why I think knowing more about Traffic-based continuous asset inventory would be useful. 

## Features/Objectives:
- Virtual Machines will be needed for testing
- Development of a User Interface in order to interact with the asset inventory system.
- A database to keep track of recorded assets
- A sorting/search system to allow for the searching of assets
- A vulnerability scanner to identify vulnerable assets, which would be listed in the asset inventory system.
