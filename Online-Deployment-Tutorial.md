## Tour of the Aframe Account

### Logging Into the Aframe Node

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

```
uv run aframe-init 
```

### Components of an Online Run
