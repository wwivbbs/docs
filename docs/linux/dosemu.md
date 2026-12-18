# Linux DOSEMU2 Settings
***

This page covers using DOSEMU2 to run old DOS door programs on a Linux WWIV
BBS. It is written for DOSEMU2 2.0pre9 on Ubuntu 24.04 and Debian, and it
uses one dispatcher script, `rundoor.sh`, that launches every DOS door. If
you haven't installed WWIV for Linux yet, please check out
[WWIV Install on Linux](../install/linux.md).

DOSEMU2 replaces the older dosemu (dosemu1). Some dosemu1 options no longer
work. For example, `-I "dosbanner 0"` fails on DOSEMU2 with
`unrecognized command 'dosbanner'`, and the old `dosemu.users` permissions
file is no longer used.

## Overview

When a caller runs a DOS door, WWIV runs a Linux shell script. That script
prepares the drop files, writes a small DOS batch file for the door, and
starts DOSEMU2 to run it. When the door exits, the batch file ends the
DOSEMU2 session and the caller returns to the BBS.

The examples on this page assume that:

* WWIV is installed in `/opt/wwiv`, and `/opt/wwiv` is also the home
  directory of the `wwiv` user that runs the BBS.
* The DOS doors are installed in `/opt/wwiv/chains/<door>`, with lowercase
  directory and file names (see [Linux case sensitivity](#linux-case-sensitivity)).
* The dispatcher script is `/opt/wwiv/scripts/rundoor.sh`.

Adjust the paths if your installation is different. Never run WWIV or
DOSEMU2 as root.

## Installing DOSEMU2

On Ubuntu and Debian, install DOSEMU2 and the `dos2unix` package, which
provides `unix2dos`:

```shell
sudo apt install dosemu2 dos2unix
```

Run DOSEMU2 once as the `wwiv` user so that it creates its directory,
`/opt/wwiv/.dosemu`, including the C: drive in `/opt/wwiv/.dosemu/drive_c`:

```shell
dosemu -dumb -E exitemu
```

## DOSEMU2 configuration

### The dosemurc file

DOSEMU2 reads its configuration from `/opt/wwiv/.dosemu/dosemurc`. The
following settings work for DOS doors:

```
$_cpu = "80486"
$_cpu_vm = "emulated"
$_cpu_vm_dpmi = "emulated"
$_hogthreshold = (10)
$_ext_mem = (2048)
$_xms = (2048)
$_ems = (2048)
$_external_char_set = "cp437"
$_internal_char_set = "cp437"
$_layout = "us"
$_sound = (off)
$_hdimage = "+0 -1 +1"
$_lredir_paths = "/opt/wwiv"
$_color = (on)
$_xterm = (1)
$_rawkeyboard = (1)
```

* `$_cpu_vm = "emulated"` and `$_cpu_vm_dpmi = "emulated"` run the DOS CPU
  in emulation, which works without access to KVM.
* `$_hdimage = "+0 -1 +1"` leaves D: free, so the dispatcher script can map
  the current node's drop-file directory as D: for each door.
* `$_lredir_paths = "/opt/wwiv"` allows that mapping under `/opt/wwiv`.
* The character set is CP437, which DOS doors use for line drawing and
  other special characters.

If DOSEMU2 reports `using outdated config file`, the file still uses
dosemu1 syntax. DOSEMU2 usually still starts, but it may ignore some
settings, so replace the file with DOSEMU2 settings like the ones above.

### Making the door directories visible to DOS

The doors live in `/opt/wwiv/chains`, outside the DOSEMU2 C: drive. Link
that directory into C: so that DOS sees it as `C:\CHAINS`:

```shell
ln -sfn /opt/wwiv/chains /opt/wwiv/.dosemu/drive_c/chains
```

The dispatcher script also writes a batch file for each node under
`/opt/wwiv/.dosemu/drive_c/nodes`, which DOS sees as `C:\NODES`. The script
creates these directories itself when a door runs.

### autoexec.bat

`/opt/wwiv/.dosemu/drive_c/autoexec.bat` can stay close to the default. The
important line is the last one, `unix -e`, which runs the command given
with the `-E` option, in this case the batch file written by the dispatcher
script:

```batch
@echo off
break=off
path z:\bin;z:\gnu;z:\dosemu
set HELPPATH=z:\help
set TEMP=c:\tmp
prompt $P$G

REM The following needs to be the LAST line in autoexec.bat
unix -e
```

Save `autoexec.bat` with DOS line endings (`unix2dos autoexec.bat`).
`break=off` keeps callers from breaking out of a batch file with Ctrl-C.

### config.sys and fdpp

DOSEMU2 boots DOS with the fdpp kernel. fdpp does not use a `CONFIG.SYS`
file on drive C:, and DOSEMU2 prints a compatibility warning when it finds
one. To change the boot configuration, use `C:\FDPPCONF.SYS` to override it,
or `C:\USERHOOK.SYS` to extend it. Most doors run fine with the default
configuration.

## Linux case sensitivity

DOS ignores the case of file names, but Linux does not. A DOS door that
opens `DOOR.SYS` will not find a Linux file named `door.sys` if the door
asks for it by a different path, and directory names in batch files must
match the Linux names exactly. To avoid these problems:

1. Use lowercase names for the door directories and files under
   `/opt/wwiv/chains`. For example, install TradeWars 2002 in
   `/opt/wwiv/chains/tradewar`.
2. Convert unpacked door files to lowercase if they arrived with uppercase
   names, for example with `rename 'y/A-Z/a-z/' *` in the door directory.
3. Use the same lowercase names in the batch files that the dispatcher
   script writes, such as `cd c:\chains\tradewar\`.

The dispatcher script below also converts the door name it receives to
lowercase, so `/opt/wwiv/scripts/rundoor.sh %N TRADEWAR` and
`/opt/wwiv/scripts/rundoor.sh %N tradewar` start the same door.

## The rundoor.sh dispatcher script

Instead of one script per door, use a single dispatcher script,
`/opt/wwiv/scripts/rundoor.sh`. It takes the node number and the door name:

```shell
/opt/wwiv/scripts/rundoor.sh <node> <door>
```

For each door, the script:

1. Converts the common drop files in the node's temp directory,
   `/opt/wwiv/e/<node>/temp`, to DOS line endings with `unix2dos`, and
   copies them to `C:\NODES\TEMP<node>`.
2. Writes a DOS batch file, `EXTERNAL.BAT`, in that directory. The batch
   file maps the node's temp directory as drive D: with
   `lredir -f D: /opt/wwiv/e/<node>/temp`, changes to the door's directory,
   runs the door, and ends DOSEMU2 with `exitemu`.
3. Starts DOSEMU2 to run that batch file.

Because the node's temp directory is mapped as D:, doors that look for
their drop file in a fixed location can use `D:\`, for example
`D:\DOOR.SYS` or `D:\CHAIN.TXT`.

Create `/opt/wwiv/scripts/rundoor.sh` with the following contents. The
`case` statement has one entry per DOS door; add more doors above the
`*)` line.

```shell
#!/bin/bash
# rundoor.sh <node> <door>
# Example: /opt/wwiv/scripts/rundoor.sh 1 tradewar

# Ignore Ctrl-C so callers cannot break out to a shell.
trap '' INT

NODE=${1:-1}
DOOR=$(echo "$2" | tr '[:upper:]' '[:lower:]')
BBSROOT=/opt/wwiv
NODEDIR=$BBSROOT/e/$NODE/temp
DROOT=$BBSROOT/.dosemu/drive_c/nodes/temp$NODE
mkdir -p "$DROOT"

# Convert the common drop files to DOS line endings and copy them.
for f in door.sys chain.txt dorinfo1.def pcboard.sys; do
  if [ -f "$NODEDIR/$f" ]; then
    unix2dos "$NODEDIR/$f" 2>/dev/null
    cp -f "$NODEDIR/$f" "$DROOT/"
  fi
done

FILE=EXTERNAL.BAT

cleanup() {
  stty sane 2>/dev/null || true
}
trap cleanup EXIT

# Start DOSEMU2 in terminal mode with FOSSIL port 1 on a virtual COM1.
run_batch() {
  /usr/bin/dosemu \
    -tex \
    -I "serial { virtual com 1 }" \
    -E "C:\\NODES\\TEMP$NODE\\$FILE"
}

case "$DOOR" in
  tradewar|tw2002)
    # TradeWars 2002 uses CHAIN.TXT, passed as TWNODE=<node>.
    printf '@echo off\r\n' > "$DROOT/$FILE"
    printf '@lredir -f D: %s >NUL\r\n' "$NODEDIR" >> "$DROOT/$FILE"
    printf 'c:\r\n' >> "$DROOT/$FILE"
    printf 'cd c:\\chains\\tradewar\\\r\n' >> "$DROOT/$FILE"
    printf 'tw2002.exe twnode=%s\r\n' "$NODE" >> "$DROOT/$FILE"
    printf 'exitemu\r\n' >> "$DROOT/$FILE"
    run_batch
    ;;
  lord)
    # LORD uses its own START.BAT, which takes the node number.
    printf '@echo off\r\n' > "$DROOT/$FILE"
    printf '@lredir -f D: %s >NUL\r\n' "$NODEDIR" >> "$DROOT/$FILE"
    printf 'c:\r\n' >> "$DROOT/$FILE"
    printf 'cd c:\\chains\\lord\\\r\n' >> "$DROOT/$FILE"
    printf 'start.bat %s\r\n' "$NODE" >> "$DROOT/$FILE"
    printf 'exitemu\r\n' >> "$DROOT/$FILE"
    run_batch
    ;;
  bre)
    # Barren Realms Elite reads DOOR.SYS from its own directory.
    printf '@echo off\r\n' > "$DROOT/$FILE"
    printf '@lredir -f D: %s >NUL\r\n' "$NODEDIR" >> "$DROOT/$FILE"
    printf 'c:\r\n' >> "$DROOT/$FILE"
    printf 'cd c:\\chains\\bre\\\r\n' >> "$DROOT/$FILE"
    printf 'copy d:\\door.sys door.sys >NUL\r\n' >> "$DROOT/$FILE"
    printf 'BRE.EXE\r\n' >> "$DROOT/$FILE"
    printf 'exitemu\r\n' >> "$DROOT/$FILE"
    run_batch
    ;;
  # Add new doors above this line.
  *)
    echo "Unknown door: $DOOR"
    exit 1
    ;;
