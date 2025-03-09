# System commands
Version
``` bash
 dasboot --version 
```

<details>
  <summary>Examples</summary>

Docker:
``` bash
 docker --version 
```

Podman:
``` bash
 podman --version 
```

</details>

Help
``` bash
dasboot --help
```
Help command
``` bash
dasboot <command> --help
```

# Сommands for containers
Сreating and running a container
```bash
dasboot run [OPTIONS]
```
Create new image
```bash
dasboot build <name_image> <path-to-DasbootFile>
```
Running a container
```bash
dasboot start <name/ID>
```
Stopping a container
```bash
dasboot stop <name/ID>
```
Showing a list of containers
```bash
dasboot ps
```
Showing a list of containers (including stopped ones)
```bash
dasboot ps -a
```
Getting information about a container
```bash
dasboot info <name/ID>
```
Removing a container
```bash
dasboot rm <name/ID>
```
Accessing a container
```bash
dasboot exec <name/ID>
```
