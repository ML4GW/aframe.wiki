When an online run is finished, its run directory is moved to `~/archive` so that we keep a record of what ran.


## 1. Stop the search and move the run directory

First make sure nothing is still running from the run directory, and that the crontab won't relaunch it after a reboot:

```console
(base) [aframe.online@aframe ~]$ pgrep -af production/o4c
(base) [aframe.online@aframe ~]$ crontab -l
```

`pgrep` should print nothing. If the crontab has an `@reboot` line for this run, remove it with `crontab -e`.

Then move the directory into `~/archive`, keeping the run's name:

```console
(base) [aframe.online@aframe ~]$ export RUN=o4c
(base) [aframe.online@aframe ~]$ mv ~/production/$RUN ~/archive/$RUN
(base) [aframe.online@aframe ~]$ cd ~/archive/$RUN
```

## 2. Checksum the models, data and configs

```console
(base) [aframe.online@aframe o4c]$ sha256sum models/* data/* config.yaml prior.yaml run.sh > SHA256SUMS
```

This takes a minute or so for the larger data files. The hashes identify exactly which model and which background the run used. They also let anyone check a later copy of the archive by running this from inside the copy:

```console
sha256sum -c SHA256SUMS
```

If the run used files kept somewhere other than `models/` and `data/`, add them to the command.

## 3. Write `NOTES.md`

`NOTES.md` is the first thing someone opening the archive should read. These commands give the basic facts:

```console
(base) [aframe.online@aframe o4c]$ ls output/logs | head -n1                                       # first start
2025-08-26T16:44:59
(base) [aframe.online@aframe o4c]$ tail -n1 output/logs/$(ls output/logs | tail -n1)/online.log    # last log line
2025-10-16 18:02:15,759 (18:02:15,760) - root - DEBUG - Reading frames from timestamp 1444672947
(base) [aframe.online@aframe o4c]$ grep -rhoP "Uploading to GraceDb server: \K\S+" output/logs | sort -u
GdbServer.production
GdbServer.test
(base) [aframe.online@aframe o4c]$ ls output/events | wc -l
475
```

Then write `NOTES.md`, starting from this template:

```markdown
# o4c

Archived 2026-10-19 by <your name>.

- Ran: 2025-08-26 16:44 to 2025-10-16 18:02 UTC
- GraceDB servers: production, test
- Events: 475
- Container: online:v1.1.6, online:v1.1.7
- Hashes of the models, data and configs: see SHA256SUMS

## Notes

- ...
```

Under Notes, add anything specific to the run that can't be inferred from the files that may be useful to future readers.

## 4. Make it read-only

```console
(base) [aframe.online@aframe o4c]$ chmod -R a-w ~/archive/$RUN
```

This guards against accidental edits. If a correction is ever needed, `chmod -R u+w ~/archive/$RUN` undoes it. After making the change, record it in `NOTES.md`, and make the directory read-only again.
