# WWIV and FTN (FIDO) Networks

***

## Fido Technology Nets (FTN)

This covers nets based on the FidoNet standards. You can read about how to join
FidoNet proper on [FidoNet.org](http://www.fidonet.org/), and see
[About Joining FidoNet](https://www.fidonet.org/joinfido.html) for a short
overview of the process.

**NOTE:** There are other FTN-based nets with their own policies and rules to
join. Links will be provided below as they are identified.

## About WWIV FTN Networking

Net5x (aka the native network stack in WWIV 5+) supports Fido Technology
Network (FTN) networking as well as the traditional WWIVnet style networking.
WWIV uses its own built-in BinkP mailer and tosser, so no external mailer,
front end, or tosser is needed.

The pieces involved are:

| Program  | Role for FTN |
| -------- | ------------ |
| wwivd    | Listens for incoming BinkP connections (port 24554 by default) and starts `networkb --receive`. It can also make automatic callouts. |
| networkb | The BinkP mailer. It sends and receives bundles, packets, and TIC files. |
| networkc | The cleanup tool. It runs the other network programs as needed. |
| networkf | Converts between FTN packets and bundles and WWIV style packets. `networkf import` tosses inbound mail, and `networkf export` creates outbound bundles. |
| network2 | Moves mail from `local.net` into WWIV's message bases, and auto-adds new echo areas when that is enabled. |
| networkt | Tosses TIC files and their files into WWIV file areas. |

When a BinkP session ends, `networkb` moves the received files into place and
runs `networkc` for that network. `networkc` runs `networkf import`,
`networkt` (if TIC processing is enabled), `networkf export`, and `network2` as
needed, so inbound mail normally appears without any manual steps.

## Adding FidoNet Step by Step

The rest of this page walks through adding FidoNet, or another FTN, to a new
or existing WWIV 5.10 system:

1. [Get a node number and your uplink's details](#step-1-get-a-node-number-and-your-uplinks-details)
2. [Create the FTN network in wwivconfig](#step-2-create-the-ftn-network-in-wwivconfig)
3. [Configure the network settings](#step-3-configure-the-network-settings)
4. [Add your uplink on the Addresses page](#step-4-add-your-uplink-on-the-addresses-page)
5. [Install the nodelist](#step-5-install-the-nodelist)
6. [Set up wwivd for BinkP on port 24554](#step-6-set-up-wwivd-for-binkp-on-port-24554)
7. [Make the first poll and check the log](#step-7-make-the-first-poll-and-check-the-log)
8. [Request a node number, if you do not have one yet](#step-8-request-a-node-number-if-you-do-not-have-one-yet)
9. [Set up EchoMail subs](#step-9-set-up-echomail-subs)
10. [Send and receive NetMail](#step-10-send-and-receive-netmail)
11. [Set up file areas for TIC files](#step-11-set-up-file-areas-for-tic-files)
12. [Troubleshooting](#troubleshooting)

### Step 1: Get a node number and your uplink's details

If you already have a FidoNet node number, skip to the list of details below.

If you do not have a node number yet, you need to find the coordinator who
assigns node numbers for your area, and a system that will be your uplink.
Policy 4 describes the official procedure. One common approach is:

* Work out which FidoNet region you are in. For Zone 1 (US and Canada),
  [FidoNet.us](http://www.fidonet.us/) can help.
* Download the current nodelist, unpack it, and open it in a text editor.
* Search for `Region,` followed by your region number. That line names the
  Regional Coordinator and the areas the region covers.
* Below the region line, look for lines that start with `Host`. Those are
  nets. If one of them lists your city or a nearby city, contact that Net
  Coordinator. The host's address is `1:HOST/0`, where `HOST` is the net
  number.
* If no net covers your area, contact the Regional Coordinator instead, at
  `1:REGION/0`.

While you are waiting for a node number, you still need an address to put in
your configuration so that you can exchange NetMail with the coordinator. A
common convention is to use node 9999 in the coordinator's net, for example
`1:123/9999`. Ask the coordinator which temporary address to use, because
some nets use a different convention.

Before you configure WWIV, collect these details from your uplink or
coordinator:

* Your own FTN address, or the temporary address to use for now.
* The uplink's FTN address, for example `1:123/1`.
* The uplink's BinkP host name and port, usually `bbs.example.org` and
  `24554`.
* The BinkP session password.
* The packet password, if the uplink uses one.
* The TIC password, if you will receive file echoes.
* Which echo areas and file echoes you want, and how the uplink links them.

### Step 2: Create the FTN network in wwivconfig

Run `wwivconfig` and choose **N) Networks**. Press **I** to insert a network,
choose the position, and select **Fido** as the network type. A new Fido
network is named `New FTNNet`, uses the directory `newnet.dir`, and has its
internal node number set to 1.

The network editor for an FTN network looks like this:

```
+--------------------------------- Net: FidoNet [.1] (Fido) -----+
| Net Name      : FidoNet                                        |
| Directory     : net/fidonet/                                   |
| Auto Add Subs : No                                             |
| Auto Add INI  :                                                |
| Settings      : [Enter to Edit]                                |
| Addresses     : [Enter to Edit]                                |
+----------------------------------------------------------------+
```

* **Net Name**: The name shown to callers. Unlike WWIVnet, it is not used as
  the BinkP domain for an FTN network.
* **Directory**: The network directory. It is relative to the WWIV home
  directory unless you give a full path, for example `net/fidonet/`. If the
  directory does not exist, `wwivconfig` asks whether to create it.

  After you change **Directory** from `newnet.dir` to your own directory,
  press **Esc** to go back to the Networks list, and then select the network
  again before you open **Settings**. `wwivconfig` only reads the network
  directory when the network editor opens, so if you go straight into
  **Settings**, it creates the subdirectories under `newnet.dir` instead of
  your network directory.
* **Auto Add Subs**: When set to Yes, `network2` creates a WWIV sub
  automatically when EchoMail arrives for an echo area that is not configured
  yet. Leave it set to No for now, and turn it on in
  [Step 9](#step-9-set-up-echomail-subs).
* **Auto Add INI**: The INI file with the defaults for auto-added subs,
  relative to the network directory. Leave it blank for now. `wwivconfig`
  checks that the file exists, and it warns you if it does not, so set this
  field in [Step 9](#step-9-set-up-echomail-subs), after you create
  `backbone.ini`.
* **Settings**: The FTN settings for this network.
* **Addresses**: The systems that you exchange mail with, stored in
  `fido_callout.json`.

The internal node number is always 1 for an FTN network. It is not used
externally, and it is not shown in the editor.

### Step 3: Configure the network settings

Move to **Settings** and press Enter. These are the defaults for the network.

```
+--------------------------------- [Press Enter to Edit] --------+
|    FTN Address: 1:123/456@fidonet                              |
|  Nodelist Base: nodelist                                       |
|  Backbone File: backbone.na                                    |
|    Inbound Dir: in/                                            |
|    Temp In Dir: tempin/                                        |
|   Temp Out Dir: tempout/                                       |
|   Outbound Dir: out/                                           |
|    NetMail Dir: netmail/                                       |
|  BadPacket Dir: badpackets/                                    |
|        TIC Dir: tic/                                           |
|    Unknown Dir: unknown/                                       |
|    Origin Line: Example BBS                                    |
|         Mailer: BSO (FLO) [Recommended]   Process TIC  : Yes   |
|      Transport: WWIV BinkP                Cvt Hearts   : No    |
|         Max Age: 0                        Cvt WWIV Pipe: Yes   |
|                                      Allow Pipe Codes: Yes     |
+----------------------------------------------------------------+
```

| Field | Description |
| ----- | ----------- |
| FTN Address | Your own address on this network, for example `1:123/456@fidonet`. Include the `@domain` part. `networkb` uses it as the BinkP domain for this network, and it logs `Domain is empty for FTN address` when it is missing. |
| Nodelist Base | The base name of the nodelist file, without the path or extension, for example `nodelist`. See [Step 5](#step-5-install-the-nodelist). |
| Backbone File | An echo list in `BACKBONE.NA` format, in the network directory. It is used to name subs that are imported or auto-added. |
| Inbound Dir | Where received bundles and packets are placed for `networkf import`. Default `in/`. |
| Temp In Dir | Where `networkf` unpacks inbound bundles. Default `tempin/`. |
| Temp Out Dir | Where `networkf` builds outbound packets. Default `tempout/`. |
| Outbound Dir | Where outbound bundles and FLO files wait to be sent. Default `out/`. |
| NetMail Dir | The NetMail directory, used by attach style mailers. Default `netmail/`. |
| BadPacket Dir | Where packets with a wrong packet password are moved. Default `badpackets/`. |
| TIC Dir | Where received TIC files and their files are placed for `networkt`. Default `tic/`. |
| Unknown Dir | Where other received files are moved. Default `unknown/`. |
| Origin Line | The text of the ` * Origin:` line added to outgoing EchoMail. If it is empty, the BBS name is used. |
| Mailer | `BSO (FLO)` is recommended with WWIV's built-in BinkP. `NetMail (ATTACH)` is for attach style mailers. |
| Transport | `WWIV BinkP` or `Directory`. This setting is not currently used. |
| Max Age | The maximum age, in days, of an inbound EchoMail message that will still be imported. 0 means no limit. Older messages are skipped and logged as `Too old FTN message`. |
| Process TIC | Whether TIC files are accepted and tossed for this network. |
| Cvt Hearts | Convert WWIV heart color codes to standard pipe color codes on export. |
| Cvt WWIV Pipe | Convert WWIV user color pipe codes to standard pipe color codes on export. |
| Allow Pipe Codes | Allow pipe codes, and do not strip outbound pipe codes. |

The directory names are relative to the network directory. Leave them as the
short default names (`in/`, `tempin/`, `tempout/`, `out/`, `netmail/`,
`badpackets/`, `tic/`, and `unknown/`), and do not repeat the network
directory in front of them. When you press Enter on one of these fields and
the subdirectory does not exist, `wwivconfig` asks whether to create it, so
you can step through the fields and let `wwivconfig` create each
subdirectory under the network directory.

For a basic setup, set **FTN Address**, **Nodelist Base**, and
**Origin Line**, leave **Mailer** at `BSO (FLO) [Recommended]`, and leave the
directory defaults as they are.

### Step 4: Add your uplink on the Addresses page

On the **Addresses** page, you will see the list of addresses in this
network's `fido_callout.json`. Press Enter to edit the selected address,
**I** to insert an address, or **D** to delete one. Each address is a system
that you connect to, or that connects to you, such as your uplink or hub. It
is not your own FTN address.

```
+---- Select Address ----+
| 1:123/1                |
+------------------------+
```

Press **I** and enter your uplink's address in `Z:N/O` form, for example
`1:123/1`. The BinkP port defaults to 24554.

```
+------------------------ Address: 1:123/1 ----------------------+
|     BinkP Host: bbs.example.org                                |
|     BinkP Port: 24554                                          |
|     Session PW: MYPASSWORD                                     |
|                                                                |
|         Routes: 1:*                                            |
|    Packet Type: FSC-0039 Type 2+                               |
|    Compression: ZIP                                            |
|   Max Arc Size: 0                                              |
|   Max Pkt Size: 0                                              |
|  Bundle Status: Crash                                          |
|                                                                |
|      Packet PW: MYPASSWORD      Auto Callout: Yes              |
|         Tic PW:                 Every N min: 60                |
|     AreaFix PW:                 Min K: 0                       |
+----------------------------------------------------------------+
```

| Field | Description |
| ----- | ----------- |
| BinkP Host | The host name of the remote system. It is required for callouts. |
| BinkP Port | The remote system's BinkP port. If it is 0, 24554 is used. |
| Session PW | The BinkP session password agreed with the remote system. It is entered in upper case. |
| Routes | The addresses whose mail is sent through this system. See [Routing](#routing). |
| Packet Type | `FSC-0039 Type 2+` or `unset`. |
| Compression | `ZIP`, `ARC`, or `PKT` to send plain packets without bundling. |
| Max Arc Size | Not implemented yet. |
| Max Pkt Size | Not implemented yet. |
| Bundle Status | `Normal`, `Crash`, `Direct`, `Immediate`, or `Hold`. This selects the FLO file extension (`.flo`, `.clo`, `.dlo`, `.ilo`, or `.hlo`). `Direct` sends to the destination without using routes. `Hold` files are not sent by `networkb`. |
| Packet PW | The password written into outbound FTN packets, and checked on inbound packets from this system. At most 8 characters, entered in upper case. |
| Tic PW | If set, an incoming TIC file from this system must carry this password. At most 8 characters. |
| AreaFix PW | Not implemented yet. |
| Auto Callout | Whether `wwivd` may call this system automatically. |
| Every N min | Call this system at least every N minutes, even when nothing is waiting. The default is 15. |
| Min K | Call when at least this many kilobytes are waiting to be sent, if that happens before the next timed call. |

For a leaf node, set **Routes** to the zone followed by `:*`, for example
`1:*`, so that all mail for the network goes through the uplink.

**Compression** set to `ZIP`, the usual choice, needs `zip` and `unzip` on
your system `PATH`. Having them in the WWIV directory, such as `C:\WWIV`, is
not enough, because `networkf` changes into the temporary inbound or
temporary outbound directory before it runs the archiver. On Windows, add
`C:\WWIV`, or a utilities folder that contains `zip.exe` and `unzip.exe`, to
`PATH`. Or set **Compression** to `PKT` to send plain packets without
bundling, but inbound ZIP bundles from other systems still need `unzip` on
`PATH`.

#### Session password vs. packet password

These are two different passwords:

* The **Session PW** is the BinkP session password. It is checked while the
  two mailers connect. If it is wrong, the session ends with an error such as
  `Incorrect password received`.
* The **Packet PW** is stored inside each FTN packet. `networkf import`
  compares it with the Packet PW configured for the address that created the
  packet. If they do not match, the packet is moved to the BadPacket
  directory and `networkf.log` shows `Unexpected packet password from node`.

#### fido_callout.json

The addresses are saved in `fido_callout.json` in the network directory. You
normally edit it with `wwivconfig`, but it can be read or checked by hand.
For example:

```json
{
    "callout": {
        "1:123/1": {
            "routes": "1:*",
            "packet_config": {
                "packet_type": "type2+",
                "compression_type": "ZIP",
                "packet_password": "MYPASSWORD",
                "tic_password": "",
                "areafix_password": "",
                "max_archive_size": 0,
                "max_packet_size": 0,
                "netmail_status": "c"
            },
            "binkp_config": {
                "host": "bbs.example.org",
                "port": 24554,
                "password": "MYPASSWORD"
            },
            "callout_config": {
                "auto_callouts": true,
                "call_every_x_minutes": 60,
                "min_k": 0
            }
        }
    }
}
```

The `netmail_status` value is a single letter: `f` (Normal), `c` (Crash),
`d` (Direct), `i` (Immediate), or `h` (Hold).

Older versions of WWIV kept a default packet configuration in
`networks.json`. When `wwivconfig` converts an older configuration, it
merges those defaults into each address in `fido_callout.json`, so each
address now carries its own packet settings.

#### Routing

Routing decides which system outbound mail is sent to. The **Routes** field of
an address is a space separated list of routes. A route is a partial address
ending in `*` as a wildcard, and it may start with `!` to be a negative
match.

Example:

```
"1:* !1:123/*" matches everything in zone 1, except for everything in
net 1:123.
```

A leaf node usually routes everything for the network through its uplink or
hub, so it puts the zone number, a colon, and a wildcard in the Routes field
of the uplink:

```
1:*   This routes everything for zone 1 through this address.
```

If a destination has its own entry in `fido_callout.json`, mail for it is
sent directly to that system. If no route matches, the mail is also sent
directly to the destination address, which only works if that system can be
reached.

### Step 5: Install the nodelist

WWIV uses the nodelist to check FTN NetMail addresses and to choose which FTN
network an address belongs to. Put the uncompressed nodelist in the network
directory, named with the **Nodelist Base** and a numeric extension, for
example `nodelist.355`. WWIV picks the newest matching file by its date and
extension. It does not unpack archived nodelists, so unpack a zipped nodelist
before copying it into place.

If the nodelist cannot be loaded, sending FTN NetMail still works, but the
BBS logs `Unable to validate FTN address against nodelist.`

Where to get the nodelist:

* Ask your uplink for the current nodelist, or subscribe to the `NODELIST`
  file echo once TIC files are being received.
* Check [FidoNet.org](https://www.fidonet.org/) or
  [nodelist.fidonet.cc](https://nodelist.fidonet.cc/).
* Search for `FidoNet nodelist download` or `nodelist.zNN`.
* Other FTNs, such as fsxNet, include their nodelist in the network info
  pack.

FidoNet publishes a new nodelist every week, often with daily difference
files. You can update the nodelist by hand, or with a scheduled job that
downloads, unpacks, and installs the latest file under the next
`nodelist.NNN` name.

### Step 6: Set up wwivd for BinkP on port 24554

In `wwivconfig`, open the `wwivd` configuration and check these settings:

* **BinkP Port**: Set it to `24554`. `wwivd` only listens for BinkP
  connections when this port is greater than 0.
* **Net Callouts**: Set it to Yes if you want `wwivd` to poll your uplink
  automatically.

Leave **Net Receive Cmd** and **Net Callout Cmd** at their defaults unless
you have a custom setup.

See [Telnet and SSH Server](../conn/telnet.md) for the `wwivd` settings.
Restart `wwivd` after changing them. If other systems will call you, forward
TCP port 24554 from your router to the computer running `wwivd`.

The calling system must be listed on the **Addresses** page of the FTN
network, because `networkb` only accepts sessions from addresses in
`fido_callout.json`. If no address matches, the session ends with
`Unable to find common nodes`.

### Step 7: Make the first poll and check the log

Poll your uplink by hand from the WWIV directory, where `1` is the number of
the FTN network in `networks.json`, starting at 0:

```
networkb --send --net=1 --node=1:123/1
```

Then look in `networkb.log` in the WWIV log directory. A successful,
password protected session shows a line like this:

```
RECV:  M_OK: Passwords match; secure session.
```

A session that used a plain text password shows
`Passwords match; insecure session` instead.

On Linux, prefix commands run from the WWIV directory with `./`, for example
`./networkb --send --net=1 --node=1:123/1`.

To have `wwivd` poll automatically after that, set **Auto Callout** to Yes
for the uplink's address, set **Every N min**, make sure **Net Callouts** is
Yes in the `wwivd` configuration, and restart `wwivd`. `wwivd` checks about
once a minute. If you would rather poll from `cron`, schedule the same
`networkb --send` command shown above.

### Step 8: Request a node number, if you do not have one yet

Once a poll succeeds, send your node number request to the coordinator as a
NetMail message, following Policy 4. See
[Step 10](#step-10-send-and-receive-netmail) for the NetMail address format.

When the coordinator assigns your node number:

* Change **FTN Address** in the network settings to your new address, keeping
  the `@domain` part.
* If you were using a temporary address, tell your uplink about the change.
* Poll again, and check that the session still succeeds.

### Step 9: Set up EchoMail subs

Ask your uplink to link the echo areas you want. WWIV does not have an
AreaFix or FileFix responder, and it does not send AreaFix requests, so the
uplink links echoes for you.

Add subs normally. To network a sub, use **(J)** from BoardEdit to add a
network, and choose the FTN network. Instead of a WWIVnet subtype, enter the
ECHOTAG of the echo area. WWIV then asks:

```
Which FTN system (address) is the host?
```

Enter the address of your uplink, for example `1:123/1`. WWIV writes that
address to the subscriber file `nECHOTAG.net` in the network directory, and
`networkf export` sends your posts in that echo to every address listed in
that file.

If your uplink is `1:123/1` and your ECHOTAG is `WWIV_TEST`, then the file
is named `nWWIV_TEST.net` and contains this line:

```
1:123/1
```

Please note that on case sensitive file systems, the echo tag is all
uppercase, but the `n` prefix and `.net` suffix are lowercase.

#### Automatically adding subs

When **Auto Add Subs** is Yes, `network2` creates a sub when it finds
EchoMail for an echo area that is not configured. To set it up:

1. Create the **Auto Add INI** file, for example `backbone.ini`, in the
   network directory. `wwivconfig` does not create `backbone.ini`
   automatically. It uses the `[backbone]` section:

```ini
[backbone]
post_acs = user.sl >= 20
read_acs = user.sl >= 10
maxmsgs = 5000
uplink = 1:123/1
conf = A
```

   Set `uplink` to your EchoMail uplink's address. It is written to the new
   sub's `nECHOTAG.net` file. `conf` is optional and lists the conferences
   for the new sub.
2. Optionally, put an echo list in `BACKBONE.NA` format in the network
   directory, and set **Backbone File** in the network settings to its name.
   If the echo tag is listed there, the new sub uses its description as the
   sub name. Otherwise the echo tag itself is used as the name. Ask your
   uplink for their current `backbone.na` (or `fsxnet.na` on fsxNet), so
   that it matches the echoes they carry, or search for
   `FidoNet backbone.na`.
3. After `backbone.ini` exists, run `wwivconfig`, choose **N) Networks**,
   select the FTN network, set **Auto Add Subs** to Yes, and set
   **Auto Add INI** to `backbone.ini`.

If the INI file is missing, `network2.log` shows
`Unable to auto add subtype, INI file missing`.

To create subs for every echo in a backbone file at once, use:

```
wwivutil subs import --net=N
```

where `N` is the number of the FTN network in `networks.json`, starting at 0.

### Step 10: Send and receive NetMail

FTN NetMail works much like WWIVnet NetMail. The difference is addressing.
In WWIV 5.10, the format is:

```
Username (zone:net/node)@32765
```

For example, to send NetMail to the sysop of `1:123/1`:

```
Sysop (1:123/1)@32765
```

The address must be in parentheses. If you have more than one FTN network,
you will be asked to select the network from a list. If a nodelist is
available, WWIV checks the address against it and asks for confirmation if
the address is not listed.

Inbound NetMail is delivered to the local user named in the message. If no
local user has that name, `network2` writes the message to `dead.net` and logs
`Received email to user`. The name is matched against user handles, and then against real names.

### Step 11: Set up file areas for TIC files

If your network carries file echoes, set **Process TIC** to Yes. Received
`.tic` files are checked, and if a **Tic PW** is configured for the sending
system, the TIC password must match. The TIC file and the file it describes
are then moved to the TIC directory.

To receive a file echo, edit the destination file area with `//DE`, choose
**T) FTN Area Tags**, and add the echo's AREA tag for the FTN network. The
tags are stored in the `area_tags` list of that directory in
`data/dirs.json`. `networkt` matches the AREA tag in each TIC file,
case insensitively, and moves the file into that file area with its
description. A TIC file whose AREA tag is not configured is left in the TIC
directory, and `networkt.log` shows `Unable to find AREA_TAG for tic file`.

`networkt` only tosses files locally. It does not forward TIC files to other
systems.

### Troubleshooting

Each program writes its own log file in the WWIV log directory, for example
`networkb.log`, `networkf.log`, `networkt.log`, and `network2.log`. See
[Managing Log Files](../cfg/logfiles.md).

| Symptom | What to check |
| ------- | ------------- |
| `Incorrect password received` in `networkb.log` | The BinkP **Session PW** does not match the remote system's. |
| `Unable to find node config for node` | The address is not on the **Addresses** page, or it has no **BinkP Host**. |
| `Error (NETWORKB-0004): Unable to find common nodes` | The remote system has not added your FTN address to its `fido_callout.json` yet, your address is not on the **Addresses** page, or the address or domain does not match. |
| `Domain is empty for FTN address` | Add the `@domain` part, for example `@fidonet`, to **FTN Address**. |
| No incoming connections | **BinkP Port** in the `wwivd` configuration is not set, `wwivd` was not restarted, or port 24554 is not forwarded. |
| `wwivd` never calls out | **Auto Callout** is No for the address, or **Net Callouts** is No in the `wwivd` configuration. |
| `Unexpected packet password` in `networkf.log` | The **Packet PW** for the system that created the packet does not match. The packet is moved to the BadPacket directory. |
| `Unable to find message of subtype` in `network2.log` | EchoMail arrived for an echo area that has no sub, and it was written to `dead.net`. Add the sub, or enable **Auto Add Subs**. |
| `Unable to validate FTN address against nodelist.` | The nodelist is missing, still archived, or **Nodelist Base** does not match its file name. |
| `Received email to user` in `network2.log` | Inbound NetMail was addressed to a name that is not a local user, and it was written to `dead.net`. |
| `Unable to find AREA_TAG for tic file` in `networkt.log` | The file area does not have that AREA tag under **T) FTN Area Tags** in `//DE`. |
| `Failed executing:` followed by an archiver command in `networkf.log` | The archiver, such as `zip` or `unzip`, is not on `PATH`. Put the WWIV directory, or the folder that contains the archiver, on `PATH`. |

## Command Line Tools

WWIV networking has the following command line tools:

| command  | description |
| -------- | ----------- |
| network1 | Moves mail from p*.net to local.net or s*.net. |
| network2 | Moves mail from local.net into WWIV's message bases. |
| network3 | Creates bbsdata.* and checks network consistency. |
| networkb | The BinkP mailer for WWIVnet and FTN networks. |
| networkc | Cleanup tool, runs the other network programs as needed. |
| networkf | FTN tool. `networkf import` imports FTN bundles and packets, and `networkf export` exports `s32765.net` to FTN bundles. |
| networkt | Processes TIC files in FTN networks. |

The `--net` option selects the network by its number in `networks.json`,
starting at 0.

## Current Status

FTN support works for leaf nodes. It is not currently expected to be used by
mail hubs.

### What doesn't work

* AreaFix and FileFix
* Forwarding TIC files to other systems
* Multiple AKAs for one FTN network
* Compression other than ZIP or ARC
* Max packet and archive sizes
* Multiple packets per bundle (WWIV makes 1 bundle per packet)
* 5D addressing
* Packet types other than Type 2+

### What has net5x been tested with?

* D'Bridge
* Mystic BBS's MIS
* Manually copying packets to Mystic BBS

## Other Known FTNs with URLs

* [fsxNet](http://bbs.nz/#fsxNet) - One of the most active FTN type networks outside of FidoNet.
* [WhisperNet](http://www.cr1mson.org/whispernet.html)

# Other Links

* http://www.bbscorner.com/bbsnetworks/
* http://www.net229.org/dbridge.htm
