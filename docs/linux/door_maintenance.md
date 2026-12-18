# Nightly Door Maintenance on Linux
***

Many door games need a maintenance program to run once a day. The maintenance
program advances the game's clock, processes turns, updates scores, and
performs other end-of-day work. WWIV does not run door maintenance by itself,
so the sysop schedules a script that runs each door's maintenance program.

This page shows a nightly maintenance script for a Linux BBS that runs its
DOS doors under DOSEMU2. The examples assume that WWIV is installed in
`/opt/wwiv`, that the DOS doors are installed under
`/opt/wwiv/chains`, and that DOSEMU2 is set up as described in
[Linux DOSEMU2 Settings](dosemu.md), including the link that makes
`/opt/wwiv/chains` appear in DOS as `C:\CHAINS`.

## Choosing how to run the script

There are two ways to run the maintenance script once a day:

* **cron**: the operating system runs the script at a fixed time. This is the
  recommended method, because the script runs at the same time every day,
  even if nobody calls the BBS.
* **The Begin Day event**: WWIV runs the command in `BEGINDAY_CMD` in
  `/opt/wwiv/wwiv.ini` once a day, either when wwivd runs the Begin Day
  event or when the first caller after midnight logs on. See
  [Event Management](../cfg/eventmgmt.md).

**Warning:** Use only one of these methods. If the script is scheduled in cron
and is also set as `BEGINDAY_CMD`, the nightly maintenance runs twice each
day, which can advance game dates twice or process turns more than once.

### Scheduling with cron

Edit the `wwiv` user's crontab, not root's, so that the maintenance
programs and their files are owned by the same user that runs the BBS:

```shell
crontab -e -u wwiv
```

Add a line that runs the script at 4:05 a.m. every day:

```text
5 4 * * * /opt/wwiv/scripts/nightly.sh
```

cron does not use your login shell's `PATH` or aliases, so use the full
path to the script. If you move or rename the script, update the crontab line
as well. cron does not report a missing script anywhere that you would
normally look, so a stale path can stop the maintenance without any warning.

Check that the line is saved:

```shell
crontab -l -u wwiv
```

### Using the Begin Day event instead

If you prefer WWIV to run the maintenance, set `BEGINDAY_CMD` in
`/opt/wwiv/wwiv.ini`:

```ini
BEGINDAY_CMD   = /opt/wwiv/scripts/nightly.sh
```

If you switch from the Begin Day event to cron, comment out the
`BEGINDAY_CMD` line by putting a `;` in front of it:

```ini
;BEGINDAY_CMD   = /opt/wwiv/scripts/nightly.sh
```

## Running DOS maintenance programs under DOSEMU2

Run each DOS maintenance program with DOSEMU2 in dumb mode, which needs no
terminal:

```shell
dosemu -dumb -quiet -E "C:\CHAINS\TRADEWAR\EXTERN.EXE"
```

* `-dumb` sends the DOS program's output to standard output, so it can be
  written to a log file.
* `-quiet` leaves out the DOSEMU2 startup message.
* `-E` runs the command after DOS boots and exits DOSEMU2 when the command
  finishes.

### Change to the door's directory first

`-E` runs the command from `C:\`, the root of the DOS C: drive. Some
maintenance programs expect to start in the door's own directory, because
they look for their data and configuration files in the current directory.
Barren Realms Elite and Scrabble are examples. If such a program starts in
`C:\`, it cannot find its files, and it fails or does nothing.

The reliable way to handle this is a small batch file that changes to the
door's directory before it runs the maintenance program, and then exits
DOSEMU2:

```text
c:
cd C:\CHAINS\BRE
BRE.EXE PLANETARY
exitemu
```

DOS batch files need DOS line endings (CR LF). The helper function in the
script below writes this batch file for each door.

## The nightly.sh script

Save the following as `/opt/wwiv/scripts/nightly.sh`:

```bash
#!/bin/bash
# /opt/wwiv/scripts/nightly.sh
# Nightly door maintenance for WWIV on Linux, run by cron or BEGINDAY_CMD.
# Runs as the wwiv user.

LOGDIR=/opt/wwiv/logs
mkdir -p "$LOGDIR"
LOG="$LOGDIR/nightly-$(date +%Y%m%d).log"
exec >>"$LOG" 2>&1

# Where DOSEMU2 keeps the DOS C: drive, and the temporary batch file in it.
DRIVE_C=/opt/wwiv/.dosemu/drive_c
BAT="$DRIVE_C/NIGHTLY.BAT"

