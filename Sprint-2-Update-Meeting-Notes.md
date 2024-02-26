## Meeting Date and Time
2/26/2024
1:10 PM - 1:40 PM

# Progress Discussed:
Since the last meeting, I have finished

# Thoughts for the Future:
We talked about what my goal is for the end of Sprint 4. My goal is to have an environment configured where I can demonstrate SIEM system integration in a ticketing system to show how it can increase the productivity of ticket handling. I want the ticketing system to be able to communicate with the SIEM system to correlate ticket contents to events recorded by the SIEM system, to easier identify sources for the issues mentioned in tickets.

My advisor and I briefly brainstormed some ways for the ticketing system and SIEM system to interact with each other. The main method we discussed was pattern/keyword recognition. This would essentially be the correlation of keywords in tickets to keywords in the SIEM event logs. My advisor suggested that using methods such as hashing and rainbow tables could increase the performance of using this method. Additionally, if keyword recognition goes well, I could look into the idea of behavior recognition.

Moving forward, I plan to finish setting up my environment and reinstalling the elastic stack with self signed certificates. I will then focus on letting the ticketing system and SIEM system communicate with each other using keyword/pattern recognition. I will also be making sure to update my github regularly to accurately reflect my progress.
