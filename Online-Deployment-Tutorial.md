## Aframe Account

### Logging In

First, ensure that your local ssh key has been added to your ssh agent:

```console
ssh-add <path/to/sshkey>
```

Next, login to a node on CIT with ssh agent forwarding enabled:

```console
ssh -A marie.curie@ldas-grid.ligo.caltech.edu
```

Once logged in, ssh to the aframe node with as the aframe user:
 
```console
ssh aframe@aframe.ldas.cit
```

### Directory Structure

Once logged in, you can `ls` to see the directory structure:
```console
(base) [aframe@aframe ~]$ pwd
/home/aframe
(base) [aframe@aframe ~]$ ls
aframe  cilogon_cert  dev  images  miniconda3  production  public_html  robot  software
(base) [aframe@aframe ~]$ 
```

Here's a highlevel summary of the directory contents:

- `~/robot`: Aframes kerberos keytab is located for passwordless refreshing of scitokens 
- `~/images`: Apptainer images for aframe and amplfi
- `~/dev`: Development analyses (i.e. not being used to upload triggers to `gracedb.ligo.org`)
- `~/production`: Production analyses 
- `~/software`: Github repositories for aframe and amplfi 

## Initializing an Online Run
The easiest way to initialize a new online run is with the `aframe-init` command line tool 
that is installed in the base aframe environment:


```console
(base) [aframe@aframe ~]$ pwd
/home/aframe
(base) [aframe@aframe ~]$ cd software/aframe/
(base) [aframe@aframe aframe]$ uv run aframe-init online --help
usage: aframe-init [options] online [-h] [-d DIRECTORY] [--weights-dir WEIGHTS_DIR]

optional arguments:
  -h, --help            Show this help message and exit.
  -d DIRECTORY, --directory DIRECTORY
                        (required, type: <class 'Path'>)
  --weights-dir WEIGHTS_DIR
                        (type: <class 'Path'>, default: null)
(base) [aframe@aframe aframe]$ uv run aframe-init online -d /home/aframe/dev/online-tutorial
(base) [aframe@aframe aframe]$ cd /home/aframe/dev/online-tutorial
(base) [aframe@aframe online-tutorial]]$ ls
config.yaml  crontab  prior.yaml  run.sh
```

This will create a new directory for you run at the specified path. 
You should notice 4 files in the directory:

- `config.yaml`: Main configuration file for the run 
- `prior.yaml`: Prior for filtering parameters produced by AMPLFI (this is referenced within `config.yaml`)
- `run.sh`: Bash script for launching the run 
- `crontab`: Cron file for automatically refreshing credentials, and relaunching pipeline when system reboots

## Verifying Pipeline Activity

### a. Viewing the run summary page

Summary pages for individual events and the search as a whole are created automatically during the run, and are written to the directory specified by the `MONITOR_OUTDIR` environment variable in the `run.sh` file, e.g.:
```
export MONITOR_OUTDIR=/home/aframe/public_html/o4_llpic_playground/
```

