# Falco's `--support` command line option

When reporting issues, it may be handy to run `falco --support` to collect version, config, and rules information via a single command. Here is some sample output, truncated for clarity:

```
$ falco --version | jq "."

{
  "cmdline": "./userspace/falco/falco --support",
  "config": "#\n# Copyright (C) 2016-2018 Draios Inc dba Sysdig.\n#\n# This file is part of falco ....\n",
  "rules_files": [
    {
      "name": "/etc/falco/falco_rules.yaml",
      "variants": [
        {
          "content": "... macro: write\n#   condition: (syscall.type=write and fd.type in (file, directory))\n#...",
          "required_engine_version": 0
        }
      ]
    },
    {
      "name": "/etc/falco/falco_rules.local.yaml",
      "variants": [
        {
          "content": "... ####################\n# Your custom rules!\n####################\n\n# Add new rules, like this one\n#...",
          "required_engine_version": 0
        }
      ]
    },
    {
      "name": "/etc/falco/k8s_audit_rules.yaml",
      "variants": [
        {
          "content": "... list: k8s_audit_stages\n  items: [\"ResponseComplete\"]\n\n#...",
          "required_engine_version": 2
        }
      ]
    }
  ],
  "system_info": {
    "machine": "x86_64",
    "nodename": "ubuntu",
    "release": "4.13.0-26-generic",
    "sysname": "Linux",
    "version": "#29~16.04.2-Ubuntu SMP Tue Jan 9 22:00:44 UTC 2018"
  },
  "version": "0.14.0"
}
```