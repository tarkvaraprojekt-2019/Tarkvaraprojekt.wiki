For the requirements not directly related to available functions but rather speed, stability or usability

### List of non-functional requirements

* (21) The server software shall be Apache 2.4.25 [#6][]
* (31) Victim info shall be stored in a database [#15][]
* (22) The database shall be MariaDB 10.2.6 [#7][]
* (23) The server scripting language shall be PHP 7.2.8
* (24) There shall be Continuous Integration to automatically deploy new changes and test them for correctness.
* (25) The system shall last at least 5 years while being easily updatable and transferable to a different host. (This can be measured by a reasonably knowledgeable person being able to set up the system in under an hour.)
* (26) The system shall be able to handle up to 50000 rows in the main database table per year, with a history of up to 5 years with reasonable performance. (95% of requests shall take no more than 5 seconds. Generating reports shall take no more than 5 minutes.) 
* (27) The system shall support at least 30 users using the application at the same time.
* (28) The system shall keep automatic backups for a week, and have a backup that is no older than 24 hours.
* (29) The system shall run at least on Google Chrome version 69.0, Safari 12.0, and Firefox 62.0.
* (30) The frontend will be written in ES7 with babel polyfilling to ES5. Main dependencies will be next.js, react.js and react-material-ui.