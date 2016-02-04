# Digwatch filter optimization

This page provides an outline of an optimization scheme for digwatch filters. The background for the filtering model and the filter definition syntax is given in these [slides](https://htmlpreview.github.io/?https://gist.githubusercontent.com/henridf/bddeed8c2334461ab8a5/raw/d18a81d8a4d85bfdf38ad1506ee71221ed58243d/slides.html) and an example is in this [gist](https://gist.github.com/henridf/bddeed8c2334461ab8a5).

## Background

If we model our set of rules as a boolean function on syscalls (a simplifying assumption), then a set can be equivalently represented as a binary decision diagram. Since the optimization of BDDs is NP-complete ("Constructing optimal binary decision trees is NP-complete", Hyafil and Rivest, 1976), any optimization approach will have to be heuristic-based. 

This isn't an entirely dire situation: the same holds for packet filtering, network IDS, and related domains, where a number of practical filtering systems have successfully been built.

In these systems, there is usually some insight into the underlying "structure" of the problem that shapes the solution. 

For example, in snort, filtering is separated into two distinct pieces, one for handling header filtering and another for arbitrary string over packet payloads. Header filtering is applied first in order to "cheaply" drop as many packets as possible before string matching - but also, to reduce the set of string matching rules that need to be searched over.

In the pure packet filtering, one observation is that many packet filters have a regular structure that can be advantageously optimized for. This is what libpcap does for example (more details in the BPF+ paper).

## Overview of proposed approach

The starting assumption is that, like for packet filtering, the digwatch event filters in successive events will have a fairly regular structure, with a lot of overlap between rules. Intuitively, consider the following ruleset (which uses macros defined in the [gist](https://gist.github.com/henridf/bddeed8c2334461ab8a5)):

```

write bindirs | file_info
interactive write | file_info
write logs has_error | file_info file_contents
```

Now, let's consider an event that matches neither of the above four rules, which should be the common case for an alerting system like `digwatch`. The digwatch processor will therefore have to evaluate it against all four rules. 

The naive approach would be to evaluate each filter against the incoming event, in order. This would of course be inefficient, as we would evaluate the `write` clause (which is composed of multiple sub-clauses) three times, where we only need to evaluate it once. 

Of course, the claim is not that _all_ rules will have commonality, but that many sub-groups of them will. As another example, consider a set of network-related rules, that differ only in IP address or in traffic direction.





## 1. Macro Substitution

The first step is to parse the macros and rules, and expand all the relevant macros into their assorted rules. For example, given these macros:
```
write="evt.type=write and fd.typechar=f"
bindirs = "fd.directory contains /sbin or fd.directory contains /bin"
file_info = "%proc.name %syscall.type %fd.name %evt.arg.flags"
```
the rule `write bindirs | file_info` is expanded into

```
evt.type=write and fd.typechar=f and (fd.dir contains /sbin or fd.dir contains /bin) | %proc.name %syscall.type %fd.name
```

Note that the use of textual representation is for legibility; the implementation will likely manipulate ASTs instead.

## Conversion to disjunctive normal form

The set of rules is converted to DNF. For example, if the ruleset contained just the one rule above, the resulting DNF ruleset would be:

```
evt.type=write and fd.typechar=f and fd.dir contains /sbin  | %proc.name %syscall.type %fd.name
evt.type=write and fd.typechar=f and fd.dir contains /bin | %proc.name %syscall.type %fd.name
```

Note that there is an implicit `or` between each rule.

Also, from here on we will omit the output portion of the rule, as they not considered during optimization.

## Optimization







```
evt.type=write and fd.typechar=f and fd.dir contains /sbin  
evt.type=write and fd.typechar=f and fd.dir contains /bin 
evt.type=write and fd.typechar=f and fd.dir contains /var/log and fd.buffer contains Error
evt.type=write and fd.typechar=f and fd.name contains *.log and fd.buffer contains Error
evt.type=read and fd.typechar=f and fd.name=/etc/passwd
evt.type=connect and fd.typechar=4

```

