# Digwatch rules

## Goals

Our goal is to provide a syntax that is:
- Flexible
- Concise
- A superset of existing sysdig event names and filter rules (e.g. leverages existing user's knowledge of sysdig)

## Approach

A ruleset is list of rules, each one consisting of a filter and an output. The syntax of a rule is `<filter> | <output>`, consisting of a filter (in regular sysdig filter syntax) followed by an output (in regular sysdig output format).

The processor handles an incoming event by evaluating it against each rule's filter. If the rule passes a filter, then the corresponding output is emitted, and further rules are not processed. If the rule fails all filters, then the event is dropped. 

For example:

```
proc.pname=bash and syscall.type=write and fd.directory contains /sbin | %proc.name %fd.name
syscall.type=accept and fd.lport!=80 | %proc.name %syscall.type %fd.name
```

## Macros
Macros are a mechanism to factor out common sub-filters that are repeated in many rules. The syntax of a macro is <name>: <filter>.

For example:
```
write: (syscall.type=write and fd.typechar=f) or syscall.type=mkdir or syscall.type=creat or syscall.type=rename
interactive: evt.type=execve and proc.pname=bash
```

With the above two macros, we can rewrite the filter 
`evt.type=execve and proc.pname=bash (syscall.type=write and fd.typechar=f) or syscall.type=mkdir or syscall.type=creat or syscall.type=rename fd.directory contains /sbin or fd.directory contains /usr/bin | %proc.name %syscall.type` 

as

`interactive and write and fd.directory contains /sbin or fd.directory contains /usr/bin`. 

And adding another macro `interactive: fd.directory contains /sbin or fd.directory contains /usr/bin`, we can shorten the filter further to:

`interactive and write and sysdirs`.

