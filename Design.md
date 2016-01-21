\*draft notes draft notes draft notes\*

## Partitioning the design space
### Dimension: Statistical vs learning vs rule-based
There are broadly two kinds of approaches to detecting anomalies: 
- A _statistical_ (or _learning_) approach establishes a baseline and then considers any behavior to be anomalous if it deviates significantly from that baseline. The statistical variants (e.g. or exponential smoothing) use mathematical models of the underlying properties' to compute the baseline  while the learning variants use machine learning algorithms that make fewer (if any) assumptions on statistical properties of the underlying data.
- A _rule_-based (or signature-based) approach defines attributes or patterns of anomalous behavior and uses those to deterministically decide which behavior is anomalous.

### Dimension: Discrete events vs numeric time-series

An anomaly detection system can operate on discrete event data and/or on time-series data.
- Discrete events could be individual file accesses, network connections, or process creations
- Time series could be cpu use over time, or bandwidth over time

### Proposal: Build a rule-based approach driven with discrete events

xxx explain why

## Data of interest

### File access
Examples: 
- process `perl` called `mkdir` on path `/usr/sbin/.shm`. 

System calls: `mkdir()`, `read()`, `write()`, `link()`, `rename()`, `symlink()`, `chmod()` (not currently decoded).

### Network access
Examples: 
- process `wget` connected to host `a.b.c.d` on port 80.
- process `foo` started listening on port `xyz`.
- process `bar` sent a packet to host `f.g.h.i` on udp port 3500.
System calls: `listen()`, `connect()`, `send()`, `socket()`


### Process actions
Examples: 
- process `perl` executed program `/sbin/iptables`
- process `httpd` changed uid to `root`

System calls: `setuid()`, `setguid()`, `clone()`, `execve()`, `fork()`...


## Event and rule definition strawman

### Digwatch events
An event consists of the triple: `(process, syscall, object)`

where `process` is the calling process' name, `syscall` identifies the system call, and `object` is either a file/path, a network tuple, or null depending on the syscall type. The above examples effectively are already written in this format.

Note that this model can be extended. For example `process` could be extended to include certain process attributes, such as the "interactive" bit, or a lineage of parent processes. But for now let's keep things simple and try to include the bare minimum.

Note that each event is just a (slightly) higher-level representation of two corresponding enter/exit events in sysdig. Note also that there is a 1-1 correspondence between digwatch events and sysdig enter-exit pairs. 


### Rules
A rule is a triple of predicates, one per event component. In other words, a rule is composed of:
- a process predicate
- a syscall predicate
- an object predicate, which itself is either a path predicate or a network tuple predicate

#### Process predicates

A process predicate is a string such as "httpd", "apache", or the all-matching "*". 

(As noted above, if/when we extend events to include additional process data such as parent lineage or interactive bit, the process predicates would be similarly extended).

#### Syscall predicates

System call predicates are just identifiers corresponding to the system calls.

#### Path predicates

A Path predicate is a file/directory path using standard "glob" syntax and semantics.

#### Network tuple predicates

A network tuple is a 5-tuple with protocol, source addr, source port, and dest addr, and dest port. Any of the members can be wildcarded.

#### Negation
Any of the components of a tuple can be negated (using the `!` operator in the strawman syntax below).

#### Example predicates:

*Note the syntax is just a placeholder, to be refined later after the semantics stabilize*.

- `* write /sbin/*` (any process writes to a file in `/sbin/`)
- `httpd listen tcp:*:!80:*:*` (process 'httpd' listens on any port other than 80)
- `* execve *` (any process executes a program)







