# WWIVnet Overview

***
 
## What's a WWIVnet?
WWIVnet refers to a WWIV BBS based Net that uses WWIV's message and network 
packet system to share email and sub messages. There are and have been other 
WWIVnet based networks, similiar to how there are more than one FidoNet 
Technology based net. All of these nets are covered on the [FTN Nets](ftn_nets.md) page.

For the purpose of this page, WWIVnet refers to the specific instance of a 
WWIVnet that is the primary network for WWIV BBSes called WWIVnet.

## Technical Overview of WWIVnet

On November 2, 2015, WWIVnet switched to [BINKP](https://en.wikipedia.org/wiki/Binkp) as the underlying protocol for transferring net email and sub messages. The design of the network currently is a hub and spoke model with one node "@1" at the center point for all traffic flow.

## Joining WWIVnet

Thanks for your interest in WWIVnet,
all you need to join is a WWIV bbs heres the application below.

## WWIVnet Application for Membership

WWIVnet is a mail network for WWIV, and compatible bulletin board
systems. If you would like to join, please fill out this application.
When you've completed it, you must rename it to <last_name>.APP. This is
to prevent it from being looked over or overwritten by another application.

The best way to have your application processed is to get on a WWIVnet
BBS and mail this completed application to either the WWIVnet Network 
Coordinator, Weatherman 1@1 WWIVnet or email mark@weather-station.org


    =============================================================================
       WWIV Network Application for Membership
    -----------------------------------------------------------------------------
    SYSTEM OPERATOR INFORMATION:
        Real Full Name    :
        Your Handle/Alias :
        Home Phone Number : 
        Best Hours to Call: 
        Street/Mailing Address: 
        City: 
        State:      Zip Code:
    
    BBS INFORMATION:
        Bulletin Board Name:
        Bulletin Board Phone or Telnet Address:
        Hours of operation: 
        Months the BBS has been up: 
        WWIV Software Version:               
        Reg Number (if you have one): 
        Other networks you carry:

    Signature/Name:                              Date:
    
## Configuring WWIVnet

Setting up WWIVnet on Windows and Linux is essentially the same.  All the 
examples here will use the Windows version of pathing, just remember in linux 
the path separator is the forward slash, not the back slash.

Anywhere you see a command to run (wwivconfig, network3, etc), remember this 
assumes you are in your WWIV installation directory.

* Create a ```net\wwivnet``` directory in your WWIV directory.
* Get the latest version of 
  [WWIVNET-###.zip](https://build.wwivbbs.org/jenkins/job/wwivnet/lastStableBuild/label=windows/)
  on the build server. 
* Put all of the contents of the zip in ```\wwiv\net\wwivnet```
* run ```wwivconfig``` and select N. Network Configuration

```
┌───────────────────────────────────────── Network Configuration ┐
│ Net Type  : WWIVnet                                            │
│ Net Name  : WWIVnet                                            │
│ Node #    : YOURNODE                                           │
│ Directory : nets\wwivnet\                                      │
└────────────────────────────────────────────────────────────────┘
```

* Create \wwiv\nets\wwivnet\callout.net with ```@1 && /60 "password"``` 
  replacing password with the one provided by 1@1. *NOTE* The double quotes
  are necessary in the file. See [callout.net](#calloutnet) for the other
  options.
* Run ```network3 y``` which will verify your configuration and files and
  send an email to your local #1 mailbox. If no network number is given, .0
  is assumed, so ```network3 y``` is the same as ```network3 y .0``` 
* From the \wwiv run ```bbs.exe -M``` to pickup and deliver the mail.  
**Note:** The default config runs the local node with the -M command so 
  if you run the local node to check your mail this will happen anyway, 
  but you have to launch the local node AFTER you run Network3.
* Login as #1 and Check your email on the BBS. You should see a pretty email
  and it should say "Everything is Fine" along with other details.


## Verify Network Mail

* Login to your BBS and send an email to 1@1
* You will be prompted to pick the net (WWVIVnet) and confirm the system (Weather Station).
* Give it a subject. Send the Net Coordinator a love note and hit /S to save and send.
* Ideally you and 1@1 are chatting in IRC while you do this. ;-) then you can confirm and troubleshoot all at once. If not, wait a couple of hours for 1@1 to read or reply.

## Mail Processing

The simplest way is to have `wwivd` take care of it for you. In `wwivconfig`, 
under *wwivd configuration* are these settings:

```
Net Callouts: No      
Net Callout Cmd: ./networkb --send --net=@T --node=@N 
```

Toggle "No" to "Yes" by hitting the spacebar, then exiting `wwivconfig`.  Restart 
the `wwivd` daemon.

### Manual Mail Processing

If you'd rather do it manually, network mail processing **must** be done from ${WWIV_DIR}.  The basic command 
to invoke message transport is:

`network --net=(name or position of your network) --node=(number of target)`

So to continue with the example above, it could be:

`network --net=wwivnet --node=1`

OR

`network --net=0 --node=1`

OR 

`network --net=.0`

OR EVEN

`network -n1`  (as the node is presumed with WWIVnet)

You should call this at a regular but decently spread out interval. (Every quarter 
hour is *more* than sufficient.)  You can use [cron](https://linuxconfig.org/using-cron-scheduler-on-linux-systems), 
[systemd](https://linuxconfig.org/how-to-schedule-tasks-with-systemd-timers-in-linux), or 
another process to call this command from ${WWIV_DIR}.


## callout.net

`callout.net` lists the systems that your node exchanges mail with on a
WWIVnet style network. For each node, it sets the session password, whether
your system may call that node, and when `wwivd` should call it. It does not
hold the remote host name or port. Those come from `binkp.net`.

The file lives in the network directory set in `wwivconfig`, which is usually
`nets/<netname>/callout.net` (for WWIVnet, `nets/wwivnet/callout.net`). Edit it
with a plain text editor, such as `vi` on Linux or Notepad++ on Windows. You
can also edit the same entries in `wwivconfig`, under **N. Network
Configuration**, by selecting the network and then **Callout.net**. Saving from
`wwivconfig` rewrites the file, so any comment lines are removed, and the
legacy flags `-`, `_`, `;`, `^`, `$`, and `*` are dropped.

After you change `callout.net`, run `network3` for that network, or let
`networkc` do it. `network3` adds a `contact.net` record for each node in
`callout.net`, and both `wwivd` and a forced callout from the WFC screen skip
a node that has no `contact.net` record.

### Line Format

Each entry is one line, and the line must start with `@` followed by the node
number. Leading and trailing spaces are ignored. Any line that does not start
with `@` is ignored, so a line that starts with `;` or any other text works as
a comment. On an `@` line, though, `;` is a legacy flag, not a comment.

If the same node appears on more than one line, the first line is used, and
the later lines are ignored.

The options can appear in any order after the node number.

| Token | Meaning |
| ----- | ------- |
| `@node` | The node number of the system that this line describes. It is required, and it must be the first thing on the line. |
| `"password"` | The session password for this node, in double quotes. The quotes are required. If the password is missing or empty, BinkP uses `-`. The same password is sent when you call this node, and it is checked when this node calls you. |
| `/minutes` | Call this node every this many minutes, even if nothing is waiting to be sent. A value from 1 to 9 is raised to 10. |
| \|k | Call this node when at least this many kilobytes are waiting to be sent to it, even if the `/minutes` interval has not passed. \|0 is treated as 1. |
| `(start)end` | Limit calls to certain local hours. See [Hour Window](#hour-window) below. |
| `+` | Do not call this node. The node can still call you. This also blocks a forced callout from the WFC screen. |
| `=` | Hide this node from the WFC pending list, and from the list of nodes offered for a forced callout. |
| `&` | Legacy flag meaning that the other system can send data back. It is parsed, but ignored. `&&` is the same flag twice. |
| `-` | Legacy flag for calling only during AT&T night hours. It is parsed, but ignored. |
| `_` | Legacy flag for transferring by PPP. It is parsed, but ignored. |
| `~` | Legacy receive-only flag. It is parsed, but ignored, and it does not stop outbound mail. |
| `!` | Legacy once-per-day flag. It is parsed, but ignored. The character right after `!` is skipped, which is how an old `!24` is passed over. |
| `%n` | Legacy modem macro number. It is parsed and stored, but not used. |
| `;` | Legacy compression flag. It is parsed, but ignored. |
| `^` | Legacy HSLINK flag. It is parsed, but ignored. |
| `$` | Legacy flag to force the area code when dialing. It is parsed, but ignored. |
| `*` | Legacy flag for ten-digit dialing. It is parsed, but ignored. |

Any other character outside the quoted password is ignored.

### When wwivd Calls

When **Net Callouts** is Yes, `wwivd` checks each `callout.net` entry about
once a minute.

`wwivd` does not call a node automatically when any of these is true:

* The line has `+`.
* The current local hour is outside the hour window.
* The node has no `contact.net` record.
* Neither `/minutes` nor `|k` is set. A line with only a node
  number and a password is never called automatically.
* `/minutes` is set, that many minutes have not passed since the last contact
  attempt, and the pending packet is smaller than `|k`, or
  `|k` is not set.

If `/minutes` is set, `wwivd` calls when that many minutes have passed since
the last contact attempt, even if nothing is waiting to be sent. The last
contact attempt includes a failed connection.

If `|k` is set, `wwivd` calls when at least that many kilobytes
are waiting, even if the `/minutes` interval has not passed. If `/minutes` is
not set, `|k` is the only reason `wwivd` will call.

A forced callout from the WFC screen ignores `/minutes` and
`|k`, but it still honors `+` and the hour window.

### Hour Window

Write the window as `(start)end`, for example `(8)17`. The form `(8-17)`
sets the same hours, because `-` is only the ignored legacy flag.

The hours are local time, from 0 to 23, and the ending hour is not included.

* If the starting hour is missing, the ending hour is missing or 0, or the two
  hours are equal, there is no hour restriction.
* If the starting hour is less than the ending hour, calls are allowed from
  the starting hour up to, but not including, the ending hour. `(8)17` allows
  calls from 08:00 until 17:00.
* If the starting hour is greater than the ending hour, calls are allowed from
  the ending hour up to, but not including, the starting hour. `(20)2` allows
  calls from 02:00 until 20:00, so it does not mean overnight.

### Examples

Call the WWIVnet hub every 60 minutes:

```
@1 /60 "password"
```

The setup example `@1 && /60 "password"` does the same thing, because `&` is
ignored.

Add a second direct connection, to node `@3`, and call it every 60 minutes, or
sooner if at least 10 KB is waiting:

```
; WWIVnet hub
@1 /60 "hubpassword"
; Direct connection to node 3
@3 /60 |10 "peerpassword"
```

Do not call node `@3`. It can still call you, and the password is still
checked:

```
@3 + "peerpassword"
```

Call the hub every 60 minutes, but only from 08:00 until 17:00 local time:

```
@1 /60 (8)17 "password"
```

Always put the password in double quotes. A password that is not quoted is
ignored, and BinkP then uses `-`.

### binkp.net

For a BinkP call, the host and port come from `binkp.net` in the same network
directory. A line in `binkp.local.net`, in that directory, overrides the
`binkp.net` entry for the same node. A `binkp.net` line looks like this:

```
@3 host.example.com:24554
```

If the port is left off, port 24554 is used.

`callout.net` supplies the password, the schedule, and the options. If a node
is listed in `callout.net` but has no entry in `binkp.net` or
`binkp.local.net`, WWIV does not call it over BinkP.

Both systems must have the same password for the connection.

### Checking the File

From the WWIV directory, run:

```
wwivutil net callout
```

On Linux, use `./wwivutil net callout` if the current directory is not on your
path. The command prints the parsed `callout.net` for every network, including
the node number, the password, the hour window, the minimum kilobytes, and the
line as WWIV would write it. The `/minutes` value is shown on that rewritten
line. This command was previously named `wwivutil net dump_callout`.

## Subscribing to Message Subs

Now that we've gotten through all of the setup and tested with some netmail, it's time to actually add some subs. The first thing you need to do is look at your ${WWIV_DIR}/nets/wwivnet/subs.lst to see all the available WWIVnet subs. For example, a few of the core subs are:  
```
1 1 R WWIVnet Sysop Area  
GENCHAT 1 R WWIVnet General Chat  
WWIVDEV 1 R WWIV Development  
WWIVNET 1 R WWIV Networking  
```
The important bit is the first and second field. This is the "Subtype" and host that you will enter in //BE. Typically, you will just use the Subtype as the Filename, too (it just makes it easier to keep track). In order to add a WWIVnet sub, you will use option "J" in the edit section to set up the Net parameters for the sub. Here's an example:

    A) Name       : WWIVnet General Chat
    B) Filename   : genchat
    C) Key        : None.
    D) Read SL    : 10
    E) Post SL    : 20
    F) Anony      : No
    G) Min. Age   : 0
    H) Max Msgs   : 1000
    I) AR         : None.
    J) Net info   : Not networked.
    K) Storage typ: 2
    L) Val network: No
    M) Req ANSI   : No
    N) Disable tag: No
    O) Description: None.

    (Q=Quit) Which (A-O,[=Prev,]=Next) : J

    What sub type? GENCHAT
    Will you be hosting the sub? No

    Which system (number) is the host? 1

    Attempt automated add request? Yes

    Automated add request sent to @1

