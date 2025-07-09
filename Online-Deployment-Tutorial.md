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

Summary of the directories:
- `~/software`
- `~/software`
- `~/software`
- `~/software`




## Initializing an Online Run
```
uv run aframe-init 
```

### Components of an Online Run
