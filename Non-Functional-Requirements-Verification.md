**Testing usability requirements #28 and #29 as one test:**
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

|End User|Task 1|Task 2|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Task&nbsp;3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Task&nbsp;4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Task&nbsp;5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Require-ment #28 accu-racy|Require-ment #29 accu-racy|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|1|OK|OK|User tried to insert a national ID in wrong format, otherwise OK|OK|User did not locate backup screen, realized it was not possible with given account|100%|100%|
|2|OK|OK|OK|Tried to enter first name containing numbers, which is not allowed|User did not locate backup screen, realized it was not possible with given account|100%|100%|
|3|OK|OK|OK|OK|User did not locate backup screen, realized it was not possible with given account|100%|100%|
|4|OK|OK|User added additional data upon creation (first name)|OK|User did not locate backup screen, realized it was not possible with given account|100%|100%|
|5|OK|OK|OK|OK|User did not locate backup screen, realized it was not possible with given account|100%|100%|
