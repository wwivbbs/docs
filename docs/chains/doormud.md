# Door Mud
***

You can get this door from here: http://dmud.thebbs.org/. And Checkout the [DoorMud docs](http://dmud.thebbs.org/sysdocs.htm) too.

## Known Issues

Issue | OS 
--- | ---
32-bit version of DMUD does not run | Windows7 x86 32-bit

## 16-Bit Setup

* DMUD097.ZIP is the file you want, not the 32-bit version.
* Extract the files to \wwiv\doors\dmud\
* Edit \wwiv\doors\dmud\runmud.bat. There are two lines you need to uncomment and put in the correct paths.
* From the command line in \wwiv\doors\dmud run CONFIG.EXE
* You can CLEAR the line about the drop file location. That will be passed in when the door is launched. You can leave the other settings as-is for now unless you know what you're doing.
* Now setup a new entry in Chain Edit
```
A) Description  : Door MUD
B) Filename     : c:\wwiv\doors\dmud\runmud.bat -n %N -d %I
C) ACS          : user.sl >= 10
D) ANSI         : Optional
E) Exec Mode    : DOOR32 (Socket)
F) Launch From  : Temp/Node Directory
G) Local only   : No
H) Multi user   : Yes
I) Usage        : 64
J) Registered by: AVAILABLE
K) Local CP437  : No
L) Pause after  : No
M) Binary       : No
```
## 32-bit Setup

 * DMUD099D.ZIP is the last Windows/Door32 edition the author released and was used to install the game.
 * Tested under Windows 10 32-bit
 * Will work when users telnet into the bbs, but will not work locally via the bbs.
 * Extract the files to \wwiv\doors\dmud\
 * Run dmud32d.exe -local where you can configure the game and reset at the same time.
 * Now set up a new entry in Chain Edit
 ```
 A) Description  : Door Mud
 B) Filename     : c:\wwiv\door\dm\dmud32d.exe -n %N -d %E -socket %H
 C) ACS          : user.sl >= 10
 D) ANSI         : Optional
 E) Exec Mode    : DOOR32 (Socket)
 F) Launch From  : Temp/Node Directory
 G) Local only   : No
 H) Multi user   : Yes
 I) Usage        :
 J) Registered by: AVAILABLE
 K) Local CP437  : No
 L) Pause after  : No
 M) Binary       : No
```
 

* That is it.
