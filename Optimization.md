# Digwatch filter optimization

This page provides an outline of an optimization scheme for digwatch filters. The background for the filtering model and the filter definition syntax is given in these [slides](https://htmlpreview.github.io/?https://gist.githubusercontent.com/henridf/bddeed8c2334461ab8a5/raw/d18a81d8a4d85bfdf38ad1506ee71221ed58243d/slides.html) and an example is in this [gist](https://gist.github.com/henridf/bddeed8c2334461ab8a5).

## Background

If we model our set of rules as a boolean function on syscalls (a simplifying assumption), then a set can be equivalently represented as a binary decision diagram. Since the optimization of BDDs is NP-complete ("Constructing optimal binary decision trees is NP-complete", Hyafil and Rivest, 1976), any optimization approach will have to be heuristic-based. 

This isn't an entirely dire situation: the same holds for packet filtering, network IDS, and related domains, where a number of practical filtering systems have successfully been built.

In these systems, there is usually some insight into the underlying "structure" of the problem that shapes the solution. 

For example, in snort, filtering is separated into two distinct pieces, one for handling header filtering and another for arbitrary string over packet payloads. Header filtering is applied first in order to "cheaply" drop as many packets as possible before string matching - but also, to reduce the set of string matching rules that need to be searched over.

In the pure packet filtering, one observation is that many packet filters have a regular structure that can be advantageously optimized for. This is what libpcap does for example (more details in the BPF+ paper).

## Overview of proposed approach
### Redundancy across rules
The key observation is that, like packet filters, the digwatch event filters in successive events will have a fairly regular structure, with a lot of overlap between rules. Let's assume the following ruleset (using macros defined in the [gist](https://gist.github.com/henridf/bddeed8c2334461ab8a5)):

```

write bindirs | file_info
interactive write | file_info
write logs has_error | file_info file_contents
```

Now, consider an incoming event that matches neither of the three rules. 

The naive approach would be to evaluate each filter against the event, in order. But this would be inefficient: we would evaluate the `write` clause (itself composed of multiple sub-clauses) three times, where we only need to evaluate it once. 

Of course, the claim is not that _all_ rules will have such commonality, but that many sub-groups of them will. As another example, consider a set of network-related rules, that differ only in IP address or in traffic direction.


### Redundant predicate evaluation

Our goal is therefore to avoid redundant evaluation of clauses in successive rules. The term for this is  _redundant predicate elimination_. While this optimization is not highly profitable in traditional languages (because redundant predicates do not occur very often), it is very relevant in the special case of predicate languages. And indeed it is the core of the BPF optimization approach (for details see the [BPF+ paper](http://research.microsoft.com/en-us/um/people/abegel/papers/bpf.pdf).

The question is now how to implement RPE on a digwatch ruleset. The remainder of this design doc outlines a proposed approach that seems simple enough to implement in the course of this project. Before jumping into details, a few high-level points:

- The approach is based on a control-flow graph intermediate representation (IR) of the rule set. This IR is useful not only for the specific optimization proposed here, but also for other possible optimizations that could be added further out. In other words, it is a good basis for future extensions.
- My plan is to do the optimization in Lua, and then call c++ functions to construct the resulting optimized CFG that is used by the c++ runtime over the event stream.


## Optimization

This section describes the optimization algorithm. The first three steps serve to get the rule set in a canonical representation on which it will then be easy to do redundant predicate elimination (steps x and y)

### 1. Macro Substitution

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

### 2. Conversion to disjunctive normal form

The set of rules is converted to DNF. For example, if the ruleset contained just the one rule above, the resulting DNF ruleset would be:

```
evt.type=write and fd.typechar=f and fd.dir contains /sbin  | %proc.name %syscall.type %fd.name
evt.type=write and fd.typechar=f and fd.dir contains /bin | %proc.name %syscall.type %fd.name
```

Note that there is an implicit `or` between each rule.

Also, from here on we will omit the output portion of the rule, as they not considered during optimization.

### 3. Filter reordering

We then "sort" each filter so that successive event fields are considered in the same order. We can do this because the _and_ operator is commutative. For example, if we had two rules like so:

```
fd.dir contains /sbin and evt.type=write and fd.typechar=f and proc.pname=bash
evt.type=write and fd.typechar=f and fd.dir contains /bin
```

The re-ordered version would be (with whitespace inserted for legibility):

```
evt.type=write and fd.typechar=f and proc.pname=bash and fd.dir contains /sbin
evt.type=write and fd.typechar=f and                     fd.dir contains /bin 
```


A key question is _how_ to order each rule. For now let's assume a static, manually-defined ordering like the one above. (Smarter approaches that take into account which fields are used in successive rules are possible as a further optimization).


### 4. Constructing the Control-Flow Graph

The steps above were done over each filter independently. It is now time to put them together as one big CFG. Each node in the CFG corresponds to a single boolean clause (for example `evt.type=read` or `fd.name contains /bin`). From each non-terminal node there are two exiting branches. The branch going to the write is taken when the node evaluates to True. The branch going down/left is taken when the node evaluates to False.


Here is a CFG:

![](https://cloud.githubusercontent.com/assets/1022041/12826631/c72f42ac-cb30-11e5-94e2-d77904d8180b.JPG)

which corresponds to the following ruleset:
```
evt.type=read fd.typechar=f proc.pname=bash fd.name contains /etc/sudoers
evt.type=read fd.typechar=f fd.name contains /etc/passwd
evt.type=write fd.typechar=f fd.name contains /sbin
evt.type=connect fd.typechar=4
evt.type=connect fd.typechar=6
```

### 5. Optimizing the Control-Flow Graph


This picture shows why we did steps 2 (DNF) and 3 (ordering) above: they give the CFG a regular structure over which it is easy to introduce "shortcuts" that avoid redundant predicate evaluation. 

Here is the CFG with such "shortcuts" introduced:

![](https://cloud.githubusercontent.com/assets/1022041/12826969/699a71fa-cb32-11e5-8908-cff4e89a9e2e.JPG)

Note for example that when the first (upper-left) `read` evaluates to false, we jump straight to the third row, rather than going through the second row as we did in the non-optimized CFG. (This is a simple ruleset, but it is plausible to imagine many such rows starting with `read`, where this shortcut will be a significant saving). Similarly, note how the 'false' branch exiting `bash` has been similarly moved straight to `/etc/passwd` in the second row. We won't comment every shortcut here but there are more in the Figure.

With this canonical CFG representation, the algorithm that creates shortcuts is a simple iterative pass over the CFG.  


