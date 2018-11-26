We reviewed "[Rendering farm manager](https://courses.cs.ut.ee/2018/tvp/fall/Main/2018TartuArtsSchool)"

## Code review
1. Server is written from scratch using low-level "socket" module while suitable higher-level module "serversocket" exists
1. Blender is started with a system call while it has an official [Python API](https://docs.blender.org/api/)
1. Likewise, a system call is used to quit Blender while it could be done using the same API or system calls could be replaced with "subprocess" module
1. No way to disconnect from server?
1. Suggestion: Enable projects to have different priorities to enable rendering "this-midnight-deadline" projects without having to delete earlier ones. 
1. Python code should be auto-formatted to a single style. (pep8) [redundant parentheses, weird line breaks, [comments describing functions](https://www.python.org/dev/peps/pep-0257/)]
1. Python classes: a lot of instance variables are declared inside different functions, instead of __init__ where they should be. `client/main/gui.py` This makes following state really hard and is frowned upon in python projects. 
1. Using classes at all: there’s no clear reason why classes should be used in a few places at all, yet all files contain exactly one class. Python is not java. Namespacing can be easily achieved with just using different files. `client/main/gui.py`
1. Initialization should be all done in the constructor. I assume it’s not done this way since they needed to be able to run tests without the GUI, but this easily demonstrates a misuse of OO and bad coupling where the program logic and GUI logic are all intertwined and mixed up. `client/main/gui.py`
1. Using enum classes to emulate statemachines is a ugly hack compared to actually using a state machine library. Although I have to give props for actually noticing and using the state pattern. 
1. Error handling is done using exceptions in some places `server/main/clientthread.py` but return values in other places`client/main/client.py`. 
1. Most functions don't return things but instead operate on global state. 
1. Not using the with pattern for handling resources like socket connections. `server/main/server.py:189`
1. Tests are using unittest.mock, but for some reason don't define any actual test cases to be ran easily from the IDE. 
1. Tests also have very similar setup code that could've easily been refactored. 
1. There are useless files/classes like Counter in the repo. 


1. Bugs:
  * Buttons to stop rendering disappear midway in, fixed by changing gui.py:285 from `if not blender == 0:` to `if not blender:`
  * Deleting a started project from queue does not stop rendering it
  * New clients are unable to delete old projects without starting a new one first
  * Closing the GUI does not exit program nor stop rendering
  * Stopping rendering creates a corrupt file that is not cleaned up
  * Corrupt files are ignored and not rendered, creating holes in the end result
## Installation
1. No instructions to build from source code in repository, had to contact team
1. Blender project to be rendered must be set to not "overwrite" from project itself, else render farm will not work properly

Simply writing a readme would fix those problems.

Also, Windows is the only supported platform, although the system could be made to support multiple platforms by replacing system calls with Python API calls (used it on Ubuntu with only minor modifications)
## Acceptance testing
1. FR4 is incomplete, only frames rendered on client's computer are shown, not those rendered elsewhere on the farm
1. FR5 is incomplete, rendering can only be stopped on client's computer
1. FR7 is not implemented