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
|General application functionality|Side bar can be expanded and collapsed.|