**Note:** that in the example, the sub type is "GENCHAT" and the Host is "1"

**NOTE:** When putting in a filename (option B), **use all lowercase**. There is a potential issue with filename case that can be avoided by using lowercase for the names.  

After you finish adding a new sub and the automated request is generated, it will take some time for the request to make it to the host node and for it to auto-subscribe your node. Assuming your net tossing is working, the BBS will attempt to run network1 when you log out. Once it has generated the necessary files, it will be sent as part of the callout process listed above. If you have already gotten it working for normal user netmail, this should "just work."

## Hosting your own WWIVnet SUB

When you are are ready to host your own WWIVnet sub, here are the steps:

* Set up your sub locally in your BBS first. This is harmless.
* Get to the Sub Editor in //SYSOP, from the menu with //BE or "B" from the WFC screen.
* Choose to Insert a new SUB and fill-out the Name, and Filename fields at a minimum.
* Then choose "J" Net Info and select WWIVnet
* The SUBTYPE is the internal name of the sub in WWIVnet this must be unique (see SUBS.LST)
* Select YES you will be hosting the SUB.
* It is easiest and best to also allow auto add/drop requests. Unless your Sub is
  more exclusive.
* Select YES to add it to SUBS.LST to make it public.  
**Note:** Currently we have to manually share the subs.lst, that will be fixed in the future.
* Add your Sub to the subs.lst or request help on the WWIV Sysops Sub
* Post an announcement on the WWIVnet Sub Yellow Pages to advertise your new sub

## Custom Ports for BINKP

If you are running other BINKP protocol networks (like Fidonet), you might
need to specify a custom port for WWIVnet. 
To do this, the custom port needs to be specified in `binkp.net` by adding  
`:port#` to your entry like so:  `@206 wwiv.cloudcitybbs.com:24555`

This is managed by @1, the Network Coordinator. So you first contact them 
about this as you joing WWIVnet or if you need to make a change later. You 
will then also need to specify this custom port in wwivd config in wwivconfig.

Again, be sure to coordinate changes with 1@1 or you will be dropped off the net.

***
Even though we are no longer using the old DOS version of NETXX, the 
documentation for net37 has a lot of technical information if you'd like to 
read it that is still relevant to how the data packets are processed.

* [NET37.DOC](../archive/net37_docs.md) <- Has all the installation 
  information (Must Read!)
* [NET37TEC.DOC](../archive/net37_tec_docs.md) <- Good technical read on the 
  inner workings of WWIVnet (optional)
