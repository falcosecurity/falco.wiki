This is a first stab at a demo flow. Very basic starting point right now, but will grow and evolve over time.

Setup:
Ubuntu VM
digwatch running with latest rules 

Steps:

##  Part 1: Introduce rules

The goal here is to provide a sense of what rules look like and what they allow. Depending on the audience and time, skip straight to the last example ("output functions").
These can be shown in an text editor, or in a gist, ... whatever works.

Talk through:

- the underlying event source and its generality
- how existing HIDS tools typically provide various subsets of this, from different vantage points
- the flexibility of built-in scripting for outputs




##### a) Three simple rules
```
# Network traffic to/from standard utility
(fd.typechar = 4 or fd.typechar = 6) and proc.name in (ls, mkdir, cat, less, ps)

# System binary is modified
evt.type = write and fd.directory in (/bin, /sbin, /usr/bin, /usr/sbin)

# Shell running in container
container.id != host and proc.name = bash
```

##### b) Macros

```
# Binary directories
bin_dir: fd.directory in (/bin, /sbin, /usr/bin, /usr/sbin)

# Core binaries
core_binaries: proc.name in (ls, mkdir, cat, less, ps)

# Network traffic to/from standard utility
(fd.typechar = 4 or fd.typechar=6) and core_binaries

# System binary is modified
evt.type = write and bin_dir

# Shell running in container
container.id != host and proc.name = bash
```

##### c) Output formats

```
# Binary directories
bin_dir: fd.directory in (/bin, /sbin, /usr/bin, /usr/sbin)

# Core binaries
core_binaries: proc.name in (ls, mkdir, cat, less, ps)

# Network traffic to/from standard utility
(fd.typechar = 4 or fd.typechar=6) and core_binaries | %evt.time: %proc.name network with %fd.l4proto

# System binary is modified
evt.type = write and bin_dir | %evt.time: System binary modified (file '%fd.filename' written by process %proc.name)

# Shell running in container
container.id != host and proc.name = bash | %evt.time: Shell running in container (%proc.name, %container.id)
```

### d) Output functions

```
# Binary directories
bin_dir: fd.directory in (/bin, /sbin, /usr/bin, /usr/sbin)

# Core binaries
core_binaries: proc.name in (ls, mkdir, cat, less, ps)

# Network traffic to/from standard utility
(fd.typechar = 4 or fd.typechar=6) and core_binaries | %evt.time: %proc.name network with %fd.l4proto

# System binary is modified
evt.type = write and bin_dir | %evt.time: System binary modified (file '%fd.filename' written by process %proc.name)

# Shell running in container
container.id != host and proc.name = bash | %evt.time: Shell running in container (%proc.name, %container.id)
```