Visiting [https://ldas-jobs.ligo.caltech.edu/~aframe/](https://ldas-jobs.ligo.caltech.edu/~aframe/) and navigating to the directory given by `MONITOR_OUTDIR` allows for viewing these pages in a browser. At the top level of this directory is a `summary.html` page that indicates whether the search is active and whether the data is in analysis-ready mode. Also note that the UTC time of the last update is listed at the top of the page. If the page hasn't been refreshed in a while, the status information may be out of date.

<img width="1303" alt="image" src="https://github.com/user-attachments/assets/d10a2083-f0d2-43f9-8908-b048b46aeae9" />

Summary pages for individual events can be found in the `events` directory and will be discussed below.

### b. Check for Active `tmux` Session

If the summary hasn't been updated, it could be that the search has crashed, but it's possible that only the monitoring process failed. You can connect to the `aframe` and look to see whether the search is still running in the `tmux` session in which it was started. 

To view active tmux sessions:
```console
(base) [aframe@aframe ~]$ tmux ls
llpic-test: 1 windows (created Tue Jul  8 07:49:32 2025) [272x86]
```

To attach to a session:
```console
tmux attach -t llpic-test
```

Once connected, it should be clear whether the process is running as output logs are continuously being written to STDOUT:
```console
2025-07-09 17:57:07,221 (17:57:07,221) - root - DEBUG - Read successful
2025-07-09 17:57:07,227 (17:57:07,228) - root - DEBUG - Updating input buffer
2025-07-09 17:57:07,228 (17:57:07,228) - root - DEBUG - Updating snapshotter
2025-07-09 17:57:07,228 (17:57:07,228) - root - DEBUG - Whitening data
2025-07-09 17:57:07,230 (17:57:07,230) - root - DEBUG - Performing inference
2025-07-09 17:57:07,234 (17:57:07,234) - root - DEBUG - Updating output buffer
2025-07-09 17:57:07,310 (17:57:07,310) - root - DEBUG - Searching for event...
2025-07-09 17:57:07,310 (17:57:07,311) - root - DEBUG - Reading frames from timestamp 1436119045
```

### c. Check Running Processes

If there are no active `tmux` sessions, check whether there are the expected number of `online` processes
```console
(base) [aframe@aframe ~]$ pgrep online | wc -l
6
```

If the process count is 0, the search is not running, and again be restarted; see the section below on how to do so. If the process count is more than 0 but less than 6, it likely means that something is going wrong and the processes should be killed and the pipeline restarted.

## Log Files

There are multiple log files that capture the output of different parts of the search. In the top level of the run directory, there are `monitoring.log` and `summary_pages.log` files. Additionally, in `outputs/logs`, there are directories that correspond to each instance of the search being started. These directories contain daily log files, with the active file always being `online.log`.
```console
(base) [aframe@aframe logs]$ pwd
/home/aframe/dev/o4_llpic_playground/output/logs
(base) [aframe@aframe logs]$ ls
2025-07-08T15:03:21  2025-07-08T15:09:16  2025-07-08T21:08:18
(base) [aframe@aframe logs]$ cd 2025-07-08T21:08:18
(base) [aframe@aframe 2025-07-08T21:08:18]$ ls
online.log  online.log.2025-07-08
(base) [aframe@aframe 2025-07-08T21:08:18]$
```

### Log file descriptions

| Log file name            | Description                                  | When to examine                                             |
|--------------------------|----------------------------------------------|-------------------------------------------------------------|
| `monitoring.log`         | Tracks pipeline restarts and start-up errors | Search failing to start                                     |
| `summary_pages.log`      | Logging from the summary html pages process  | Summary pages failing                                       |
| `online.log`             | Main search logging statements               | Search crash, investigation of search behavior for an event |
| `online.log.<date>`      | Historical contents from `online.log`        | Investigation of search behavior for an event               |


## Summary pages

The output directory of the monitoring process is structured as follows:
```
outdir/
├── event_data.hdf5
├── summary.html
├── monitor.log
├── plots/
│   ├── aframe_latency.png
│   └── ...
└── events/
    ├── event_1436032137/
    │   ├── event.html
    │   └── plots/
    │       ├── H1_qtransform.png
    │       └── ...
    ├── event_1436033156/
    └── ...
```

At the top level, there is a `summary.html` page that contains information about the status of the run, as discussed above. Additionally, there is a histogram of event reporting latency. Typical latencies for MDCs should be less than 5 seconds, and less than 15 seconds for production runs. Events with latencies greater than this are worth investigating. The `event_data.hdf5` file information on a per-event basis and can be a good place to look to get started. Also on the summary page are event rate plots. When running on non-injected data streams, we want to see that the event rate roughly stays at the expected level of 1 per 2 hours. All of the individual plots can be found in the `plots` directory at this level.

Inside the `events` directory is a directory for each detected event. Each event has an `event.html` page which shows Q-plots for each active detector, Aframe's detection statistic timeseries, AMPLFI's skymaps and corner plot, and the ASD from each active detector. At the top of each event page is a link to the event in GraceDB. All of the individual plots are again located in the `plots` directory for the event, and these can be a good place to start to get an overview of how the algorithms performed.

<img width="1324" height="642" alt="image" src="https://github.com/user-attachments/assets/9422c10e-a6ee-4fb9-b11e-15609ff529fb" />

