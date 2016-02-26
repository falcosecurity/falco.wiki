This page documents some (very basic) profiling of digwatch that I did on 2016-02-25. 

## Methodology
I used phoronix test suite to run some benchmarks. For a given benchmark, I did three runs:
- Baseline: only the test suite running
- Sysdig: `sysdig proc.pid=0` while test suite runs
- Digwatch: `digwatch` runs with a reasonable size ruleset. most events do *not* match the ruleset, which means that most of the digwatch-compiled filter will be evaluated for most events. 

The full ruleset is [here](https://gist.githubusercontent.com/henridf/bddeed8c2334461ab8a5/raw/fafc2893c9f0c79be5d8bf41d7eb9024d01a0f26/defs.txt). After parsing/expansion, it is equivalent to this filter:

```
(((((((syscall.type = write and (fd.type = directory or fd.type = file and (((fd.directory = /usr/sbin or fd.directory = /bin or fd.directory = /sbin or fd.directory = /usr/bin or (((syscall.type = rename or syscall.type = mkdir or (((syscall.type = unlink_at or syscall.type = remove or syscall.type = rmdir or syscall.type = unlink and ((((evt.arg[0] contains /bin or evt.arg[0] contains /sbin or evt.arg[0] contains /usr/bin or evt.arg[0] contains /usr/sbin or (((evt.arg[1] contains /bin or evt.arg[1] contains /sbin or evt.arg[1] contains /usr/bin or evt.arg[1] contains /usr/sbin or ((((syscall.type = read and evt.dir = > and (fd.type = directory or fd.type = file and fd.name contains .so and ( not (((fd.directory contains /lib/x86_64-linux-gnu or fd.directory contains /usr/lib/x86_64-linux-gnu or fd.directory contains /usr/lib/sudo or ((fd.directory contains /lib64 or fd.directory contains /user/lib64 or fd.directory contains /usr/libexec) or evt.res = EACCES or (syscall.type = setns and proc.name != sysdig or (((syscall.type = listen and evt.dir = > or (syscall.type = accept and evt.dir = < and ( not (fd.lport = 22 or (fd.lport = 9300 or fd.lport = 9200)
``` 



## Environment

I ran all these tests on a Linux VM (Ubuntu) running in VirtualBox on Mac. The VM had two CPUs and 2GB RAM.

## Test results

### pts/apache-1.6.1

#### Baseline
```
Apache Benchmark 2.4.7:
    pts/apache-1.6.1
    Test 1 of 1
    Estimated Trial Run Count:    3
    Estimated Time To Completion: 10 Minutes
        Running Pre-Test Script @ 18:05:45
        Started Run 1 @ 18:05:50
        Started Run 2 @ 18:07:52
        Started Run 3 @ 18:09:56  [Std. Dev: 1.48%]
        Running Post-Test Script @ 18:11:54

    Test Results:
        8393.71
        8270.31
        8519.31

    Average: 8394.44 Requests Per Second
```

#### Sysdig
```
Apache Benchmark 2.4.7:
    pts/apache-1.6.1
    Test 1 of 1
    Estimated Trial Run Count:    3
    Estimated Time To Completion: 12 Minutes
        Running Pre-Test Script @ 19:32:49
        Started Run 1 @ 19:32:54
        Started Run 2 @ 19:38:25
        Started Run 3 @ 19:44:02  [Std. Dev: 0.95%]
        Running Post-Test Script @ 19:49:30

    Test Results:
        3038.97
        2996.3
        3051.21
```

#### open-scap
Given that sysdig seemed very low, I also ran with `open-scap`:

```
Apache Benchmark 2.4.7:
    pts/apache-1.6.1
    Test 1 of 1
    Estimated Trial Run Count:    3
    Estimated Time To Completion: 14 Minutes
        Running Pre-Test Script @ 20:18:34
        Started Run 1 @ 20:18:39
        Started Run 2 @ 20:21:50
        Started Run 3 @ 20:24:54  [Std. Dev: 2.35%]
        Running Post-Test Script @ 20:27:54

    Test Results:
        5327.84
        5500.24
        5578.89

    Average: 5468.99 Requests Per Second
```


#### digwatch

```
Apache Benchmark 2.4.7:
    pts/apache-1.6.1
    Test 1 of 1
    Estimated Trial Run Count:    3
    Estimated Time To Completion: 14 Minutes
        Running Pre-Test Script @ 21:00:08
        Started Run 1 @ 21:00:13
        Started Run 2 @ 21:05:45
        Started Run 3 @ 21:11:18  [Std. Dev: 0.14%]
        Running Post-Test Script @ 21:16:48

    Test Results:
        3035.86
        3030.93
        3039.23

    Average: 3035.34 Requests Per Second
```