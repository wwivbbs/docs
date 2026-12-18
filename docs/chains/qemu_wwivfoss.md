# DOS Doors with QEMU and WWIVFOSS
***

On Linux, most DOS doors run under DOSEMU2. See
[Linux DOSEMU2 Settings](../linux/dosemu.md). Another option is to run the
door in a DOS emulator that connects to WWIV over a local socket, such as
QEMU running FreeDOS. WWIV listens on the socket, and the emulator connects
the door's serial port to it, so the door's input and output reach the
caller.

## Socket exec modes in WWIV 5.10

ChainEdit's **E) Exec Mode** offers these socket modes:

* **Listen Socket Port**: WWIV listens on a local TCP port and passes the
  port number to the launcher script as `%Z`. The connection is a plain
  byte stream.
* **Listen UNIX Socket**: Like Listen Socket Port, but WWIV listens on a
  UNIX domain socket, and `%Z` is the socket path.
* **WWIVFOSS (Socket Port)**: Like Listen Socket Port, but WWIV and the door
  also exchange line control in the byte stream. Carrier and DTR travel
  in-band, so the door sees the caller hang up, and a door that lowers DTR
  returns the caller to the BBS. This mode is meant for doors run with
  [WWIVFOSS](https://github.com/wwivbbs/wwivfoss), an open source FOSSIL
  driver.

In WWIVFOSS (Socket Port) mode, WWIV sends a heartbeat every
`WWIVFOSS_HEARTBEAT` seconds (`wwiv.ini`, default 10). The door is run
with `WWIVFOSS -H10`, and the `-H` value must be at least
`WWIVFOSS_HEARTBEAT`.

When the caller hangs up, a socket door is no longer stopped at once. WWIV
closes the door's socket, or lowers DTR in WWIVFOSS mode, and gives the door
`DOOR_EXIT_GRACE` seconds (`wwiv.ini`, default 10) to save and exit.
On Linux, a door that is still running after that gets `SIGTERM`, sent to
its whole process group so that an emulator started by a launcher script is
stopped too.

WWIV writes all of the common drop files for every chain, including
`DOOR32.SYS`, whose full path is `%E`. Most DOS doors read
`CHAIN.TXT`, `DOOR.SYS`, or `DORINFO1.DEF` instead. See
[Replaceable Parameters](parameters.md).

## Sample scripts in the WWIV source

The WWIV source tree includes a sample QEMU and FreeDOS setup in
[doors/qemu-freedos](https://github.com/wwivbbs/wwiv/tree/main/doors/qemu-freedos).
It uses the BNU FOSSIL driver, and its sample chain uses **Listen Socket
Port**:

```text
A) Description  : GW
B) Filename     : /wwiv/gw.sh %N %I %Z
C) ACS          : user.sl >= 10
D) ANSI         : Optional
E) Exec Mode    : Listen Socket Port
F) Launch From  : BBS Root Directory
```

`gw.sh` writes the door command to `DOOR.BAT` in the node's temp
directory (`%I`), and FreeDOS runs that batch file when it boots. See the
`readme.txt` in that directory for the setup steps.

## WWIVFOSS launchers

The WWIVFOSS project provides ready-made launcher scripts for WWIV:
`dosdoor.sh` runs a DOS door under DOSBox-X, and `qemudoor.sh` runs one
under QEMU. Its sysop guide,
[Running DOS doors on WWIV with WWIVFOSS](https://github.com/wwivbbs/wwivfoss/blob/main/docs/wwiv.md),
covers installation, the ChainEdit settings, per-door recipes, and QEMU.

Under QEMU, the emulated serial port does not report a hang-up when the
socket closes. For that reason, QEMU doors should use **WWIVFOSS (Socket
Port)**, which carries the hang-up in the byte stream.
