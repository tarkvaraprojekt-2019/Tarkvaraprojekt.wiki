For the requirements not directly related to available functions but rather speed, stability or usability

### List of non-functional requirements

* (19) The server software shall be Apache 2.4.25 [#6]
* (20) The database shall be MariaDB 10.2.6 [#7]
* (21) The server scripting language shall be PHP 7.2.8
* (22) The system shall last at least 5 years while being easily updatable and transferable in 24 hours to a different host. (This can be measured by a reasonably knowledgeable person being able to set up the system in at most 24 hours.)
* (23) The system shall be able to handle up to 50000 rows in the main database table per year, with a history of up to 5 years with reasonable performance. (95% of requests shall take no more than 5 seconds. Generating reports shall take no more than 5 minutes.) 
* (24) The system shall support at least 30 users using the application at the same time by being able to use all functionality of the application and non-functional requirement 23 is still fulfilled.
* (25) The system shall keep automatic backups for a week in the hosting server, and have a backup that is no older than 24 hours.
* (26) The system shall run at least on Google Chrome version 69.0, Safari 12.0, and Firefox 62.0.
* (27) The frontend will be written in ES7 with babel polyfilling to ES5. Main dependencies will be next.js, react.js and react-material-ui.
* (28) The user shall be able to locate and use a navigation button for navigating from page to page in under 10 seconds with at least 90% accuracy. (Accuracy: clicking a button will lead the user where he/she intended to go.) [#31]
* (29) The user shall be able to recognize his/her access controls of the system in under 5 seconds with at least 80% accuracy. (Accuracy: being able to recognize the designated access controls.)
* (30) The input form shall automatically save filled out form inputs locally at least every 10 seconds with data loss occurrence (failing to save) of up to 5%.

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