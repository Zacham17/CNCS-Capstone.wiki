# Overview
This content of this page contains research done on various databases. This research was performed with the intent of identifying a potential database to use in the capstone project. The database chosen from this list is MariaDB.

# MariaDB
## Pros and Cons
| PROS                                                                       | CONS                                                    |
| -------------------------------------------------------------------------- | ------------------------------------------------------- |
| Fully Open Source                                                          | Only supports JSON data types in version 10.2 or higher |
| Better Performance than MySQL due to storage engine utilization            | Not as many features as MySQL Enterprise Edition        |
| Can support over 200,000 connections on all versions.                      |                                                         |
| Offers more database engine options than MySQL                             |                                                         |
| Backwards Compatible                                                       |                                                         |
| Dynamic thread pool leads to better performance in large connection pools. |                                                         |
| Built in galera clustering for synchronization                             |                                                         |
| Free of charge                                                             |                                                         |
| Oracle PL/SQL compatibility in version 10.3 or later                       |                                                         |

Resources: 
- https://www.hostinger.com/tutorials/mariadb-vs-mysql 

Resources for MariaDB Installation:
- https://www.digitalocean.com/community/tutorials/how-to-install-mariadb-on-ubuntu-22-04

MariaDB Usage Resources:
- https://mariadb.com/kb/en/mariadb-basics/ 



# PostgreSQL
## Pros and Cons
| PROS                                                             | CONS                                                          |
| ---------------------------------------------------------------- | ------------------------------------------------------------- |
| Good Support for JSON                                            | Slower processing and performance speeds                      |
| Highly Fault Tolerant                                            | Not as supported as MySQL and MariaDB by apps                 |
| Open Source                                                      | No table partitioning                                         |
| Low maintenance and administration required                      | Strictly typed, meaning non conforming data will throw errors |
| Advances features such as materialized view and partial indexes. |                                                               |
| Quick and Complex queries                                        |                                                               |

Resources: 
- https://www.aalpha.net/blog/pros-and-cons-of-using-postgresql-for-application-development/ 
- https://hevodata.com/learn/mariadb-vs-postgresql/#:~:text=If%20you're%20looking%20for,could%20be%20a%20good%20choice. 
- https://db-engines.com/en/system/MariaDB%3BMySQL%3BPostgreSQL 


Resources for PostgreSQL Installation:
- https://www.digitalocean.com/community/tutorials/how-to-install-postgresql-on-ubuntu-22-04-quickstart 

PostgreSQL Usage Resources:
- https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-22-04 


# MySQL
## Pros and Cons
| PROS                                                               | CONS                                                                   |
| ------------------------------------------------------------------ | ---------------------------------------------------------------------- |
| Mostly Open Source                                                 | Some closed-source modules                                             |
| Closed source MySQL option can be better for organizations         | MySQL Community Edition is limited                                     |
| Better system stability and performance in the enterprise edition. | MariaDB to MySQL migration is more difficult than the other way around |
| Supports JSON                                                      | Not Compatible with Oracle PL/SQL                                      |
| Adaptable to different use cases                                   | Not as suitable for larger sets of data.                               |
| Advance data security features                                     | Certain features locked behind a paywall                               |
| Well Documented                                                    | More difficult to scale than MariaDB                                   |

Resources: 
- https://www.hostinger.com/tutorials/mariadb-vs-mysql 

Resources for MySQL Installation:
- https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-22-04 

MySQL Usage Resources:
- https://dev.mysql.com/doc/mysql-getting-started/en/
