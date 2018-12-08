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
|Report generation|All the columns listed in the given example form are selectable and the downloaded data contains all the selected data.<br/>***This is not currently the case.***|
|Report generation|Selecting only a few columns will only download data from those columns.<br/>***This is not currently the case.***|
|Account management|It is possible to create a new account.|
|Account management|It is not possible to create an account with the same name as an existing account.|
|Account management|It is possible to change the password of an account.|
|Account management|It is possible to change your own password, even as a non-administrator.|
|Account management|It is possible to change the admin status of an account.|
|Account management|It is not possible to change the admin status of your own account.|
|Account management|It is possible to delete an account.|
|Account management|It is not possible to delete your own account.|
|Account management|It is not possible to create or change a password if you type the password incorrectly the second time.|
|Account management|It is not possible to create an account with a password shorter than 6 characters.|
|Account management|It is possible to create and log in with an account with special characters in its name and password.<br/>***This is not currently the case.***|
|Victim search|It is possible to search for a victim by any one of the fields. No non-matching results are returned.|
|Victim search|It is possible to search for a victim by multiple fields at once. Only results matching all fields are returned.|
|Victim search|Searching by first or last name also finds names that are close to the name searched for.|
|Victim search|Search results are cleared when not finding any victims.|
|Victim search|Clicking on a victim takes you to that victim's page.|
|Adding new victims|Clicking the add victim button takes you to the victim adding screen.|
|Adding new victims|Clicking dismiss takes you back to the victim search screen.|
|Adding new victims|It is not possible to add a victim with no information.|
|Adding new victims|It is not possible to add a victim with a duplicate national id, phone number, or e-mail address.|
|Adding new victims|It is not possible to add a victim with letters, negative or decimal numbers as a national id or phone number.|
|Adding new victims|It is not possible to add a victim with something else than an @ symbol and at least a letter on both sides as their email, if anything.|
|Adding new victims|It is possible to add a new victim.|
|Adding new victims|Adding a victim directs you to that victim's page.|
|Changing victim information|It is not possible to change the victim ID, editing date, or last editor.<br/>***This is not currently the case.***|
|Changing victim information|It is not possible to modify a victim to have letters, negative or decimal numbers as a national id or phone number.|
|Changing victim information|It is not possible to remove all information from a victim.|
|Changing victim information|It is possible to change victim information.|
|Changing victim information|The back button takes you back to the victim search screen.|
|Adding new incidents|Clicking the new incident button takes you to the incident creation screen.|
|Adding new incidents|All fields are correctly pre-filled to their default values.|
|Adding new incidents|Cancel takes you back to the corresponding victim screen.|
|Adding new incidents|It is not possible to enter letters, or negative or decimal numbers into number fields.|
|Adding new incidents|It is possible to add a new incident. The save button takes you to the newly created incident's screen.|
|Modifying incidents|The incident is not modifiable until the edit button is clicked.|
|Modifying incidents|It is not possible to change the editing date or last editor.<br/>***This is not currently the case.***|
|Modifying incidents|Cancel reverts all made changes and turns the form uneditable again.<br/>***This is not currently the case.***|
|Modifying incidents|It is possible to edit an incident. The save button saves all made changes.|
|Modifying incidents|It is possible to select an existing session from the attached session list.|
|Adding new sessions|Clicking the add new session button takes you to the new session creation screen.|
|Adding new sessions|The session date is pre-filled to the current date and all other fields are at their default values.|
|Adding new sessions|Cancel takes you back to the corresponding incident screen.|
|Adding new sessions|It is not possible to add incorrect formats into the number fields. i.e. non-quarter fractions into the decimal number fields.<br/>***This is not currently the case.***|
|Adding new sessions|It is possible to add a new session. The save button takes you to the newly created session's screen.|
|Modifying sessions|The session is not modifiable until the edit button is clicked.|
|Modifying sessions|It is not possible to change the editing date or last editor.<br/>***This is not currently the case.***|
|Modifying sessions|Cancel reverts all made changes and turns the form uneditable again.|
|Modifying sessions|It is possible to edit a session. The save button saves all made changes.|
|Modifying sessions|The back button takes you back to the corresponding incident screen.|
|TO BE DETERMINED|A victim's ID can be entered, and the delete button removes that victim and all their sessions and incidents from the system.***This is not currently the case.***|