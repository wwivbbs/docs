# Native Linux Doors
***

Some doors are written to run directly on Linux, as a compiled program or as
a script. These doors do not need DOSEMU2. WWIV can run them directly, with
the door's input and output connected to the caller. For DOS doors on Linux,
see [Linux DOSEMU2 Settings](../linux/dosemu.md).

The examples on this page assume that WWIV is installed in `/opt/wwiv` and
that the doors are installed under `/opt/wwiv/chains`.

## How native Linux doors run

Set **E) Exec Mode** to `STDIO` in ChainEdit. In STDIO mode, WWIV connects
the door's standard input and standard output to the caller, so the door
can be any Linux program that reads from standard input and writes to
standard output.

WWIV writes the drop files for the current node before it starts the door.
They are in the node's temp directory, `/opt/wwiv/e/<node>/temp`, and use
lowercase names such as `chain.txt`, `door.sys`, and `door32.sys`.

## Permissions

The door program or script must be executable by the `wwiv` user that runs
the BBS:

```shell
chmod +x /opt/wwiv/chains/mydoor/mydoor.py
```

A script also needs a working interpreter line, such as
`#!/usr/bin/env python3`, as its first line. If you prefer, you can name the
interpreter in the ChainEdit filename instead, for example
`python3 /opt/wwiv/chains/mydoor/mydoor.py`.

## Passing information to the door

Use [replaceable parameters](parameters.md) in the ChainEdit filename to pass
the drop file, the node number, or other information to the door. Common
choices are:

| Parameter | Value |
| --------- | ----- |
| `%C` | Full path to `CHAIN.TXT` |
| `%D` | Full path to `DORINFO1.DEF` |
| `%R` | Full path to `DOOR.SYS` |
| `%E` | Full path to `DOOR32.SYS` |
| `%N` | Node (instance) number |
| `%V` | User number |

For example, `%E` expands to the current node's `door32.sys`, such as
`/opt/wwiv/e/2/temp/door32.sys`. You can also write the path yourself with
`%N`, as in `/opt/wwiv/e/%N/temp/door32.sys`.

Check the door's documentation to see which drop file and command-line
options it expects.

## Wrapper scripts

If a door needs extra setup, or is easier to start from a script, call a
wrapper script from ChainEdit. If the wrapper only starts the door, use
`exec` for the last command. `exec` replaces the wrapper script with the
door, so the door runs directly on the same terminal, and signals and the
exit status pass straight through without an extra shell process left
waiting.

## Example: a compiled native Linux door

Usurper Reborn is a native Linux build of Usurper that reads `DOOR32.SYS`
and uses standard input and output. In ChainEdit (`//CE` at the main menu,
or `C` at the WFC screen), insert a chain and set:

```
A) Description  : Usurper Reborn
B) Filename     : /opt/wwiv/chains/usurper/UsurperReborn --door32 %E --sysop-level 255
C) ACS          : user.sl >= 10
D) ANSI         : Optional
E) Exec Mode    : STDIO
F) Launch From  : Temp/Node Directory
H) Multi user   : Yes
```

If Usurper Reborn is started from a wrapper script instead, for example
from a dispatcher script that also starts DOS doors, the wrapper can end
with:

```shell
exec /opt/wwiv/chains/usurper/UsurperReborn \
     --door32 /opt/wwiv/e/$NODE/temp/door32.sys \
     --sysop-level 255
```

## Example: a script-based native Linux door

A door written in Python, or another scripting language, is set up the same
way. For example, a Python door that takes the `CHAIN.TXT` path and the node
number can be added like this:

```
A) Description  : My Python Door
B) Filename     : /opt/wwiv/chains/mydoor/mydoor.py --dropfile %C --node %N
C) ACS          : user.sl >= 10
D) ANSI         : Optional
E) Exec Mode    : STDIO
F) Launch From  : Temp/Node Directory
H) Multi user   : Yes
```

Set **H) Multi user** to Yes only if the door supports more than one node at
a time. See [Chains (Doors)](doors.md) for the other ChainEdit options.
