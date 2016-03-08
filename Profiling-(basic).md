This page documents some (very basic) profiling of digwatch that I did on 2016-03-07. 

## Methodology
I used phoronix test suite to run some benchmarks. For a given benchmark, I did three runs:
- Baseline: only the test suite running
- Sysdig: `sysdig proc.pid=0` while test suite runs
- Digwatch: `digwatch` runs with a reasonable size ruleset. most events do *not* match the ruleset, which means that most of the digwatch-compiled filter will be evaluated for most events. 

The full ruleset is [here](https://github.com/draios/digwatch/blob/972c84707fd7a786214cc0fbb4a8b753a0488ebb/rules/base.txt). It comprises 18 rules. Many of these rules just have a few expressions, but some are very long. In particular, one rule uses `system_binaries`, which expands to something like `proc.name in (truncate, sha1sum, numfmt, fmt, fold, uniq,...`, enumerating over one hundred names. The full rule is `fd.sockfamily = ip and system_binaries`, which means that for every network read/write event, a comparison of the process name will be made against this list of 100+ names.






## Environment

I ran all these tests on a m3.large EC2 instance (2vCPU, 6.5 ECU, 7.5 GB RAM) running in VirtualBox.


## Test results

### pts/apache-1.6.1

#### Baseline
```
Apache Benchmark 2.4.7:
    pts/apache-1.6.1
    Test 1 of 1
    Estimated Trial Run Count:    3
    Estimated Time To Completion: 4 Minutes
        Running Pre-Test Script @ 01:58:53
        Started Run 1 @ 01:58:58
        Started Run 2 @ 02:01:02
        Started Run 3 @ 02:03:06  [Std. Dev: 0.02%]
        Running Post-Test Script @ 02:05:09

    Test Results:
        8234.93
        8238.81
        8237.85

    Average: 8237.20 Requests Per Second
```

#### Sysdig
```
Apache Benchmark 2.4.7:
    pts/apache-1.6.1
    Test 1 of 1
    Estimated Trial Run Count:    3
    Estimated Time To Completion: 11 Minutes
        Running Pre-Test Script @ 02:43:12
        Started Run 1 @ 02:43:17
        Started Run 2 @ 02:47:52
        Started Run 3 @ 02:52:28  [Std. Dev: 0.28%]
        Running Post-Test Script @ 02:57:02

    Test Results:
        3680.96
        3668.18
        3660.68

    Average: 3669.94 Requests Per Second
```

#### scap-open
Given that sysdig seemed very low, I also ran with `scap-open`:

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