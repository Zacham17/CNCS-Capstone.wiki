# Overview
This topic is an evolution of the Bug Tacking System topic. Incorporating SIEM functionality adds to the uniqueness of the project and adds content.

# Mindmap
![image]()

## Outline

# UI and Web Portal
The Ticketing/SIEM system will consist of a web portal

## Web Application Framework
A web application framework can be used to streamline the process of creating a web portal for the ticketing/SIEM system. The main contenders are Ruby on Rails, Django, and Cake PHP.
- Ruby on Rails
- Django
- Cake PHP

## Web Server
This would host the web page for the ticekting/SIEM system where users can submit tickets. The web server will be either Apache or Nginx and use multiple methods and techniques to create a user friendly and functional environment. HTTPS will be used for secure connections. Potential inclusions of html, css, javascript, PHP, and python code may be considered.

### Potential: Ticketing API
A ticketing API may be used for the ticketing/SIEM System. A contender for this is the Jira API.


# Database
A database will be used to store users for the ticketing/SIEM system. It will also store information for the Web Portal, including ticket information. Potential databases to be used include Postgres, MySQL, and MariaDB.
- Postgres
- MySQL
- MariaDB

# Access Control
There will be access control methods set in place on the web portal for the ticketing/SIEM system. 


## Authentication
Initial sign in credentials and two factor authentication will be used for web portal sign in. There will be credentials for each user.

## Authorization
Security groups will be used for authentication. Groups will include an administrators group and a users group.

## Ticket Submission
Users will be able to submit tickets. Both admin and basic users will have this ability

## Ticket Management
Administrators will have the ability to view all submitted tickets and work on fixing them, and updating ticket statuses.

### Ticket Severity and Status
Tickets will be ranked on severity so administrators can prioritize fixing more urgent issues. Severity rankings will include, Minor, Moderate, Severe, and Critical. Tickets will also be assigned a status. The statuses will be active, in progress, test, verified, and closed.

