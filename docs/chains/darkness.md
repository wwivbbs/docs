# Darkness
***

Darkness is available at [Demonic's download page](https://www.demonic.net/).

## Known Issues
Issue | OS | FOSSIL | Resolution
--- | --- | --- | ---
Fossil disabled seems to work best and prevents NTVDM crashes. | Win7 | sbbsexec  | 


## Installation on 32-bit Windows

* Download the beta3 zip from the [Demonic Site](https://www.demonic.net/).
* Extract the zip file to c:\wwiv\doors\dark
* From the command prompt ```c:\wwiv\doors\dark``` run INSTALL.BAT
* Run DARKCFG.EXE and set the SysOp, BBS Name and setup the Nodes so that the handoff file format is Door32.sys and the location is \wwiv\e\#\temp where # is the number of the node your configuring.
* Go into Chain Edit and set it up as follows:
```
A) Description  : Darkness
B) Filename     : c:\wwiv\doors\dark\dark32.exe -n%N -p%D
C) ACS          : user.sl >= 10
D) ANSI         : Optional
E) Exec Mode    : DOOR32 (Socket)
F) Launch From  : Temp/Node Directory
G) Local only   : No
H) Multi user   : Yes
I) Usage        : 0
J) Registered by: AVAILABLE
K) Local CP437  : No
L) Pause after  : No
M) Binary       : No
```

