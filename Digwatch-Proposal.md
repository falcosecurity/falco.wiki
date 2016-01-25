\*draft draft draft\*

This page outlines a first proposed design for _digwatch_. Digwatch is a server agent that receives a stream of sysdig events, maintains internal state (in the form of an evolving ruleset), and uses that state to decide what constitutes an anomaly or not. 

Anomalies and their associated information are output by `digwatch` and can for example be sent to a back-end, or to a local process that emails them in a human-readable way.



## Event and rule definition strawman

### Digwatch events
An event consists of the triple: `(process, syscall, object)`

where `process` is the calling process' name, `syscall` identifies the system call, and `object` is either a file/path, a network tuple, or null depending on the syscall type. The above examples effectively are already written in this format.

Note that this model can be extended. For example `process` could be extended to include certain process attributes, such as the "interactive" bit, or a lineage of parent processes. But for now let's keep things simple and try to include the bare minimum.

Note that each event is just a (slightly) higher-level representation of two corresponding enter/exit events in sysdig. Note also that there is a 1-1 correspondence between digwatch events and sysdig enter-exit pairs. 


### Rules
A rule is a triple of predicates, one per event component. In other words, a rule is composed of:
- a process name
- an action 
- an object predicate, which itself is either a path predicate or a network tuple predicate

#### Process predicates

A process predicate is a string such as "httpd", "apache", or the all-matching "*". 

(As noted above, if/when we extend events to include additional process data such as parent lineage or interactive bit, the process predicates would be similarly extended).

