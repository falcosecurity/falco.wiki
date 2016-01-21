\*draft notes draft notes draft notes\*

## High-level questions
### Statistical vs learning vs rule-based?
There are broadly two kinds of approaches to detecting anomalies: 
- A _statistical_ (or _learning_) approach establishes a baseline and then considers any behavior to be anomalous if it deviates significantly from that baseline. The statistical variants (e.g. or exponential smoothing) use mathematical models of the underlying properties' to compute the baseline  while the learning variants use machine learning algorithms that make fewer (if any) assumptions on statistical properties of the underlying data.
- A _rule_-based (or signature-based) approach defines attributes or patterns of anomalous behavior and uses those to deterministically decide which behavior is anomalous.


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








