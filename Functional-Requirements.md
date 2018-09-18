## Project vision

We are building a statistical data collection tool for women's support centers.

The current problem is that this information is collected into big Excel sheets, which are not user friendly, have potential for manual mistakes, and are not great at processing that data. Replacing this with a database and a proper application will solve these problems.

The system will be used by consultants in the various support centers around Estonia, as well people assembling the reports based on the collected data.

The system will consist of a database, a frontend to input and request data from that database, and a backend to handle the requests and serve the data. More specifically, the data can be input by the consultants, saved to the database, and can be later accessed in the form of data or aggregated statistics for assembling a report.

## List of functional requirements

### General requirements
* The system should be usable offline. 


### User interface requirements

* The user interface shall be usable from web browsers running on desktops/laptops and tablets. 
* The user interface shall be in estonian. 

### User requirements

* The system shall provide admin configurable users' access controls based on districts. 
* The access controls shall differentiate between regular consultants, district leaders, and an administrative unit. 
* The system shall provide user authentication through a username/password system. 
* The system should provide user authentication through ID-card verification. 
* The system shall allow the creation of new users by the administrative unit.

### Data input requirements

* The input form should save filled out inputs to make sure they are not lost before submitting. 
* The input form shall ask for confirmation before submitting. 
* The input form shall save meta-data like who submitted it. 


## List of non-functional requirements

* The system should last minimally 5 years while being easily updateable and transferrable to a different host. (This can be measured by a reasonably knowledable person being able to set up the system in under an hour. )

* The system shall be able to handle upwards of 50 000 rows in the main database table, with a projected rise of 
__ADD THIS__ rows per year, with reasonable performance (For reqular usage, this can be measured by a request taking no more than 5 seconds, for report generation, it should complete within 30 minutes). 

* Apache 2.4.25
* MariaDB 10.2.6
* PHP 7.2.8
* 