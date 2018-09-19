## Project vision

We are building a statistical data collection tool for women's support centers.

The current problem is that this information is collected into big Excel sheets, which are not user friendly, have potential for manual mistakes, and are not great at processing that data. Replacing this with a database and a proper application will solve these problems.

The system will be used by consultants in the various support centers around Estonia, as well people assembling the reports based on the collected data.

The system will consist of a database, a frontend (web application) to input and request data from that database, and a backend to handle the requests and serve the data. More specifically, the data can be input by the consultants, saved to the database, and can be later accessed in the form of data or aggregated statistics for assembling a report.

## List of functional requirements

### User interface requirements

* The user interface shall be usable from web browsers running on desktops/laptops and tablets. **non-functional?** 
* The user interface shall be in estonian. 

### General requirements
* The system should be usable offline. 

### User requirements
* The access controls of the system shall differentiate between regular consultants, district leaders, and an administrative unit. 
* The system shall provide the administrative user configurable access controls of other users based on districts. 
* The system shall provide user authentication through a username/password system. 
* The system shall allow users to sign out the application via an appropriate button.
* The system should provide user authentication through ID-card verification. **NOT CONFIRMED**
* The system shall allow the creation of new users by the administrative unit.
* The system shall allow the deletion of existing users by the administrative unit.
* The system shall allow to restrict the data modification rights of existing users by the administrative unit.
* Users shall be able to create statistical reports based on victim data and domestic violence cases.

### Victim search requirements
* Users shall be able to search for domestic violence victims only in the districts they have been assigned to.
* Users shall be able to search for domestic violence victims via their national identification number.
* Users shall be able to search for domestic violence victims via their name.
* Users shall be able to search for domestic violence victims via their phone number.
* Users shall be able to search for domestic violence victims via their e-mail address.

### Data input requirements
* The system shall allow to import existing data into database from .csv files.
* Users with appropriate rights shall be able to add new entries of domestic violence victims via an input form.
* Users with appropriate rights shall be able to modify existing entries of domestic violence victims via an input form.
* The input form should automatically save filled out inputs to make sure they are not lost before submitting. 
* The input form shall ask for confirmation before submitting. 
* The input form shall save submitted data to a cloud service.
* The input form shall save meta-data such as who submitted the form and the time of submission. 

### Data output requirements
* Victim and domestic violence data shall be able to be exported in .csv format
* Victim and domestic violence statistics shall be able to be exported in .pdf format