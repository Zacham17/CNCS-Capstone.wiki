# Overview
This content of this page contains research done on various SIEM systems. This research was performed with the intent of identifying a potential SIEM system to use in the capstone project, or identify a system to use as a reference to build a SIEM system.

# OSSEC
## Pros and Cons
| PROS                                                                        | CONS                                               |
| --------------------------------------------------------------------------- | -------------------------------------------------- |
| Active Community with reliable FAQs                                         | Updating/Upgrading can create configuration errors |
| Open Source                                                                 | User-friendly interface is limited                 |
| Compatible with multiple platforms                                          | No monitoring dashboard                            |
| Real time system alerts                                                     |                                                    |
| Log analysis accepts them in various formats including PostgreSQL and MySQL |                                                    |

Resources: 
- https://www.trustradius.com/products/ossec/reviews?qs=pros-and-cons#reviews 
- https://cloudinfrastructureservices.co.uk/top-10-best-free-open-source-cyber-security-tools/ 

Resources for OSSEC Installation:
- https://www.ossec.net/docs/docs/manual/installation/installation-requirements.html
- https://computingforgeeks.com/how-to-install-ossec-hids-on-ubuntu-debian/?expand_article=1 

OSSEC Usage Resources:
- https://www.ossec.net/docs/ 



# ELK(Elasticsearch, Logstash, Kibana) Stack
## Pros and Cons
| PROS                                                                                                    | CONS                                                       |
| ------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| Combines functionality of various tools, including Beats, Filebeat, Packetbeat, Metricbeat, and Topbeat | Complex Management and implementation.                     |
| Search and indexing capabilities                                                                        | Higher than average resource requirements                  |
| Can easily digest data from multiple sources                                                            | Reported stability and uptime issues                       |
| Prebuilt Filters                                                                                        | Vast amounts of data can lead to data usability challenges |
| Free and Open Source                                                                                    | Scaling challenged                                         |
| Real time data analysis and visualization                                                               |                                                            |

Resources:
- https://www.gologica.com/elearning/pros-and-cons-of-elk-stack/ 
- https://aws.amazon.com/what-is/elk-stack/#:~:text=Often%20referred%20to%20as%20Elasticsearch,%2C%20security%20analytics%2C%20and%20more. 
- https://www.chaossearch.io/blog/elk-stack-pros-and-cons 

Resources for ELK Stack Installation:
- https://www.digitalocean.com/community/tutorials/how-to-install-elasticsearch-logstash-and-kibana-elastic-stack-on-ubuntu-22-04 
- https://infosecwriteups.com/how-to-install-elastic-stack-on-ubuntu-22-04-lts-a2f1b00eced 

ELK Stack Usage Resources:
- https://logz.io/learn/complete-guide-elk-stack/#elasticsearch 

# Wazuh
## Pros and Cons
| PROS                                                       | CONS                                                           |
| ---------------------------------------------------------- | -------------------------------------------------------------- |
| Centralized security log management for multiple endpoints | Not ready for implementation in a ready production environment |
| Uses ELK stack components                                  | Usage can be difficult in certain areas/lack of documentation. |
| Good log visualization and searching                       | Higher than average resource requirements                      |
| Manager/Agent method of operations                         | High Maintenance                                               |
| Uses CVE databases to assess vulnerabilities.              | Limited Vendor Support                                         |
| System hardening monitoring based on CIS benchmarks.       |                                                                |
| Free and open source                                       |                                                                |

Resources: 
- https://seyfm.medium.com/elastic-stack-wazuh-manager-pros-and-cons-e26874393d3 
- https://forum.huawei.com/enterprise/en/The-overview-of-the-Wazuh-Importance-Pros-and-Cons-PART-02/thread/694929814722592768-667213854934970368  

Resources for Wazuh Installation:
- https://documentation.wazuh.com/current/installation-guide/index.html 


Wazuh Usage Resources:
- https://documentation.wazuh.com/current/user-manual/index.html 
