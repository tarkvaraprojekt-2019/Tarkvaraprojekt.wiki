## Testing usability requirements #28 and #29 as one test:
* (28) The user shall be able to locate and use a navigation button for navigating from page to page in under 10 seconds with at least 90% accuracy. (Accuracy: clicking a button will lead the user where he/she intended to go.);
* (29) The user shall be able to recognize his/her access controls of the system in under 5 seconds with at least 80% accuracy. (Accuracy: being able to recognize the designated access controls.)

**The test consists of 5 tasks:**
1. Log in with a username and password given to them (a non-admin account)
2. Search for an existing victim with first name "Mari"
3. Add a new victim given only an national id number
4. Change the newly created victim's name (to the user's own choice)
5. Check if the user can download a CSV backup containing data between dates (26-Sep-2018 - 1-Dec-2018)

**Testing** (testers marked as End User 1, 2,...): 

If the task was completed successfully, OK is inserted into the table. Otherwise, a comment is noted.

|End User|Task 1|Task 2|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Task&nbsp;3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Task&nbsp;4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Task&nbsp;5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Require-ment #28 accu-racy|Require-ment #29 accu-racy|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|1|OK|OK|User tried to insert a national ID in wrong format, otherwise OK|OK|User did not locate backup screen, realized it was not possible with given account|100%|100%|
|2|OK|OK|OK|Tried to enter first name containing numbers, which is not allowed|User did not locate backup screen, realized it was not possible with given account|100%|100%|
|3|OK|OK|OK|OK|User did not locate backup screen, realized it was not possible with given account|100%|100%|
|4|OK|OK|User added additional data upon creation (first name)|OK|User did not locate backup screen, realized it was not possible with given account|100%|100%|
|5|OK|OK|OK|OK|User did not locate backup screen, realized it was not possible with given account|100%|100%|

## Non-functional Requirement 23 test
(23) The system shall be able to handle up to 50000 rows in the main database table per year, with a history of up to 5 years with reasonable performance. (95% of requests shall take no more than 5 seconds. Generating reports shall take no more than 5 minutes.)

First, data was randomly generated and entered into a freshly emptied database.
* 10000 randomly generated victims were inserted into the database, containing any or all of the possible fields of First name, Last name, National id, Phone, E-mail, also, at random.  
* For each victim, 3 incidents were inserted into the database for a total of 30000 incidents. The contents of the incidents were again randomized with either the default value or a random value in the permitted range being inserted in the numerical (this includes boolean and enum) fields.
* Finally, for each incident, 8 sessions were inserted into the database for a total of 240000 sessions. The contents of the sessions were again randomized with either the default value or a random value in the permitted range being inserted in the numerical (this includes boolean and enum) fields. String-based fields, namely "kirjeldus" and "markused" were left empty.

Next, various queries were performed 5 times each, and the time consumption of each query was measured. Identical queries were not made in succession, but rather each query was made once, then after each query had been made, they were all made a second time, and so on for five times. The time consumptions do not include the client and network overhead or delays, only the performance of the actual database.
* For the victim table, the first query was to retrieve all victims with the first name of "Anne".  
The query took 0.0181, 0.0139, 0.0107, 0.0181, 0.0244 seconds, and an average of 0.0170 seconds.
* The second query for the victim table was to retrieve all victims with the phone number of 5044501. (This was confirmed before to be an unique existing phone number in the database.)  
The query took 0.0161, 0.0134, 0.0150, 0.0116, 0.0156 seconds, and an average of 0.0143 seconds.
* The third query for the victim table was to retrieve all victims with the first name of "Sandra" and the last name of "Mägi".  
The query took 0.0137, 0.0159, 0.0211, 0.0121, 0.0211 seconds, and an average of 0.0168 seconds.
* As an intermediate note, all queries for incidents and sessions will only be done by victim ID and incident ID, respectively. This is because users have no need (or possibility) to search for incidents and sessions by their fields, but only by which victim or incident they are linked to.
* The first query for the incident table was to retrieve all incidents with the victim id 3640.  
The query took 0.0204, 0.0247, 0.0273, 0.0258, 0.0293 seconds, and an average of 0.0255 seconds.
* The second query for the incident table was to retrieve all incidents with the victim id 143.  
The query took 0.0244, 0.0228, 0.0252, 0.0291, 0.0279 seconds, and an average of 0.0271 seconds.
* The first query for the session table was to retrieve all incidents with the incident id 23531.  
The query took 0.0462, 0.0421, 0.0327, 0.0318, 0.0314 seconds, and an average of 0.0368 seconds.
* The second query for the session table was to retrieve all sessions with the incident id 20069.  
The query took 0.0344, 0.0422, 0.0453, 0.0365, 0.0416 seconds, and an average of 0.0400 seconds.
* For report generation, a report of all possible columns for all regions was queried.  
The queries took a total of 4.9327, 4.5153, 4.9956, 4.5489, 4.9724 seconds, and an average of 4.7930 seconds.  
This includes the application overhead, as it was otherwise difficult to test.

In conclusion, all regular queries took considerably less than 5 seconds, and generating a report took considerably less than 5 minutes.