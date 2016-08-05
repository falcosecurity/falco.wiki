# Running Falco

Falco is intended to be run as a service. But for experimentation and designing/testing rulesets, you will likely want to run it manually from the command-line.

## Running falco as a service (after installing package)

`service falco start` will start the falco service. The default configuration logs events to syslog.

## Running falco in a container

`docker run -i -t --name falco --privileged -v /var/run/docker.sock:/host/var/run/docker.sock -v /dev:/host/dev -v /proc:/host/proc:ro -v /boot:/host/boot:ro -v /lib/modules:/host/lib/modules:ro -v /usr:/host/usr:ro sysdig/falco`

## Running falco manually

If you'd like to run falco by hand, here's the full usage description for falco:

```
Usage: falco [options]

Options:
 -h, --help                    Print this page
 -c                            Configuration file (default /mnt/sf_mstemm/work/src/falco.dev/falco/falco.yaml, /etc/falco.yaml)
 -o, --option <key>=<val>      Set the value of option <key> to <val>. Overrides values in configuration file.
                               <key> can be a two-part <key>.<subkey>
 -d, --daemon                  Run as a daemon
 -p, --pidfile <pid_file>      When run as a daemon, write pid to specified file
 -e <events_file>              Read the events from <events_file> (in .scap format) instead of tapping into live.
 -r <rules_file>               Rules file (defaults to value set in configuration file, or /etc/falco_rules.yaml).
 -L                            Show the name and description of all rules and exit.
 -l <rule>                     Show the name and description of the rule with name <rule> and exit.
 -v                            Verbose output.
 -A                            Monitor all events, including those with EF_DROP_FALCO flag.
```


