# Falco Configuration

Falco's configuration file is a [YAML](http://www.yaml.org/start.html)
file containing a collection of `key: value` or `key: [value list]` pairs.

Any configuration option can be overridden on the command line via the `-o/--option key=value` flag. For `key: [value list]` options, you can specify individual list items using ``--option key.subkey=value``.

The current configuration keys are:

####`rules_file: <path>`

the location of the rules file. This can also be overridden on the command line via `-r`.

####`json_output: [true|false]`

whether to use JSON output for alert messages.

####`log_stderr: [true|false]`

if true, log messages describing falco's activity will be logged to stderr. Note these are *not* alert messages--these are log messages for falco itself.

####`log_syslog: [true|false]`

if true, log messages describing falco's activity will be logged to syslog.

####`log_level: [emergency|alert|critical|error|warning|notice|info|debug]`

Minimum log level to include in logs. Note: these levels are separate from the priority field of rules. This refers only to the log level of falco's internal logging.

####`syslog_output`

a list containing these sub-keys:

* `enabled: [true|false]`: if true, falco alerts will be sent via syslog

####`file_output`

a list containing these sub-keys:

* `enabled: [true|false]`: if true, falco alerts will be sent to the specified file
* `filename: <path>`: the location of the file to which alerts will be sent


####`stdout_output`

a list containing these sub-keys:

* `enabled: [true|false]`: if true, falco alerts will be sent to standard output

####`program_output`

a list containing these sub-keys:

* `enabled: [true|false]`: if true, falco alerts will be sent to a program
* `program: <program>`: the program to run for each alert. This is started via a shell, so you can specify a command pipeline to allow for additional formatting.



