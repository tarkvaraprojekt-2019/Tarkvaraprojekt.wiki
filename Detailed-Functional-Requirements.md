### Use Case UC-1: Logout
| | |
--- | ---
Related Requirements | FR-2
Initiating Actor | User
Actor's Goal | To sign out of the application
Participating Actors | User's web browser
Preconditions | User is logged in
Postconditions | User is logged out

#### Flow of Events for Main Success Scenario:
-> 1. User clicks on the button "Logout"  
<- 2. System clears any cookies and other session-related info from User's web browser  
<- 3. System redirects User to the landing page  

### Use case UC-2: Search
| | |
--- | ---
Related Requirements | FR-8
Initiating Actor | User
Actor's Goal | To find detail on victim and cases relating to a certain victim ID
Participating Actors | None worth mentioning
Preconditions | User is logged in
Postconditions | None worth mentioning

#### Flow of Events for Main Success Scenario:
-> 1. User enters a victim ID and clicks "Search"  
<- 2. System retrieves and displays victim information and the set of cases relating to that victim ID  

#### Flow of Events for Extensions (Alternate Scenarios):
2a. Victim ID is not associated with any cases or the User has insufficient rights to access them  
<- 1. System detects error and signals to the actor  
<- 2. System displays no victim information or cases  