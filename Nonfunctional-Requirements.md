For the requirements not directly related to available functions but rather speed, stability or usability

### List of non-functional requirements

* (21) The server software shall be Apache 2.4.25 [#6][]
* (31) Victim info shall be stored in a database [#15][], [#22][], [#23][], [#24]()
* (22) The database shall be MariaDB 10.2.6 [#7][]
* (23) The server scripting language shall be PHP 7.2.8
* (24) There shall be Continuous Integration to automatically deploy new changes and test them for correctness.
* (25) The system shall last at least 5 years while being easily updatable and transferable to a different host. (This can be measured by a reasonably knowledgeable person being able to set up the system in under an hour.)
* (26) The system shall be able to handle up to 50000 rows in the main database table per year, with a history of up to 5 years with reasonable performance. (95% of requests shall take no more than 5 seconds. Generating reports shall take no more than 5 minutes.) 
* (27) The system shall support at least 30 users using the application at the same time.
* (28) The system shall keep automatic backups for a week, and have a backup that is no older than 24 hours.
* (29) The system shall run at least on Google Chrome version 69.0, Safari 12.0, and Firefox 62.0.
* (30) The frontend will be written in ES7 with babel polyfilling to ES5. Main dependencies will be next.js, react.js and react-material-ui.

### User interface requirements
* (1) The user interface shall be usable from web browsers running on desktops/laptops and tablets. [#10][]
* (2) The user interface shall be in Estonian.
* (32) The user shall be able to use browser features for navigating. [#31][]
* (3) The access controls of the system shall differentiate between different user accounts.
* (9) Users shall be able to search for domestic violence victims only in the districts they have read access to. [#26][]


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