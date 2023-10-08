# Overview
The contents of this page will outline the process taken in setting up a basic environment in VMWare that will be used for testing in the future of this capstone project.

## User System
This system is meant to simulate what a basic user would use in an organization. For this system, I installed a Windows 10 Pro virtual machine using a Windows 10 ISO. I used basic installation settings and created a standard windows user on the device

## Web Server
This server will simulate the web server that will host the web application. For this system, I install Linux Ubuntu Server 22.04 using an ISO, and installed apache on it following steps that can be found [here](https://ubuntu.com/tutorials/install-and-configure-apache#2-installing-apache). The Apache default page is accessible from the user system.

## Database Server
This server will simulate the server that will host the database. For this system, I install Linux Ubuntu Server 22.04 using an ISO and will install the mariadb database on it at a future point.