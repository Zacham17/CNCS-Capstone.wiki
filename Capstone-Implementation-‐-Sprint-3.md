[<-- Back to Wiki Main Page](https://github.com/Zacham17/CNCS-Capstone/wiki)

# Deliverable Statement
The third sprint will focus on the development and implementation of a keyword recognition program/script to analyze logs and events gathered by the Elastic Stack. The ticketing system will then use what is gathered by the keyword recognition script to add notes to tickets stating if there was anything found relating to the issues brought up in the tickets submitted by users. The idea is that this will help with ticket resolution.

# Objectives
The objectives for Sprint 3 of the project are as follows:
* Capstone Implementation Week 8 Reflection
* Capstone Implementation Week 9 Reflection
* Capstone Implementation Week 10 Reflection
* Capstone Implementation Week 11 Reflection
* Meet with capstone Advisor to discuss progress
* Develop a keyword recognition system to read logs and recorded events from the Elastic Stack
* Begin implementing the keyword recognition functionality into the ticketing system.

The steps taken to reach the objectives above can be seen in the tasks section.

# Tasks
Tasks for Sprint 3 can be found on the [Project Kanban Board](https://github.com/users/Zacham17/projects/2/views/1?sliceBy%5Bvalue%5D=Capstone+Implementation+Sprint+3). They can also be found on the [Issues Page](https://github.com/Zacham17/CNCS-Capstone/milestone/5).

Tasks that were completed in this sprint so far are:
- [Kickoff Meeting(S3)](https://github.com/Zacham17/CNCS-Capstone/issues/35)
- [Week 1 Progress Report(S3)](https://github.com/Zacham17/CNCS-Capstone/issues/36)
- [Keyword Recognition Development(S3W1)](https://github.com/Zacham17/CNCS-Capstone/issues/64)
- [Keyword Recognition Development(S3W2)](https://github.com/Zacham17/CNCS-Capstone/issues/65)
- [Week 2 Progress Report(S3)](https://github.com/Zacham17/CNCS-Capstone/issues/37)
- [Update Meeting(S3)](https://github.com/Zacham17/CNCS-Capstone/issues/69)
- [Practice Elasticsearch Queries with Python](https://github.com/Zacham17/CNCS-Capstone/issues/68)
- [Keyword Recognition Development(S3W3)](https://github.com/Zacham17/CNCS-Capstone/issues/66)
- [Keyword Recognition Research](https://github.com/Zacham17/CNCS-Capstone/issues/67)
- [Week 3 Progress Report(S3)](https://github.com/Zacham17/CNCS-Capstone/issues/38)
- [Advisor Update Email](https://github.com/Zacham17/CNCS-Capstone/issues/70)
- [Keyword Recognition Development(S3W4)](https://github.com/Zacham17/CNCS-Capstone/issues/72)

## Progress
This section will contain weekly progress updates made in this sprint.

### Sprint 3 Week 1
During Sprint 3 Week 1, I was unfortunately feeling under the weather, so I took a lot of time to rest to feel better, which unfortunately took away time to spend working on the project. This week, I was able to do more light research on keyword recognition and make a very basic keyword recognition script to test the concept. Moving forward, I will be able to expand the script to read elasticsearch logs and events and scan the contents for specific words and events. The reflection for this week is linked below.

**Reflection:**
[[Sprint 3 Week 1 Reflection]]

***

### Sprint 3 Week 2
During Sprint 3 Week 2, I continued working on developing a keyword recognition script for the project. Last week, I had created a very basic script to check a file for specific words and output lines containing the specified words. This week, I focused on analyzing log files using my script. I did this by using regular expressions to read an input file, and then output any desired information. Additionally, I found that there is a python module for elasticsearch that allows for queries to be made against information that is gathered by elasticsearch, using python. I will be exploring this module in the next week of the sprint to help me develop a keyword recognition script to use with elasticsearch. The reflection for this week is linked below.

**Reflection:**
[[Sprint 3 Week 2 Reflection]]

***

### Sprint 3 Week 3
During Sprint 3 Week 3, I continued working on developing a keyword recognition script for the project. This week, I was able to create a script to query information from Elasticsearch and its indexes, and output the results into a file. Additionally I met with my capstone advisor to discuss project progress. The meeting notes are linked below.

**Update Meeting Notes**
[[Sprint 3 Update Meeting Notes]]
<br>  

The reflection for week 3 can be found below:
[[Sprint 3 Week 3 Reflection]]

***

### Sprint 3 Week 4
During Sprint 3 Week 4, I kept improving my scripts to query Elasticsearch and parse the results. I made good progress on this from and and very close to being ready to forward the data into my ticketing system. The full reflection for this week can be found at the link below.

**Reflection:**
[[Sprint 3 Week 4 Reflection]]


## Outcomes:
The outcomes of this sprint are outlined below:

- Sprint 3, Week 1, 2, 3, and 4 reflections/progress updates completed.
- Met with Capstone advisor to discuss project progress and future plans. This conversation focused on timeline, goals, progress, and staying on track.
- Sent my capstone advisor a progress update email to stay on track and record sprint progress going into week 4 of the sprint.
- Iteratively created scripts to query Elasticsearch, improving on the script with each iteration. End result is a script that can query elasticsearch for all entries in the past week, and save results in a JSON file.
- Iteratively created scripts to read and analyze the elasticsearch query results, improving on the script with each iteration. End result is a script that can parse through elasticsearch query results to identify failed connections and downed services, and report which services are down.
- Set goals for sprint 4, and determined what I need to/want to work on during the sprint. This includes finishing parsing scripts and implementation into the ticketing system.


Files for this sprint can be found [here](https://github.com/Zacham17/CNCS-Capstone/tree/main/Implementation%20Sprint%203).



## References/Resources:
- [Stack Overflow - Find keywords in a text file python](https://stackoverflow.com/questions/48278476/find-keywords-in-a-text-file-python)
- [PyNative](https://pynative.com/python-search-for-a-string-in-text-files/)
- [Elastic Documentation](https://www.elastic.co/guide/en/elasticsearch/client/python-api/current/overview.html)
- [Python Elasticsearch Client Documentation](https://elasticsearch-py.readthedocs.io/en/v8.12.1/)
- [Stack Overflow - How to get all documents under an elasticsearch index with python client](https://stackoverflow.com/questions/50210299/how-to-get-all-documents-under-an-elasticsearch-index-with-python-client)