failures=0

echo "===== Nightly maintenance started: $(date) ====="

# run_dos LABEL DOOR_DIR COMMAND
# Runs a DOS maintenance COMMAND under DOSEMU2, starting in DOOR_DIR.
run_dos() {
    local label="$1"
    local door_dir="$2"
    local cmd="$3"
    local status

    echo "--- $label ---"
    echo "DIR: $door_dir"
    echo "CMD: $cmd"

    # Write C:\NIGHTLY.BAT with DOS (CR LF) line endings.
    printf 'c:\r\n' > "$BAT"
    printf 'cd %s\r\n' "$door_dir" >> "$BAT"
    printf '%s\r\n' "$cmd" >> "$BAT"
    printf 'exitemu\r\n' >> "$BAT"

    timeout 300 /usr/bin/dosemu -dumb -quiet -E 'C:\NIGHTLY.BAT'
    status=$?
    rm -f "$BAT"

    if [ "$status" -eq 0 ]; then
        echo "OK: $label"
    else
        echo "WARNING: $label failed with exit status $status"
        failures=$((failures + 1))
    fi
    echo
}

cd /opt/wwiv || exit 1

# ------------------------------------------------------------------
# Doors
# ------------------------------------------------------------------
run_dos "TradeWars EXTERN"  'C:\CHAINS\TRADEWAR' 'EXTERN.EXE'
run_dos "FFS fishmant"      'C:\CHAINS\FFS'      'FISHMANT.EXE'
run_dos "BRE Planetary"     'C:\CHAINS\BRE'      'BRE.EXE PLANETARY'
run_dos "BRE Scores"        'C:\CHAINS\BRE'      'BRE.EXE SCORES'
run_dos "BRE Outbound"      'C:\CHAINS\BRE'      'BRE.EXE OUTBOUND'
run_dos "Scrabble maint"    'C:\CHAINS\SCRBBLE'  'SDMAINT.EXE 14'
run_dos "Wheel maint"       'C:\CHAINS\WOF'      'WOFMAINT.EXE'
# ------------------------------------------------------------------
# Add more doors here as you enable them
# ------------------------------------------------------------------
# run_dos "LORD maint"      'C:\CHAINS\LORD'     'LORDMAINT.EXE'
# run_dos "Trivia maint"    'C:\CHAINS\TRIVIA'   'TRIVIA.EXE /MAINT'

echo "===== Nightly maintenance finished: $(date), $failures failed ====="

if [ "$failures" -gt 0 ]; then
    exit 1
fi
exit 0
```

Make the script executable:

```shell
chmod +x /opt/wwiv/scripts/nightly.sh
```

### How the script works

* The script writes all output to `/opt/wwiv/logs/nightly-YYYYMMDD.log`, one
  log file per day.
* `run_dos` takes three arguments: a label for the log, the door's DOS
  directory, and the maintenance command to run in that directory.
* For each job, `run_dos` writes `C:\NIGHTLY.BAT` with CR LF line endings.
  The file is `NIGHTLY.BAT` in `/opt/wwiv/.dosemu/drive_c` on Linux.
  DOSEMU2 then runs that batch file, which changes to the door's directory,
  runs the maintenance program, and exits.
* `timeout 300` stops a maintenance program that hangs after five minutes,
  so one stuck door cannot hold up the rest of the jobs.
* The temporary batch file is removed after each job.
* Each job records its exit status. A failed job is logged as a warning, and
  the script continues with the next job. At the end, the script logs how
  many jobs failed, and it exits with status 1 if any job failed.
* A native Linux maintenance program does not need DOSEMU2. Run it directly
  from the script, and log its exit status in the same way.

Change the door list to match the doors you run. Check each door's
documentation for the name and options of its maintenance program.

## Testing the script

Run the script by hand as the `wwiv` user, then read today's log:

```shell
/opt/wwiv/scripts/nightly.sh
echo "exit status: $?"
cat /opt/wwiv/logs/nightly-$(date +%Y%m%d).log
```

Every job should end with an `OK` line. If a job shows a warning, look at
the DOSEMU2 output above it in the log, and check that the door's directory
and the maintenance command are spelled correctly. Also check the door's own
data to confirm that the maintenance actually ran.

## Doors run in other ways

The script above covers DOS doors under DOSEMU2, and native Linux programs
that can be run directly. Doors that run under another emulator, or that are
hosted by a remote door service, may have their own maintenance commands.
Follow the documentation for that door or service.
