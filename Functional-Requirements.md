## Project vision

We are building a statistical data collection tool for women's support centers.

The current problem is that this information is collected into big Excel sheets, which are not user friendly, have potential for manual mistakes, and are not great at processing that data. Replacing this with a database and a proper application will solve these problems.

The system will be used by consultants in the various support centers around Estonia, as well people assembling the reports based on the collected data.

The system will consist of a database, a frontend (web application) to input and request data from that database, and a backend to handle the requests and serve the data. More specifically, the data can be input by the consultants, saved to the database, and can be later accessed in the form of data or aggregated statistics for assembling a report.

## List of functional requirements

### User requirements
* (5) Users can access the application through a username/password system. [#8][], [#9][], [#21][]
* (6) Users shall be able to sign out of the application via an appropriate button.
* (4) The administrative user shall be able to change access controls of other users based on Estonian districts.
* (7) The administrative unit shall be able to create new accounts that can be used to access the system.
* (8) The administrative unit shall be able to delete existing accounts.

### Victim search requirements
* (10) Users shall be able to search for domestic violence victim IDs via their national identification number, name, phone number, and e-mail address.

### Data input requirements

* (12) Users with write rights for a region shall be able to add new entries of domestic violence victims for that region via an input form. [#28][]
* (13) Users with write rights for a region shall be able to add new entries of domestic violence cases for existing victims for that region via an input form. [#30][]
* (14) Users with write rights for a region shall be able to modify existing entries of domestic violence victims for that region via an input form.
* (14) Users with write rights for a region shall be able to modify existing entries of domestic violence cases for that region via an input form.
* (16) The user shall be able to review data that was entered in a separate confirmation screen before submitting the form.
* (11) The user shall be able to import existing victim data into database from .csv files. [#25][]
* (11) The user shall be able to choose which victim attributes to export via a separate option screen.



### Data output requirements
* (19) The user shall be able to view victim and domestic violence data on a per victim basis [#27][]
* (20) The user shall be able to export victim and domestic violence data in .csv format via an appropriate button.
* (19) The user shall be able to filter victim and domestic violence data attributes via a separate option screen.
* (??) The administrative user shall be able to access user logs in a separate screen containing information about recently modified victim and domestic violence data.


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