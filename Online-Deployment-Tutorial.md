## Aframe Account

### Logging In

First, login to the ldas-grid head node

```console
ssh -A marie.curie@ldas-grid.ligo.caltech.edu
```

Once logged in, ssh to the aframe node with as the aframe user
 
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


