[<-- Back to Sprint 3 Main Page](https://github.com/Zacham17/CNCS-Capstone/wiki/Capstone-Implementation-%E2%80%90-Sprint-3)

This reflection is for Week 2 of Sprint 3, which is also Week 9 of the Capstone Implementation Period.

## Accomplishments/Tasks
During Sprint 3 Week 2, I continued working on developing a keyword recognition script for the project. Last week, I had created a very basic script to check a file for specific words and output lines containing the specified words. This week, I focused on analyzing log files using my script. I did this by using regular expressions to read an input file, and then output any desired information. I will be using what I learned while writing the script to continue developing the script for use with the elastic stack. Additionally, I found that there is a python module for elasticsearch that allows for queries to be made against information that is gathered by elasticsearch, using python. I will be exploring this module in the next week of the sprint to help me develop a keyword recognition script to use with elasticsearch.

## Challenges
A challenge that I faced this week was figuring out how to analyze data gathered by elastic stack. The data gathered is stored in multiple segments as files which cannot be read or written to, unless you are working with native Apache Lucene library, which is only used by elasticsearch. This made it difficult for me to find a way to analyze elastic data outsized of the web interface, but after doing some research, I found that there is an elasticsearch python module, which should let me analyze data from elasticsearch using python.

## Professional and Personal Development
This week helped me learn to have an open mind when planning steps in a project. I kept trying to research how to analyze elastic data from the segment files on the actual host system, where all I had to do was expand my sights a little bit to find a tool in python that will help me do exactly what I need to. I have also strengthened my python skills this week as I developed a slightly enhanced script to analyze log files.

## Thoughts and Ideas
Moving forward, I aim to explore the elasticsearch python module in the next week of the sprint to help me develop a keyword recognition script to use with elasticsearch. By the end of the next week, I hope to have a reliable method of using keyword recognition to search through elasticsearch data for specific results. I will then continue to work on showing the results in the ticketing system.