#### Action predicates
Actions represent semantic actions that a security user cares about. The list of possible actions and their corresponding sysdig events is below. Note that this list, while not exhaustive, does not intend to cover every possible system call that might be part of a security incident. These can be added later on (candidates include `ptrace`, `kill`, but for now the rationale is to catch the _conclusions_ of intrusions (files written, data exfiltrated), rather than all the intermediate steps that happen along the way. 

##### File

- `read` (corresponds to `syscall.type == 'open' or (syscall.type == 'read' and (fd.type=='file' or fd.type == 'directory'))`)
- `write` (corresponds to `(syscall.type == 'write' and (fd.type=='file' or fd.type == 'directory')) or syscall.type == 'mkdir' or syscall.type = 'creat' or syscall.type = 'chmod' or syscall.type = 'unlink' or syscall.type = 'rename'`)

##### Network
- `inbound` (corresponds to `syscall.type == 'listen' or syscall.type == 'accept' or (syscall.type == 'read' and (fd.type == 'ipv4' or fd.type=='ipv6'))`) (need to add `recv` and `recvfrom`)
- `outbound`: (corresponds to `(syscall.type == 'send' or syscall.type == 'connect' or syscall.type == 'sendto' or syscall.type = 'sendmsg') and (fd.type == 'ipv4' or fd.type=='ipv6'))`)

##### Process
- `clone` (corresponds to `xxx fill in`)
- `exec` (corresponds to `xxx fill in`)
- `chuid` (corresponds to `xxx fill in`)
- `insmod` (corresponds to `xxx fill in`)

#### Object predicates
##### Path predicates

A Path predicate is a file/directory path using standard "glob" syntax and semantics.

##### Network tuple predicates

A network tuple is a 5-tuple with protocol, source addr, source port, and dest addr, and dest port. Any of the members can be wildcarded.

#### Negation
Any of the components of a tuple can be negated (using the `!` operator in the strawman syntax below).

#### Example rules:

*Note the syntax is just a placeholder, to be refined later after the semantics stabilize*.


- `* write /sbin/*` (any process writes to a file in `/sbin/`)
- `httpd inbound tcp:*:!80:*:*` (inbound communication to process 'httpd' on any port other than 80)
- `* exec *` (any process executes a program)
- `* insmod *` (any process inserts a module)
- `* mount *` (any process mounts a module)


## Ruleset

A digwatch agent is configured with a ruleset, which is an ordered list of rules. For each event coming out of the sysdig event stream, the list of rules is evaluated against the event, one rule at a time, until a match is found. If a rule is matched, the event is forwarded on for alerting ("forwarding" means write the event to standard out or to a file, possibly with some additional contextual information). 

As described so far, the system should work well for general, static rule sets encoding things like "anything writing to places like /bin and /usr/bin is suspicious". However, this does not seem sufficient. Specifically, there are all sorts of suspicious behaviors that are not universal and thus cannot be hardcoded into every digwatch agent. 

For example, for some hosts/containers, any outbound connection whatsoever is a likely incident, while for others, outbound connections to a specific group of hosts are ok. Similarly for files - some hosts/containers might never do _any_ writes, while others might write to a given set of files/directories. And so on and so on - these are all application, container, and configuration-specific behaviors that cannot be configured ahead of time for all possible situations. 

So what are the options?
- Tell the user to write up the rules for their situation
- Only deal with "universal" rules (e.g. don't write to /bin) that can be expected to correspond to security incidents in a vast majority of settings

These seem ok, and indeed are required by many existing products (two that I ran into are ThreatStack and the file integrity monitoring feature of AlienVault's HIDS). 

My thinking is that we could take this approach and get a decent (not stellar) security feature if _we focus on file integrity monitoring and put aside network activity_. The reason is that asking a user to configure file rules (and/or coming up with workable defaults) seems tractable, while doing that for general network activity is much more work.

But it would of course be much better if we could cover both host and network activity _and_ not impose a complex configuration on the user. Enter adaptive rules!


## Learning rulesets

Up to now, we've assumed a static set of rules that flags anomalous actions. Now let's extend this a little to have an adaptive system that _learns_ from activity and doesn't repeat the same alerts again and again. 

Previously, when an event matched any rule, it was passed on for alerting, and when an event didn't match a rule, it was dropped. In other words, we had an implicit `NOTIFY_ALWAYS` action attached to every rule, and an implicit catch-all rule with a `DROP` action at the bottom of our set of rules. 

Now let's add a `NOTIFY_ONCE` action type that means "pass on the event for alerting, but only the first time the event is seen". The way this can be implemented is by having the system *automatically insert* a new rule (of type `DROP`) into the rule table. It should be inserted above the rule that has just matched the event.

The other associated change is that the catch-all last rule should be changed from `DROP` to `NOTIFY_ONCE`.

# Product approaches

All the above is focused on the underlying agent. This approach is simple and supports a variety of different extensions, user-facing designs and workflows. Here are some examples and ideas.



## Learning phase and one-time alerts

The point of one-time alerts is to give the user the opportunity to see new behaviors the first time they happen, and validate that they are ok. Of course, the more such alerts, the more likely users are to ignore them. 

So one possibility is to have a "learning phase" where one-time alerts are not flagged to the user. The idea is that the system automatically learns "typical" behaviors during this learning phase, so that when it switches out of learning phase, only truly "new" behaviors lead to one-time alerts. Of course, for this to work, one key assumption is that the system is not compromised during this learning phase.


## Alert severity

It seems likely that at the least, we will want to expose to the user a severity level based on whether an alert is a "one-time" alert (e.g. that originated from a `NOTIFY_ONCE` rule) or a `NOTIFY_ALWAYS` alert.


## Integration with application-layer monitoring

Just like for performance, host level security monitoring would be really nicely complemented by application-layer monitoring. 

For example, let's say we get an alert because a user ran the Mongo shell on a host where that does not normally occur. And shortly after that, we see that an outbound network connection was made to a remote host. At this point, we should be really worried that some data exfiltration has taken place. Yet, if the attacker is any good, they have probably deleted the relevant database logs, so we can't go and check those to see what (if any) commands were run. This limitation would probably be present in most standard HIDS products. But with sysdig, we have all this information already. For example, in this scenario we can easily let the user navigate to the list of mongo queries that were run in the timeframe of the alerts.







