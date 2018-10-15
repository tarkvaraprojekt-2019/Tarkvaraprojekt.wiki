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
-> 1. User clicks on the button "Logi välja"  [Vaade prototüübile](https://i.imgur.com/QaBhJk2.jpg)  
<- 2. System clears any cookies and other session-related info from User's web browser  
<- 3. System redirects User to the landing page [Vaade prototüübile](https://i.imgur.com/zqqQx5g.jpg)  

### Use case UC-2: Search
| | |
--- | ---
Related Requirements | [FR-7](https://github.com/tarkvaraprojekt-2019/Tarkvaraprojekt/wiki/Functional-Requirements)
Initiating Actor | User, Victim
Actor's Goal | To find details on a victim and cases relating to them
Participating Actors | None worth mentioning
Preconditions | User is logged in
Postconditions | None worth mentioning

#### Flow of Events for Main Success Scenario:
-> 1. User fills the search field with information supposedly related to the victim, and clicks "Otsi" [Vaade prototüübile](https://i.imgur.com/Js2Zaqg.jpg)   
<- 2. System retrieves and displays a list of all found victims  [Vaade prototüübile](https://i.imgur.com/k8NKTbZ.jpg)   
-> 3. User clicks on a victim  
<- 4. System redirects User to the victim's page  [Vaade prototüübile](https://i.imgur.com/PgykdfV.jpg)   

#### Flow of Events for Extensions (Alternate Scenarios):
2a. Inserted information is not associated with any victim  
<- 1. System detects error and signals to the actor  [Vaade prototüübile](https://i.imgur.com/kiOWzDV.jpg)  
<- 2. System displays no victims

### Use case UC-3: Login
| | |
--- | ---
Related Requirements | [FR-1](https://github.com/tarkvaraprojekt-2019/Tarkvaraprojekt/wiki/Functional-Requirements)
Initiating Actor | User
Actor's Goal | To sign into the application
Participating Actors | None worth mentioning
Preconditions | User is logged out, User is on the landing page of the application
Postconditions | User is logged in, User is on the overview page

#### Flow of Events for Main Success Scenario:
-> 1. User enters their username and password   [Vaade prototüübile](https://i.imgur.com/gdeCHlL.jpg)  
-> 2. User click on the button "SISENE"  
<- 3. System verifies entered information  
<- 4. Upon successful authentication the system directs the user to the overview page  

#### Flow of Events for Extensions (Alternate Scenarios):
3a. System verifies login credentials as incorrect  
<- 1. System detects error and signals to the actor  [Vaade prototüübile](https://i.imgur.com/lYv1LyG.jpg)  
<- 2. User stays on login page 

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
-> 1. Administrator clicks on the button "Lisa kasutaja"  [Vaade prototüübile](https://i.imgur.com/8EXzd5P.jpg)  
-> 2. Administrator enters the new user's username and password  [Vaade prototüübile](https://i.imgur.com/AL7EIFc.jpg)  
-> 3. Administrator clicks on the button "Salvesta"    
<- 4. The table of accounts is updated with the new account entry  [Vaade prototüübile](https://i.imgur.com/3xSdIyN.jpg)  

#### Flow of Events for Extensions (Alternate Scenarios):
2a. Administrator has left either new user's username, or password field empty  
<- 1. System detects error and signals to the actor via highlighting empty fields  [Vaade prototüübile](https://i.imgur.com/trmiFf6.jpg)  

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
-> 2. Administrator clicks the trash bin button located next to the user's entry   
<- 3. The system asks for confirmation via pop up window   [Vaade prototüübile](https://i.imgur.com/02xo47d.jpg)  
-> 4. Administrator confirms its selection      
<- 5. The system removes the deleted user's login details from the database  
<- 6. The table of accounts is updated with the removal of the deleted account [Vaade prototüübile](https://i.imgur.com/o6CwfP2.jpg)  

#### Flow of Events for Extensions (Alternate Scenarios):
2a. Administrator tries to delete themselves  
<- 1. System does not allow to delete administrator and displays an error. Table of accounts is unchanged.  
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
-> 3. User fills out the form inputs the user has information about [Vaade prototüübile](https://i.imgur.com/HXyZTEd.jpg)    
-> 4. Administrator confirms its selection by pressing the button "SALVESTA"

### Use case UC-7: Changing existing password
| | |
--- | ---
Related Requirements | [FR-3](https://github.com/tarkvaraprojekt-2019/Tarkvaraprojekt/wiki/Functional-Requirements)
Initiating Actor | User
Actor's Goal | To change their existing password
Participating Actors | None worth mentioning
Preconditions | User is logged in, User is on page "Kasutajad"
Postconditions | User is logged in

#### Flow of Events for Main Success Scenario:
-> 1. User clicks the button named "LÄHTESTA" and is redirected to page named "LÄHTESTA PAROOL" [Vaade prototüübile](https://i.imgur.com/1hTYx9y.jpg)   
-> 2. User enters their new password in the fields "UUS PAROOL ESIMEST KORDA" and "UUS PAROOL TEIST KORDA"   [Vaade prototüübile](https://i.imgur.com/niVEeBN.jpg)   
-> 3. User confirms its selection by pressing the button "SALVESTA"  
-> 4. System edits the database entry of the user's password   

#### Flow of Events for Extensions (Alternate Scenarios):
2a. User has entered mismatching passwords in the two fields  
<- 1. System notifies the user of mismatching passwords and highlights the two fields. Password is unchanged.   [Vaade prototüübile](https://i.imgur.com/NSu92QO.jpg)   
2b. User has entered a password that is not at least 8 characters long  
<- 1. System notifies the user of incorrect password type and highlights the two fields. Password is unchanged.  [Vaade prototüübile](https://i.imgur.com/iPgPEXO.jpg)     
3a. User clicks "TÜHISTA" button instead of "SALVESTA"  
<- 1. User is redirected back to page "KASUTAJAD". Password is unchanged.  
4a. System fails to edit the user's password  
<- 1. System notifies the user of an unknown error. Password is unchanged. [Vaade prototüübile](https://i.imgur.com/5QVuERZ.jpg)     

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
-> 1. User clicks the button named "UUS JUHTUM"  
-> 2. User is redirected to the case's page  [Vaade prototüübile](https://i.imgur.com/tdtdL1z.jpg)     
-> 3. User fills out the required fields with the information received from victim   [Vaade prototüübile](https://i.imgur.com/c84NuLs.jpg)  
-> 4. User confirms the validity of the information by pressing the button "SALVESTA"  
-> 5. System saves the case to the database

#### Flow of Events for Extensions (Alternate Scenarios):
4a. User has left some required fields empty  
<- 1. The empty field is highlighted upon losing focus   [Vaade prototüübile](https://i.imgur.com/qcsPjud.jpg)  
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
-> 1. User clicks the button named "MUUDA JUHTUMIT" next to the case they wish to change   [Vaade prototüübile](https://i.imgur.com/TOC8JB8.jpg)  
-> 2. User is redirected to the case's page where fields are autofilled with existing info      
-> 3. User fills out the appropriate fields with the new information received from the victim   [Vaade prototüübile](https://i.imgur.com/2e1qp5x.jpg)  
-> 4. User confirms the validity of the information by pressing the button "SALVESTA"   
-> 5. System saves the case to the database  
<- 6. User is redirected to the victim's page  

#### Flow of Events for Extensions (Alternate Scenarios):
4a. User has left some required fields empty that were previously filled  
<- 1. The empty field is highlighted upon losing focus   [Vaade prototüübile](https://i.imgur.com/l5Cii1n.jpg)  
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
-> 1. User clicks the button named "MUUDA ISIKUANDMEID"   [Vaade prototüübile](https://i.imgur.com/vTyrV5L.jpg)  
<- 2. Fields about the victim that were previously not modifiable become modifiable   
<- 3. The button "MUUDA ISIKUANDMEID" is replaced with buttons "SALVESTA" and "TÜHISTA"  [Vaade prototüübile](https://i.imgur.com/1Fu313D.jpg)   
-> 4. User fills out the appropriate fields with the new information about the victim   [Vaade prototüübile](https://i.imgur.com/ZlMJIOg.jpg)   
-> 5. User confirms the validity of the information by pressing the button "SALVESTA"   
-> 6. System saves the new information to the database   
<- 7. Buttons "SALVESTA" and "TÜHISTA" are replaced with "MUUDA ISIKUANDMEID"   
<- 8. Modifiable fields become again unmodifiable  

#### Flow of Events for Extensions (Alternate Scenarios):
4a. User clicks "TÜHISTA" button instead of "SALVESTA"  
<- 1. System does not save the modified information to the database. The victim data is replaced with previous information.  

### Use case UC-11: Download aggregated report
[Vaade prototüübile](https://i.imgur.com/Bi2sNVz.png)

| | |
--- | ---
Related Requirements | [FR-13](https://github.com/tarkvaraprojekt-2019/Tarkvaraprojekt/wiki/Functional-Requirements) [FR-14](https://github.com/tarkvaraprojekt-2019/Tarkvaraprojekt/wiki/Functional-Requirements) 
Initiating Actor | Administrator
Actor's Goal | To download an aggregated report of the victim and incident data
Participating Actors | None worth mentioning
Preconditions | Administrator is logged in, Administrator is on page "ARUANDLUS"
Postconditions | Administrator is logged in

#### Flow of Events for Main Success Scenario:
-> 1. Administrator selects the beginning of the timeframe from where data is collected by clicking on the calendar button named "ALATES KUUPÄEVAST"    
-> 2. Administrator selects the ending of the timeframe from where data is collected by clicking on the calendar button named "KUNI KUUPÄEVANI"    
-> 3. Administrator selects the attributes related to the cases that they wish to export from the given columns  
<- 4. System notifies the administrator when the report is ready for download  
-> 5. Administrator clicks on the button "LAADI ARUANNE ALLA" to download the report  

#### Flow of Events for Extensions (Alternate Scenarios):
1a. Administrator does not select the end of the timeframe  
<- 1. System interprets this as selecting data to the current date  
2a. Administrator does not select the start of the timeframe  
<- 1. System interprets this as selecting data from the first entry  
3a. Administrator does not select any attributes  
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
-> 1. Administrator clicks on the button "LAE ÜLES" under section "Põhitabeli CSV"  [Vaade prototüübile](https://i.imgur.com/2Dx9HMT.jpg)   
-> 2. Administrator selects a .csv file to be imported  [Vaade prototüübile](https://i.imgur.com/ogZsOhO.jpg)   
<- 3. The system asks for confirmation to import this file  [Vaade prototüübile](https://i.imgur.com/c5Xw7vx.jpg)  
-> 4. Administrator confirms their selection  
-> 5. The system adds .csv file data into the database  

#### Flow of Events for Extensions (Alternate Scenarios):
2a. Administrator imports a file that is not .csv or contains inappropriate data  
<- 1. System notifies the administrator that the data could not be imported. Database is unchanged and administrator stays on page "VARUNDUS"   [Vaade prototüübile](https://i.imgur.com/bqvAoh0.jpg )  
3a. Administrator cancels their selection   
<- 1. Database is unchanged and user stays on page "VARUNDUS" 

### Use case UC-13: Download database backup
| | |
--- | ---
Related Requirements | [FR-17](https://github.com/tarkvaraprojekt-2019/Tarkvaraprojekt/wiki/Functional-Requirements) 
Initiating Actor | Administrator
Actor's Goal | To obtain a backup of the application's database
Participating Actors | None worth mentioning
Preconditions | Administrator is logged in, Administrator is on page "VARUNDUS"
Postconditions | Administrator is logged in, Administrator has a backup version of the database

#### Flow of Events for Main Success Scenario:  
-> 1. Administrator clicks on the button "LAE ALLA" under section "Andmebaasi varukoopia"     
-> 2. The system creates a backup file for downloading  
<- 3. System notifies the administrator when the backup file is ready for downloading   [Vaade prototüübile](https://i.imgur.com/gkBYftp.jpg)  
<- 4. The system initiates the download into the administrators computer  

#### Flow of Events for Extensions (Alternate Scenarios):
2a. System fails to create backup file  
<- 1. System notifies the administrator that the backup could not be exported. Database is unchanged and administrator stays on page "VARUNDUS"    [Vaade prototüübile](https://i.imgur.com/ekKPjC7.jpg)  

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
-> 1. Administrator clicks on the button "LAE ÜLES" under section "Andmebaasi varukoopia"    
-> 2. Administrator selects the backup file to be used  [Vaade prototüübile](https://i.imgur.com/OyJz63t.jpg)  
<- 3. The system asks for confirmation to import this file  [Vaade prototüübile](https://i.imgur.com/ezQljP3.jpg)  
-> 4. Administrator confirms their selection  
-> 5. The system modifies the database to correspond to the backup file  
<- 6. System notifies the administrator when the database has finished being restored to the backup version   [Vaade prototüübile](https://i.imgur.com/KszCiiB.jpg)   

#### Flow of Events for Extensions (Alternate Scenarios):
2a. Administrator a file that is not a database backup file  
<- 1. System notifies the administrator that the database could not be restored to an earlier version. Database is unchanged and administrator stays on page "VARUNDUS"   [Vaade prototüübile](https://i.imgur.com/avAO6aQ.jpg)  
3a. Administrator cancels their selection   
<- 1. Database is unchanged and user stays on page "VARUNDUS" 

### Use case UC-15: Export existing victim and incident data
| | |
--- | ---
Related Requirements | [FR-16](https://github.com/tarkvaraprojekt-2019/Tarkvaraprojekt/wiki/Functional-Requirements) 
Initiating Actor | Administrator
Actor's Goal | To export .csv file containing existing victim and incident data from the system
Participating Actors | None worth mentioning
Preconditions | Administrator is logged in, Administrator is on page "VARUNDUS"
Postconditions | Administrator is logged in, Administrator has a .csv file containing all existing victim and incident data

#### Flow of Events for Main Success Scenario:  
-> 1. Administrator clicks on the button "LAE ALLA" under section "Põhitabeli CSV".        
-> 2. The system prepares a .csv file to be downloaded containing all existing victim and incident data    
<- 3. System notifies the administrator when the .csv data is ready for downloading   [Vaade prototüübile](https://i.imgur.com/WBhLLOR.jpg)   
<- 4. The system initiates the download of the .csv file.  

#### Flow of Events for Extensions (Alternate Scenarios):
2a. System fails to create .csv file  
<- 1. System notifies the administrator that the .csv file could not be exported. Database is unchanged and administrator stays on page "VARUNDUS"   [Vaade prototüübile](https://i.imgur.com/ss9e1WT.jpg)   