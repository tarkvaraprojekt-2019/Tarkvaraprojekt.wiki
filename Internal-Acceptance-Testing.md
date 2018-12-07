All uses cases have been covered by the following tests.  
Unless otherwise noted, all tested functionality is behaving as intended.

|Tested page/view|Tested functionality and result|
|-|-|
|Login page|Can not log in without a username and password, an appropriate error is raised.|
|Login page|Can not log in with non-existing credentials, an appropriate error is raised.|
|Login page|Can not log in with an incorrect password, an appropriate error is raised.|
|Login page|Can log in with correct credentials, am directed to the Overview page.|
|Login page|Accessing the login page while already being logged in directs me to the Overview page.|
|General application functionality|Log out button works. My authentication token is cleared, and I am redirected to the login page.|
|General application functionality|After logging out, I can no longer access the application and am redirected to the login page.|
|General application functionality|Sidebar can be expanded and collapsed.|
|General application functionality|All buttons on the sidebar take me to the corresponding page.|
|General application functionality|Sidebar only has the buttons that correspond to the currently logged in user privileges.|
|General application functionality|Regular users can not access functionality meant only for the administrators. That is, they can not see the list of accounts, can not edit them, can not up- or download copies of the database, etc. Nor can they do any of that with custom requests.|
|General application functionality|Deleted users can no longer access the application and are directed to the login screen.|
|General application functionality|Changing an user's password resets their token, meaning they can no longer access the application and are directed to the login screen.|
|Database backups (csv)|The from and to dates are prefilled to the last month's beginning and end dates. Tested also for special cases like the 29th of February.<br/>***This is not currently the case.***|
|Database backups (csv)|Data can be downloaded in a format compatible with Excel and contains all the columns of the given example form.|
|Database backups (csv)|The downloaded data is only that of the selected time period.<br/>***This is not currently the case.***|
|Database backups|The database can be downloaded and the resulting file is not in a human-readable format.<br/>***This is not currently the case.***|
|Database backups|The database can be uploaded and this replaces all data in the current database with that of the backup.<br/>***This is not currently the case.***|
|Report generation|The from and to dates are prefilled to the last month's beginning and end dates. Tested also for special cases like the 29th of February.<br/>***This is not currently the case.***|
|Report generation|The downloaded data is only that of the selected time period.<br/>***This is not currently the case.***|