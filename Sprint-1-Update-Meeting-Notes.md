[<-- Back to Sprint 1 Main Page](https://github.com/Zacham17/CNCS-Capstone/wiki/Capstone-Implementation-%E2%80%90-Sprint-1)

## Meeting Date and Time
2/1/2024
9:40 AM - 10:00 AM

# Progress Discussed:
So far, I have been focusing on finishing building my testing environment for this capstone project. I recently ran into difficulties while finishing the setup of my testing environment, specifically during beats installation for the Elastic Stack. After extensive troubleshooting, I determined that the source of the issues is most likely certificate related. I plan on restarting the Elastic Stack installation and setup using self signed certificates to hopefully prevent this issue in the future.

# Thoughts for the Future:
We talked about what my goal is for the end of Sprint 4. My goal is to have an environment configured where I can demonstrate SIEM system integration in a ticketing system to show how it can increase the productivity of ticket handling. I want the ticketing system to be able to communicate with the SIEM system to correlate ticket contents to events recorded by the SIEM system, to easier identify sources for the issues mentioned in tickets.

My advisor and I briefly brainstormed some ways for the ticketing system and SIEM system to interact with each other. The main method we discussed was pattern/keyword recognition. This would essentially be the correlation of keywords in tickets to keywords in the SIEM event logs. My advisor suggested that using methods such as hashing and rainbow tables could increase the performance of using this method. Additionally, if keyword recognition goes well, I could look into the idea of behavior recognition.

Moving forward, I plan to finish setting up my environment and reinstalling the elastic stack with self signed certificates. I will then focus on letting the ticketing system and SIEM system communicate with each other using keyword/pattern recognition. I will also be making sure to update my github regularly to accurately reflect my progress.