esac
```

Make the script executable:

```shell
chmod +x /opt/wwiv/scripts/rundoor.sh
```

Notes on the script:

* `printf '...\r\n'` writes the batch file with DOS line endings.
* `-tex` runs DOSEMU2 in terminal mode, which works when WWIV runs the
  script with STDIO.
* `-I "serial { virtual com 1 }"` gives DOS a virtual COM1, which DOSEMU2
  connects to the terminal. Configure each door to use a FOSSIL driver on
  port 1.
* `-E` takes a DOS path, so the backslashes are doubled in the shell
  script.
* `exitemu` ends the DOSEMU2 session and returns the caller to the BBS.
  Without it, the door can leave the caller at a DOS prompt.
* The `trap '' INT` line keeps a caller from using Ctrl-C to break out of
  the script into a shell.

Each door has its own setup program, such as TradeWars 2002's `TEDIT.EXE`
or LORD's `LORDCFG.EXE`. Run it under DOSEMU2 and set the drop-file path
for each node to the node's temp directory, which the door sees as `D:\`,
and set the communications option to FOSSIL on port 1.

## Adding a DOS door in ChainEdit

In ChainEdit (`//CE` at the main menu, or `C` at the WFC screen), insert a chain and
set:

```
A) Description  : TradeWars 2002
B) Filename     : /opt/wwiv/scripts/rundoor.sh %N tradewar
E) Exec Mode    : STDIO
F) Launch From  : Temp/Node Directory
H) Multi user   : Yes
```

* **B) Filename** is the dispatcher script, the node number (`%N`), and the
  door name used in the script's `case` statement.
* **E) Exec Mode** must be `STDIO`, so WWIV connects the script's input and
  output to the caller.
* **F) Launch From** can be either `Temp/Node Directory` or
  `BBS Root Directory`, because the script finds the node's temp directory
  from the node number.
* **H) Multi user** should be Yes only if the door itself supports more
  than one node at a time.

See [Chains (Doors)](../chains/doors.md) for the other ChainEdit options.

## Common gotchas

1. **Drop files with UNIX line endings.** DOS doors may not read a drop
   file correctly if its lines end with LF only. The dispatcher script
   converts the drop files with `unix2dos`.
2. **Batch files with UNIX line endings.** Batch files and `autoexec.bat`
   should use DOS line endings. Convert them with `unix2dos`.
3. **Old dosemu1 options.** `-I "dosbanner 0"` fails on DOSEMU2. Remove it.
4. **Path separators.** DOS uses backslashes, and Linux uses forward
   slashes. Inside the shell script, each backslash in a DOS path passed to
   `-E` must be doubled.
5. **File names that differ only by case.** See
   [Linux case sensitivity](#linux-case-sensitivity).
