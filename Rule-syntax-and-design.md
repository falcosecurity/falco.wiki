# Goals

Our goal is to provide a syntax that is:
- Flexible
- Concise
- A superset of existing sysdig event names and filter rules (e.g. leverages existing user's knowledge of sysdig)

# Approach

A ruleset is list of rules, each one consisting of a filter and an output. The syntax of a rule is `<filter> | <output>`, consisting of a filter (in regular sysdig filter syntax) followed by an output (in regular sysdig output format).

The processor handles an incoming event by evaluating it against each rule's filter. If the rule passes a filter, then the corresponding output is emitted, and further rules are not processed. If the rule fails all filters, then the event is dropped. 

For example:

```
proc.pname=bash and syscall.type=write and fd.directory contains /sbin | %proc.name %fd.name
syscall.type=accept and fd.lport!=80 | %proc.name %syscall.type %fd.name
```




