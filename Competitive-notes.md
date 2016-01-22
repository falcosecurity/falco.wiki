# Commercial
## Threatstack 
"Continuous security monitoring for your cloud."

Threatstack provides a host intrusion detection system that is currently focused on servers running in AWS. They deploy an agent that monitors:
- process events (start, stop, network connections) via `auditd`
- user events (commands run) 
- file/directory activity via `inotify` and `fanotify`

Their support docs explicitly state that they do not install a kernel module.

It is a rule-based system, with rules like:

- `(command = "scp" or command = "wget") and type = "start" and syscall = "execve"`
- `type="connect" and connection.addr != null and connection.addr != "127.0.0.1"`

Rules are configured by the user, with a number of pointers [here](https://threatstack.zendesk.com/hc/en-us/articles/203022169-Defensive-Policy-Creation-Use-Cases-and-What-to-Look-For).


Based on [this](https://threatstack.zendesk.com/hc/en-us/articles/205992556-Tabbed-Alert-View-A-New-Way-to-Manage-Alerts) it looks like their system can routinely generate _lots_ of alerts.


Also, based on [this](https://threatstack.zendesk.com/hc/en-us/articles/200635804-How-do-I-Configure-File-Integrity-Monitoring-FIM-Rules-) their FIM feature does not consider which process is accessing/modifying a file.







# Open source
## Snort
## Suricata
## OSSEC
