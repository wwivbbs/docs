# BBSLink

***

[BBSlink](http://www.bbslink.net) allows you to offer popular, established door games on your BBS. Users pass seamlessly from your system to the door game of their choice through the connection client that is just configured like any other door. They are connected to the BBSlink server by telnet and their BBSlink account is linked to your BBS meaning should the caller want to play again, they must return to your BBS. BBSlink games cannot be accessed by directly connecting to the server.

**Apply and be accepted before beginning.  Follow the instructions on the website.**

## Installation on Linux

1. Prerequisites

Optional:

* [throttle](https://linux.die.net/man/1/throttle)

If you wish to use `throttle` to emulate connection speeds, just ensure that 
it is present in your `$PATH`. If it is not present, it will simply be skipped.

* ANSI art loading screen

If you do not wish to use the ANSI art files, delete or rename them. (They are 
loaded by default if they exist).

2. Installation

These instructions assume that WWIV is installed in `/opt/wwiv` and that the
`bbslink` directory is placed in `/opt/wwiv/chains/bbslink`.

Either clone the [git repository](https://github.com/uriel1998/WWIV_Utilities/tree/master/networked-bbs-doors), or download the file [networked-bbs-doors.zip](https://github.com/uriel1998/WWIV_Utilities/raw/master/networked-bbs-doors/networked-bbs-doors.zip).  

Extract the `bbslink` directory alongside your other doors, and make the
script executable:

```shell
chmod +x /opt/wwiv/chains/bbslink/bbslink.sh
```

3. Edit `bbslink.ini` and put in the syscode, authcode, and schemecode where 
appropriate.

`bbslink.ini` holds your BBSLink credentials, so keep its permissions tight
and make sure it is owned by the `wwiv` user:

```shell
chmod 600 /opt/wwiv/chains/bbslink/bbslink.ini
```

4. Set up the door in ChainEdit (`//CE` at the main menu, or `C` at the WFC
screen). To offer the BBSLink menu, insert a chain and set:

```
A) Description  : BBSLink
B) Filename     : /opt/wwiv/chains/bbslink/bbslink.sh -f %1 -u %V
C) ACS          : user.sl >= 10
D) ANSI         : Optional
E) Exec Mode    : STDIO
```

`%1` is the full path to `CHAIN.TXT`, and `%V` is the caller's user number.
Passing `-u %V` gives the script the user number directly.

Additional command-line options for `bbslink.sh` are:

* -h = show this help
* -u = manually specify a user **number**, overrides any in CHAIN.TXT
* -f = The path to CHAIN.TXT
* -a = The path to optional ANSI file splash screen
* -d = The door code to use (defaults to the menu)

If you are using another BBS system that can pass the user **number**, use the `-u` 
switch followed by the user number.  You can also use this from the 
command-line yourself, e.g. `bbslink.sh -u USERNUMBER`

If `bbslink.ans` is in the script directory and no other file is specified with 
the `-a` switch, it will be shown automatically. You can specify another filename 
by calling it like so: 

```
B) Filename     : /opt/wwiv/chains/bbslink/bbslink.sh -f %1 -u %V -a /path/to/file.ANS
```

This feature may be of particular use if you use BBSLink as a "direct door" so 
that there are different "loading" screens for each door.

## Direct doors

If you wish to use the script as a "direct door" link instead of going to the 
menu, set up a new chain for each door, and add `-d` followed by the door
code to the filename. For example:

```
A) Description  : BBSLink: Legend of the Red Dragon
B) Filename     : /opt/wwiv/chains/bbslink/bbslink.sh -f %1 -u %V -d lord
E) Exec Mode    : STDIO
```

```
A) Description  : BBSLink: TEOS
B) Filename     : /opt/wwiv/chains/bbslink/bbslink.sh -f %1 -u %V -d teos
E) Exec Mode    : STDIO
```

Other direct doors are set up the same way, for example with `-d gwar` for
Global War or `-d ooii` for Operation Overkill II.

A list of valid door codes is found on the [BBSLink website](http://www.bbslink.net/sysop/).
