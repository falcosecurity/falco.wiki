# Introduction

As of Falco 0.13.0, falco supports a second source of events in addition to system call events: [K8s Audit Events](https://kubernetes.io/docs/tasks/debug-application-cluster/audit/#audit-backends). An improved implementation of k8s audit events was introduced in k8s v1.11 and provides a log of requests and responses to [kube-apiserver](https://kubernetes.io/docs/admin/kube-apiserver). Since almost all cluster management tasks are done through the api server, the audit log is a way to track the changes made to your cluster. Examples of this include:

* Creating/destroying pods, services, deployments, daemonsets, etc.
* Creating/updating/removing config maps or secrets
* Attempts to subscribe to changes to any endpoint

Once you've configured your cluster with audit logging and selected which events you'd like to pass along to falco, you can write falco rules that read these events and send notifications for suspicious or other notable activity.

# Falco Changes

The overall architecture of Falco remains the same, with events being matched against sets of rules, with a rule identifying suspicious/notable behavior. What's new is that there are two parallel independent streams of events being read separately and matched separately against the sets of rules instead of just one.

To receive k8s audit events, falco embeds a [libmicrohttpd](https://www.gnu.org/software/libmicrohttpd/) webserver that listens on a configurable port and accepts POST requests on a configurable endpoint. Details on configuring the embedded webserver are on the [config page](Falco-Configuration). The posted json object comprises the event.

A given rule is tied to either system call events or k8s audit events, via the `source` attribute. If not specified, the source defaults to `sinsp`. Rules with source `sinsp` are matched against system call events. Rules with source `k8s_audit` are matched against k8s audit events.

## Conditions and Fields

Like system call rules, a condition field for k8s audit rules is a logical expression based on operators and event fields (e.g. `ka.username`). A given event field selects one property value from the json object. For example, the field `ka.username` first identifies the `user` object within the k8s audit event, and then selects the `username` property of that object.

Falco includes a number of predefined fields that access common properties of the k8s event/json object. You can view these via `falco --list <source>`, using `k8s_audit` for `<source>`. The current list of fields is defined [here](Supported-Fields).

If you wish to select a property value of the k8s audit event/json object that isn't covered by one of the predefined fields, you can use `jevt.value[<json pointer>]`. A [JSON Pointer](http://rapidjson.org/md_doc_pointer.html) is a way to select a single property value from a json object. This allows you to select arbitrary property values from the k8s audit event to create your rule's condition. For example, an equavalent way to extract `ka.username` is `jevt.value[/user/username]`.

## K8s Audit Rules

Rules devoted to k8s audit events are in [k8s_audit_rules.yaml](https://github.com/falcosecurity/falco/blob/add-k8s-audit-events/rules/k8s_audit_rules.yaml) (XXX/mstemm note--change repo link). When installed as a daemon, falco installs this rules file to `/etc/falco/`, so they are available for use.

# Enabling K8s Audit Logs

In order to enable k8s audit logs, you need to change the arguments to the `kube-apiserver` process to add `--audit-policy-file` and `--audit-webhook-config` arguments and provide files that implement an audit policy/webhook config. Exactly how to do this is somewhat out of the scope of falco's documentation, but we've provided some example files [here](https://github.com/falcosecurity/falco/blob/add-k8s-audit-events/examples/k8s_audit_config/README.md) that show how we added audit logging to minikube.