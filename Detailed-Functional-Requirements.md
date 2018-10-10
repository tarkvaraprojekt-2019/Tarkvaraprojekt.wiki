### Use Case UC-1: Logout
| | |
--- | ---
Related Requirements | [FR-2](https://github.com/tarkvaraprojekt-2019/Tarkvaraprojekt/wiki/Functional-Requirements)
Initiating Actor | User
Actor's Goal | To sign out of the application
Participating Actors | User's web browser
Preconditions | User is logged in
Postconditions | User is logged out

#### Flow of Events for Main Success Scenario:
-> 1. User clicks on the button "Logout" [#10]  
<- 2. System clears any cookies and other session-related info from User's web browser  
<- 3. System redirects User to the landing page  

### Use case UC-2: Search
| | |
--- | ---
Related Requirements | [FR-7](https://github.com/tarkvaraprojekt-2019/Tarkvaraprojekt/wiki/Functional-Requirements)
Initiating Actor | User
Actor's Goal | To find detail on victim and cases relating to a certain victim ID
Participating Actors | None worth mentioning
Preconditions | User is logged in
Postconditions | None worth mentioning

#### Flow of Events for Main Success Scenario:
-> 1. User enters a victim ID and clicks "Search"  
<- 2. System retrieves and displays victim information and the set of cases relating to that victim ID [#26], [#27]  

#### Flow of Events for Extensions (Alternate Scenarios):
2a. Victim ID is not associated with any cases or the User has insufficient rights to access them  
<- 1. System detects error and signals to the actor [#26], [#27]  
<- 2. System displays no victim information or cases  

### Use case UC-3: Login
| | |
--- | ---
Related Requirements | [FR-1](https://github.com/tarkvaraprojekt-2019/Tarkvaraprojekt/wiki/Functional-Requirements)
Initiating Actor | User
Actor's Goal | To sign into the application
Participating Actors | None worth mentioning
Preconditions | User is logged out; User is on the landing page of the application
Postconditions | User is logged in, User is on the overview page

#### Flow of Events for Main Success Scenario:
-> 1. User enters its username and password  
-> 2. User click on the button "SISENE"  
<- 3. System verifies entered infromation  
<- 4. Upon successful authentication the system directs the user to the overview page  

### Use case UC-4: Administrator adding new account
| | |
--- | ---
Related Requirements | [FR-4](https://github.com/tarkvaraprojekt-2019/Tarkvaraprojekt/wiki/Functional-Requirements)
Initiating Actor | Administrator
Actor's Goal | To create a new account
Participating Actors | Table of accounts
Preconditions | Administrator is logged in; Administrator is on page "Kasutajad"
Postconditions | Administrator is logged in, an entry has been added to table of accounts

#### Flow of Events for Main Success Scenario:
-> 1. Administrator clicks on the button "Lisa kasutaja" 
-> 2. Administrator enters the new user's name, username and password  
-> 3. Administrator selects the new user's district from a drop-down list  
-> 4. Administrator clicks on the button "Kinnita"    
<- 5. Administrator is notified by the system that a new account has been made  
<- 6. The table of accounts is updated with the new account entry  

#### Flow of Events for Extensions (Alternate Scenarios):
2a. Administrator has left either new user's name, username, or password field empty  
<- 1. System detects error and signals to the actor via highlighting empty fields  
3a. Administrator has not selected a district for the new user  
<- 1. System detects error and signals to the actor via highlighting the empty field  

### Use case UC-5: Administrator deleting existing account
| | |
--- | ---
Related Requirements | [FR-5](https://github.com/tarkvaraprojekt-2019/Tarkvaraprojekt/wiki/Functional-Requirements)
Initiating Actor | Administrator
Actor's Goal | To delete an new account
Participating Actors | Table of accounts, User
Preconditions | Administrator is logged in; Administrator is on page "Kasutajad", User to be deleted is listed on the table of accounts
Postconditions | Administrator is logged in, the deleted user has been removed to table of accounts, the deleted user cannot access the application

#### Flow of Events for Main Success Scenario:
-> 1. Administrator locates the user to be deleted on the table of accounts   
-> 2. Administrator clicks the button named delete located next to the user's entry   
<- 3. The system asks for confirmation via pop up window  
-> 4. Administrator confirms its selection      
<- 5. The system restricts the deleted user's access to the application  
<- 6. The table of accounts is updated with the removal of the deleted account   

#### Flow of Events for Extensions (Alternate Scenarios):
4a. Administrator has cancelled its deletion by clicking on the button "Cancel"  
<- 1. System closes its pop up window and the table of account is unchanged  

### Use case UC-6: Adding new domestic violence victims
| | |
--- | ---
Related Requirements | [FR-9](https://github.com/tarkvaraprojekt-2019/Tarkvaraprojekt/wiki/Functional-Requirements)
Initiating Actor | User
Actor's Goal | To add a new domestic violence victim entry
Participating Actors | None worth mentioning
Preconditions | User is logged in, User is on overview page
Postconditions | User is logged in, the added victim can be found via UC-2

#### Flow of Events for Main Success Scenario:
-> 1. Include::Search (UC-2) - User has determined that the victim is not listed in the database  
-> 2. User clicks the button named "UUS ISIK"   
-> 3. User fills out the required form inputs (first name, last name?) and optional inputs if they exist  
-> 4. User selects the region from where the entry is being made via drop-down list  
-> 5. Administrator confirms its selection by pressing the button "SALVESTA"    
 

#### Flow of Events for Extensions (Alternate Scenarios):
5a. Administrator has cancelled its deletion by clicking on the button "TÜHISTA"  
<- 1. System redirects the user to the overview page and the new victim is not added to database 

### Use case UC-7: Changing existing password
| | |
--- | ---
Related Requirements | [FR-3](https://github.com/tarkvaraprojekt-2019/Tarkvaraprojekt/wiki/Functional-Requirements)
Initiating Actor | User
Actor's Goal | To change their existing password
Participating Actors | None worth mentioning
Preconditions | User is logged in, User is on page "SÄTTED"
Postconditions | User is logged in

#### Flow of Events for Main Success Scenario:
-> 1. User clicks the button named "MUUDA PAROOLI" and is redirected to page named "MUUDA PAROOLI"   
-> 2. User enters their new password in the fields "UUS PAROOL ESIMEST KORDA" and "UUS PAROOL TEIST KORDA"  
-> 3. User confirms its selection by pressing the button "SALVESTA"  
-> 4. System edits the database entry of the user's password
<- 5. User is notified by the system that their password has changed  
 

#### Flow of Events for Extensions (Alternate Scenarios):
2a. User has entered mismatching passwords in the two fields  
<- 1. System notifies the user of mismatching passwords and highlights the two fields. Password is unchanged.  
2b. User has entered a password that is not 8 characters long (**EXTRA CONDITIONS**)  
<- 1. System notifies the user of incorrect password type and highlights the two fields. Password is unchanged. 
3a. User clicks "TÜHISTA" button instead of "SALVESTA"
<- 1. User is redirected back to page "SÄTTED". Password is unchanged.  
4a. System fails to edit the user's password  
<- 1. System notifies the user of an unknown error. Password is unchanged.  

### Use case UC-8: Add new entry of domestic violence case for existing victims
| | |
--- | ---
Related Requirements | [FR-10](https://github.com/tarkvaraprojekt-2019/Tarkvaraprojekt/wiki/Functional-Requirements)
Initiating Actor | User
Actor's Goal | To add a new case for an existing victim
Participating Actors | Victim
Preconditions | User is logged in, An entry of the victim exists in the database, User is on Victim's page, User has received information about the victim's case
Postconditions | User is logged in, Victim page has an entry in the cases table

#### Flow of Events for Main Success Scenario:
-> 1. User clicks the button named "LISA JUHTUM"   
-> 2. User is redirected to a page named "LISA UUS JUHTUM"  
-> 3. User fills out the required fields with the information received from victim    
-> 4. User confirms the validity of the infromation by pressing the button "SALVESTA"   
-> 5. System saves the case to the database   
<- 6. User is notified by the system that the case has been added  
<- 7. User is redirected to the victim's page  
 

#### Flow of Events for Extensions (Alternate Scenarios):
4a. User has left some required fields empty   
<- 1. The empty field is highlighted upon losing focus  
<- 2. System does not save the case to the database. User stays on the same page.  
4b. User clicks "TÜHISTA" button instead of "SALVESTA"  
<- 1. System does not save the case to the database. User is redirected back to the victim's page.  

### Use case UC-9: Modify existing entry of domestic violence case for existing victims
| | |
--- | ---
Related Requirements | [FR-12](https://github.com/tarkvaraprojekt-2019/Tarkvaraprojekt/wiki/Functional-Requirements)
Initiating Actor | User
Actor's Goal | To modify an existing case for an existing victim
Participating Actors | Victim
Preconditions | User is logged in, An entry of the victim exists in the database, User is on Victim's page, User has received new information about the victim's case, Victim page has an entry in the cases table
Postconditions | User is logged in, The modified case entry is visible in the cases table

#### Flow of Events for Main Success Scenario:
-> 1. User clicks the button named "MUUDA JUHTUMIT" next to the case they wish to change   
-> 2. User is redirected to a page named "MUUDA JUHTUMIT" where fields are autofilled with pre-existing info      
-> 3. User fills out the appropriate fields with the new information received from the victim  
-> 4. User confirms the validity of the infromation by pressing the button "SALVESTA"   
-> 5. System saves the case to the database   
<- 6. User is notified by the system that the case has been changed  
<- 7. User is redirected to the victim's page  
 

#### Flow of Events for Extensions (Alternate Scenarios):
4a. User has left some required fields empty that were previously filled
<- 1. The empty field is highlighted upon losing focus  
<- 2. System does not save the modified case to the database. User stays on the same page.  
4b. User clicks "TÜHISTA" button instead of "SALVESTA"  
<- 1. System does not save the modified case to the database. User is redirected back to the victim's page.  

### Use case UC-10: Modify existing entry of domestic violence victims
| | |
--- | ---
Related Requirements | [FR-11](https://github.com/tarkvaraprojekt-2019/Tarkvaraprojekt/wiki/Functional-Requirements)
Initiating Actor | User
Actor's Goal | To modify an existing victim's information
Participating Actors | Victim
Preconditions | User is logged in, An entry of the victim exists in the database, User is on Victim's page, User has received new information about the victim
Postconditions | User is logged in

#### Flow of Events for Main Success Scenario:
-> 1. User clicks the button named "MUUDA ISIKUANDMEID"  
<- 2. Fields about the victim that were previously not modifiable become modifiable   
<- 3. The button "MUUDA JUHTUMIT" is replaced with buttons "SALVESTA" and "TÜHISTA"  
-> 4. User fills out the appropriate fields with the new information about the victim  
-> 5. User confirms the validity of the infromation by pressing the button "SALVESTA"   
-> 6. System saves the new information to the database   
<- 7. Buttons "SALVESTA" and "TÜHISTA" are replaced with "MUUDA ISIKUANDMEID" 
<- 8. Modifiable fields become again unmodifiable  
<- 9. User is notified by the system that information about the victim has been changed  
 

#### Flow of Events for Extensions (Alternate Scenarios):
4a. User has left some required fields empty that were previously filled  
<- 1. The empty field is highlighted upon losing focus  
<- 2. System does not save the modified information to the database. User stays on the same view.  
4b. User clicks "TÜHISTA" button instead of "SALVESTA"  
<- 1. System does not save the modified information to the database. The victim data is replaced with previous information.  

### Use case UC-11: Download aggregated report
| | |
--- | ---
Related Requirements | [FR-13](https://github.com/tarkvaraprojekt-2019/Tarkvaraprojekt/wiki/Functional-Requirements) [FR-14](https://github.com/tarkvaraprojekt-2019/Tarkvaraprojekt/wiki/Functional-Requirements) 
Initiating Actor | Administrator
Actor's Goal | To download an aggregated report of the victim and incident data
Participating Actors | None worth mentioning
Preconditions | Administrator is logged in, Administrator is on page "ARUANDLUS"
Postconditions | Administrator is logged in

#### Flow of Events for Main Success Scenario:
-> 1. Administrator selects the beginning of the timeframe from where data is collected by clicking on the calendar button named "ANDMED ALATES KUUPÄEVAST:"    
-> 2. Administrator selects the ending of the timeframe from where data is collected by clicking on the calendar button named "ANDMED KUNI KUUPÄEVAST"    
-> 3. Administrator selects the attributes related to the victim that they wish to export from the column named "ISIKU ATRIBUUDID"  
-> 4. Administrator selects the attributes related to the cases that they wish to export from the column named "JUHTUMI ATRIBUUDID"  
-> 5. Administrator clicks on the button "LAADI ANDMED ALLA" to download the data  
<- 6. System notifies the administrator when the data has finished downloading  

#### Flow of Events for Extensions (Alternate Scenarios):
1a. Administrator selects the beginning of the timeframe but not the ending  
<- 1. System interprets this as selecting data from the selected date to the current date  
2a. Administrator selects the ending of the timeframe but not the beginning  
<- 1. System interprets this as selecting data from the first entry to the selected date  
3-4a. Administrator does not select any attributes  
<- 1. System notifies the administrator that at least one attribute has to be selected. The report is not downloaded and the administrator stays on the same page.  
5a. Administrator clicks the button "TAGASI" instead  
<- 1. System redirects the administrator to the page where they clicked from to the page "ARUANDLUS".  
  
### Use case UC-12: Import existing victim and incident data
| | |
--- | ---
Related Requirements | [FR-15](https://github.com/tarkvaraprojekt-2019/Tarkvaraprojekt/wiki/Functional-Requirements) 
Initiating Actor | Administrator
Actor's Goal | To import a .csv file containing existing victim and incident data to the system
Participating Actors | None worth mentioning
Preconditions | Administrator is logged in, Administrator is on page "VARUNDUS", Administrator has a .csv file containing existing victim and incident data
Postconditions | Administrator is logged in, database contains data from imported .csv file

#### Flow of Events for Main Success Scenario:  
-> 1. Administrator clicks on the button "IMPORDI ANDMED ANDMEBAASI"     
-> 2. Administrator selects a .csv file to be imported  
<- 3. The system asks for confirmation to import this file  
-> 4. Administrator confirms their selection  
-> 5. The system adds .csv file data into the database  
<- 6. System notifies the administrator when the database has finished updating the data   

#### Flow of Events for Extensions (Alternate Scenarios):
2a. Administrator a file that is not .csv or contains inappropriate data  
<- 1. System notifies the administrator that the data could not be imported. Database is unchanged and administrator stays on page "VARUNDUS"   
3a. Administrator cancels their selection   
<- 1. Database is unchanged and user stays on page "VARUNDUS" 

### Use case UC-13: Download database backup
| | |
--- | ---
Related Requirements | [FR-17](https://github.com/tarkvaraprojekt-2019/Tarkvaraprojekt/wiki/Functional-Requirements) 
Initiating Actor | Administrator
Actor's Goal | To obtain a backup of the application's database
Participating Actors | None worth mentioning
Preconditions | Administrator is logged in, Administrator is on page "VARUNDUS", Administrator has sufficient storage room on their computer
Postconditions | Administrator is logged in, Administrator has a backup version of the database

#### Flow of Events for Main Success Scenario:  
-> 1. Administrator clicks on the button "EXPORDI ANDMEBAAS"     
-> 2. The system creates a backup file for downloading  
<- 3. The system initiates the download into the administrators computer  
<- 4. System notifies the administrator when the backup file has been downloaded  

#### Flow of Events for Extensions (Alternate Scenarios):
2a. System fails to create backup file  
<- 1. System notifies the administrator that the backup could not be exported. Database is unchanged and administrator stays on page "VARUNDUS"    

### Use case UC-14: Restore database
| | |
--- | ---
Related Requirements | [FR-18](https://github.com/tarkvaraprojekt-2019/Tarkvaraprojekt/wiki/Functional-Requirements) 
Initiating Actor | Administrator
Actor's Goal | To import a database backup file to restore the database to a certain version
Participating Actors | None worth mentioning
Preconditions | Administrator is logged in, Administrator is on page "VARUNDUS", Administrator has a backup database file
Postconditions | Administrator is logged in, database is restored to the backup version

#### Flow of Events for Main Success Scenario:  
-> 1. Administrator clicks on the button "TAASTA ANDMEBAAS VARUNDUSFAILIGA"    
-> 2. Administrator selects the backup file to be used  
<- 3. The system asks for confirmation to import this file 
-> 4. Administrator confirms their selection  
-> 5. The system modifies the database to correspond to the backup file  
<- 6. System notifies the administrator when the database has finished being restored to the backup version

#### Flow of Events for Extensions (Alternate Scenarios):
2a. Administrator a file that is not a database backup file  
<- 1. System notifies the administrator that the database could not be restored to an earlier version. Database is unchanged and administrator stays on page "VARUNDUS"   
3a. Administrator cancels their selection   
<- 1. Database is unchanged and user stays on page "VARUNDUS" 

### Use case UC-15: Export existing victim and incident data
| | |
--- | ---
Related Requirements | [FR-16](https://github.com/tarkvaraprojekt-2019/Tarkvaraprojekt/wiki/Functional-Requirements) 
Initiating Actor | Administrator
Actor's Goal | To export .csv file containing existing victim and incident data from the system
Participating Actors | None worth mentioning
Preconditions | Administrator is logged in, Administrator is on page "VARUNDUS", Administrator has sufficient storage on their computer for the .csv file
Postconditions | Administrator is logged in, Administrator has a .csv file containing all existing victim and incident data

#### Flow of Events for Main Success Scenario:  
-> 1. Administrator clicks on the button "EKSPORDI ANDMED ANDMEBAASIST"      
-> 2. The system prepares a .csv file to be downloaded containing all existing victim and incident data  
<- 3. The system initiates the download of the .csv file.  
<- 6. System notifies the administrator when the database has finished downloading the .csv data   

#### Flow of Events for Extensions (Alternate Scenarios):
2a. System fails to create .csv file  
<- 1. System notifies the administrator that the .csv file could not be exported. Database is unchanged and administrator stays on page "VARUNDUS"    

<!--- "Automatic" issue linking --->
[#1]: https://github.com/TornOne/Tarkvaraprojekt/issues/1
[#2]: https://github.com/TornOne/Tarkvaraprojekt/issues/2
[#3]: https://github.com/TornOne/Tarkvaraprojekt/issues/3
[#4]: https://github.com/TornOne/Tarkvaraprojekt/issues/4
[#5]: https://github.com/TornOne/Tarkvaraprojekt/issues/5
[#6]: https://github.com/TornOne/Tarkvaraprojekt/issues/6
[#7]: https://github.com/TornOne/Tarkvaraprojekt/issues/7
[#8]: https://github.com/TornOne/Tarkvaraprojekt/issues/8
[#9]: https://github.com/TornOne/Tarkvaraprojekt/issues/9
[#10]: https://github.com/TornOne/Tarkvaraprojekt/issues/10
[#11]: https://github.com/TornOne/Tarkvaraprojekt/issues/11
[#12]: https://github.com/TornOne/Tarkvaraprojekt/issues/12
[#13]: https://github.com/TornOne/Tarkvaraprojekt/issues/13
[#14]: https://github.com/TornOne/Tarkvaraprojekt/issues/14
[#15]: https://github.com/TornOne/Tarkvaraprojekt/issues/15
[#16]: https://github.com/TornOne/Tarkvaraprojekt/issues/16
[#17]: https://github.com/TornOne/Tarkvaraprojekt/issues/17
[#18]: https://github.com/TornOne/Tarkvaraprojekt/issues/18
[#19]: https://github.com/TornOne/Tarkvaraprojekt/issues/19
[#20]: https://github.com/TornOne/Tarkvaraprojekt/issues/20
[#21]: https://github.com/TornOne/Tarkvaraprojekt/issues/21
[#22]: https://github.com/TornOne/Tarkvaraprojekt/issues/22
[#23]: https://github.com/TornOne/Tarkvaraprojekt/issues/23
[#24]: https://github.com/TornOne/Tarkvaraprojekt/issues/24
[#25]: https://github.com/TornOne/Tarkvaraprojekt/issues/25
[#26]: https://github.com/TornOne/Tarkvaraprojekt/issues/26
[#27]: https://github.com/TornOne/Tarkvaraprojekt/issues/27
[#28]: https://github.com/TornOne/Tarkvaraprojekt/issues/28
[#29]: https://github.com/TornOne/Tarkvaraprojekt/issues/29
[#30]: https://github.com/TornOne/Tarkvaraprojekt/issues/30
[#31]: https://github.com/TornOne/Tarkvaraprojekt/issues/31
[#32]: https://github.com/TornOne/Tarkvaraprojekt/issues/32
[#33]: https://github.com/TornOne/Tarkvaraprojekt/issues/33
[#34]: https://github.com/TornOne/Tarkvaraprojekt/issues/34
[#35]: https://github.com/TornOne/Tarkvaraprojekt/issues/35
[#36]: https://github.com/TornOne/Tarkvaraprojekt/issues/36