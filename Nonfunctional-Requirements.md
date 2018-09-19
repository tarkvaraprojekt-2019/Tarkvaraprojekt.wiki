For the requirements not directly related to available functions but rather speed, stability or usability

### List of non-functional requirements

* It shall henceforth be known that the server software shall be Apache of version 2.4.25
* It shall henceforth be known that the database shall be MariaDB of version 10.2.6
* It shall henceforth be known that the server scripting language shall be PHP of version 7.2.8
* The system should last at least 5 years while being easily updatable and transferable to a different host. (This can be measured by a reasonably knowledgeable person being able to set up the system in under an hour.)
* The system shall be able to handle upwards of 50 000 rows in the main database table, with a projected rise of __ADD THIS__ rows per year, with reasonable performance. (For regular usage, this can be measured by a request taking no more than 5 seconds, for report generation, it should complete within 30 minutes.) 
* The system shall support at least 30 users using the application at the same time.
* The system will have a backup version of the database that is not older than __INSERT TIME__.
* The system shall run at least on Google Chrome version 69.0, Safari 12.0, and Firefox 62.0.