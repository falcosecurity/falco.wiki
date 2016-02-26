This page documents some (very basic) profiling of digwatch that I did on 2016-02-25. 

## Methodology
I used phoronix test suite to run some benchmarks. For a given benchmark, I did three runs:
- Baseline: only the test suite running
- Sysdig baseline background: `sysdig proc.pid=0` while test suite runs
- Digwatch: `digwatch` runs with a reasonable size ruleset. most events do *not* match the ruleset, which means that most of the digwatch-compiled filter will be evaluated for most events. 

(The ruleset is [here](https://gist.githubusercontent.com/henridf/bddeed8c2334461ab8a5/raw/fafc2893c9f0c79be5d8bf41d7eb9024d01a0f26/defs.txt))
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


