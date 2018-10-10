## Project vision

We are building a statistical data collection tool for women's support centers.

The current problem is that this information is collected into big Excel sheets, which are not user friendly, have potential for manual mistakes, and are not great at processing that data. Replacing this with a database and a proper application will solve these problems.

The system will be used by consultants in the various support centers around Estonia, as well people assembling the reports based on the collected data.

The system will consist of a database, a frontend (web application) to input and request data from that database, and a backend to handle the requests and serve the data. More specifically, the data can be input by the consultants, saved to the database, and can be later accessed in the form of data or aggregated statistics for assembling a report.

## List of functional requirements

### User management
* (1) Users shall be able to access the application through a username/password system.
* (2) Users shall be able to sign out of the application via an appropriate button.
* (3) Users shall be able to change their existing password via an appropriate button.
* (4) An administrator shall be able to create new accounts that can be used to access the system.
* (5) An administrator shall be able to delete existing accounts.

### Victim and incident management
* (7) Users shall be able to search for victims and their cases via their national identification number, name, phone number, and e-mail address.
* (9) Users shall be able to add new entries of domestic violence victims via an input form.
* (10) Users shall be able to add new entries of domestic violence cases for existing victims via an input form.
* (11) Users shall be able to modify existing entries of domestic violence victims via an input form.
* (12) Users shall be able to modify existing entries of domestic violence cases via an input form.

### Report creation
* (13) Administrators shall be able to download an aggregated report of the victim and incident data via designated button.
* (14) Administrators shall be able to customize the content of the aggregated report before downloading by selecting the desired timeframe and data columns.

### Backup management
* (15) Administrators shall be able to import existing victim and incident data into the database from .csv files via a designated import button.
* (16) Administrators shall be able to export victim and incident data for the chosen timeframe in a .csv format via a designated export button.
* (17) Administrators shall be able to download database backups from the server via a designated button.
* (18) Administrators shall be able to restore the database from an existing backup via a designated button.

#### [Detailed Functional Requirements](https://github.com/TornOne/Tarkvaraprojekt/wiki/Detailed-Functional-Requirements)