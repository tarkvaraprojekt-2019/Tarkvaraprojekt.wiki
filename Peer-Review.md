We reviewed "[Rendering farm manager}(https://courses.cs.ut.ee/2018/tvp/fall/Main/2018TartuArtsSchool)"

## Code review
1. Server is written from scratch using low-level "socket" module while suitable higher-level module "serversocket" exists
1. Blender is started with a system call while it has an official [Python API](https://docs.blender.org/api/)
1. Likewise, a system call is used to quit Blender while it could be done using the same API or system calls could be replaced with "subprocess" module
1. No way to disconnect from server?
1. Suggestion: Enable projects to have different priorities to enable rendering "this-midnight-deadline" projects without having to delete earlier ones
1. Bugs:
  * Buttons to stop rendering disappear midway in, fixed by changing gui.py:285 from `if not blender == 0:` to `if not blender:`
  * Deleting a strated project from queue does not stop rendering it
  * New clients are unable to delete old projects without starting a new one first
  * Closing the GUI does not exit program nor stop rendering
  * Stopping rendering creates a corrupt file that is not cleaned up, rendering continues past the corrupt file
## Installation
1. No instructions to build from source code in repository, had to contact team
1. Blender project to be rendered must be set to not "overwrite" from project itself, else render farm will not work properly

Simply writing a readme would fix those problems.

Also, Windows is the only supported platform, although the system could be made to support multiple platforms by replacing system calls with Python API calls (used it on Ubuntu with only minor modifications)
## Acceptance testing
1. FR4 is incomplete, only frames rendered on client's computer are shown, not those rendered elsewhere on the farm
1. FR5 is incomplete, rendering can only be stopped on client's computer
1. FR7 is not implemented