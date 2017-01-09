Here's a sketch of the features we're planning on adding to Falco in the next several releases. When relevant, we've included links to the relevant github issues. Afterward, we'll list the specific features we're planning on adding in the next Falco relase (0.6.0). Of co\
urse, plans may change, but this should give you an idea of what's on the roadmap for Falco. If you see specific features you're especially excited for, or if you have features that you'd like to see that aren't on this list, let us know!

# Overall Roadmap

## Rule Improvements:

* Bring back rulesets devoted to specific applications like apache, cassandra, etc. We originally commented these out as enabling them all slowed down falco too much, but we probably have more headroom now that rules are initially filtered by event type. Also if we add r\
ule triggers they will only be enabled when the process is running. [[#183](https://github.com/draios/falco/issues/183)]
* Add rules that highlight k8s/mesos support. [[#184](https://github.com/draios/falco/issues/184)] [[#185](https://github.com/draios/falco/issues/185)]
* Add rules that implement as much of the CIS Docker benchmark as possible in falco. [[#186](https://github.com/draios/falco/issues/186)]
* Break rule sets into separate pieces and add ability to enable subsets of them individually (A rules.d directory would make this much easier). [[#60](https://github.com/draios/falco/issues/60)]

## Rule Mechanics Improvements

* YAML structure/handling improvements [[#146](https://github.com/draios/falco/issues/146)] [[#61](https://github.com/draios/falco/issues/61)]
* Rule triggers--load/unload sets of rules based on other rules firing. This allows gateways based on processes starting/stopping. [[#149](https://github.com/draios/falco/issues/149)]
* Add a rules.d directory where people can drop in rule files (like the ones devoted to specific applications described above). [[#187](https://github.com/draios/falco/issues/187)]

## Integrating Falco into other systems
* In the repository add puppet/ansible/k8s daemonset/mesos application configs that show how to deploy falco in those environments. [[#128](https://github.com/draios/falco/issues/128)] [[#115](https://github.com/draios/falco/issues/115)]

## New measurement capabilities
* Have the trigger for a rule be meta-information like resource usage instead of a specific action. [[#167](https://github.com/draios/falco/issues/167)]
* Flight data recorder--when a rule triggers, save the last N events to a trace file. [[#81](https://github.com/draios/falco/issues/81)]

## Misc
* Clean up the ordering of dependencies when building from source. [[#130](https://github.com/draios/falco/issues/130)]
* Add container-based tests that ensure that the built containers actually work. [[#188](https://github.com/draios/falco/issues/188)]

# 0.6.0 Planned Features

* Add a rules.d directory where people can drop in rule files.
* Add rules that highlight k8s/mesos support.
* Add rules that implement as much of the CIS Docker benchmark as possible in falco.
* Break existing ruleset into separate pieces and add ability to enable subsets of them individually (A rules.d directory would make this much easier).
* In the repository add puppet/ansible/k8s daemonset/mesos application configs that make it easy to deploy falco.
* Clean up the ordering of dependencies when building from source.