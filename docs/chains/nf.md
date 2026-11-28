# Using NetFoss for FOSSIL Support
***

Using NetFoss will likely provide a more stable experience than the
sbbsexec.dll bundled with WWIV for running doors.  It should have
fewer NTVDM crashes when exiting doors and higher performance as
NetFoss is optimized for speed, and WWIV's handling of sbbsexec
is not.


## Setup

NetFoss isn't included with WWIV (antivirus programs often flag it as
malware, a false positive), so download it yourself. Its home,
pcmicro.com, is offline, so get
[NETF125.ZIP](https://github.com/wwivbbs/wwiv/raw/507c7dd43b09479b1b3e526eeab79330688fc953/install/platform/win32/NETF125.ZIP)
from the WWIV source tree on GitHub, where it used to be bundled.

Unzip it into the ```netfoss``` subdirectory of your WWIV install, i.e.
C:\wwiv\netfoss, so that C:\wwiv\netfoss\netfoss.com exists. To use a
different directory, set ```NETFOSS_DIR``` in wwiv.ini.

**IMPORTANT** Make sure to copy netfoss.dll to the Windows system32 directory, 
otherwise netfoss will not be able to load it as a VDD.
*This has to happen using an administrative command prompt.*

## Use

To use netfoss use the ```NetFoss``` exec mode in ChainEdit or for an external
message editor. You do not need to prepend C:\wwiv\nf\nf.bat in front
of the normal commandline used to run the door. 

That's it.
