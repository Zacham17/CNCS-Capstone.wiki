[<-- Back to Wiki Main Page](https://github.com/Zacham17/CNCS-Capstone/wiki)\
\
## NOTE:
This topic was enhanced to include a ticketing system. Please see the Topic Decomposition for [Ticketing System with SIEM System Integration](https://github.com/Zacham17/CNCS-Capstone/wiki/Topic-Decomposition---Ticketing-System-with-SIEM-System-Integration).

# Mindmap
![image](https://github.com/Zacham17/CNCS-Capstone/assets/70924115/db11f59f-fccb-47cd-bb56-87a48ebe5a3b)

## Outline

# Bug Tracking UI and Web Portal
The bug tracking system will consist of a web portal

## Web Application Framework
A web application framework can be used to streamline the process of creating a web portal for the bug tracking system. The main contenders are Ruby on Rails, Django, and Cake PHP.
- Ruby on Rails
- Django
- Cake PHP

## Web Server
This would host the web page for the bug tracking system where users can report bugs. The web server will be either Apache or Nginx and use multiple methods and techniques to create a user friendly and functional environment. HTTPS will be used for secure connections. Potential inclusions of html, css, javascript, PHP, and python code may be considered.

### Potential: Ticketing API
A ticketing API may be used for the Bug Tracking System. A contender for this is the Jira API.


# Database
A database will be used to store users for the bug tracking system. It will also store information for the Web Portal, including bug information. Potential databases to be used include Postgres, MySQL, and MariaDB.
- Postgres
- MySQL
- MariaDB

# Access Control
There will be access control methods set in place on the web portal for the bug tracking system. 


## Authentication
Initial sign in credentials and two factor authentication will be used for web portal sign in. There will be credentials for each user.

## Authorization
Security groups will be used for authentication. Groups will include an administrators group and a users group.

## Bug Reporting
Users will be able to report bugs. Both admin and basic users will have this ability

## Bug Management
Administrators will have the ability to view all reported bugs and work on fixing them, and updating bug statuses.

### Bug Severity and Status
Bugs will be ranked on severity so administrators can prioritize fixing more urgent bugs. Severity rankings will include, Minor, Moderate, Severe, and Critical. Bugs will also be assigned a status. The statuses will be active, in progress, test, verified, and closed.





