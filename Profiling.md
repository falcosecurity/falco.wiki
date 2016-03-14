This page documents some basic profiling of digwatch that I did in the March 2016. 

## Methodology
I used phoronix test suite to run some benchmarks. For a given benchmark, I did three runs:
- Baseline: only the test suite running
- Sysdig: `sysdig proc.pid=0` while test suite runs
- Digwatch: `digwatch` runs with a reasonable size ruleset. most events do *not* match the ruleset, which means that most of the digwatch-compiled filter will be evaluated for most events. 

The full ruleset is [here](https://github.com/draios/digwatch/blob/972c84707fd7a786214cc0fbb4a8b753a0488ebb/rules/base.txt). It comprises 18 rules. Many of these rules just have a few expressions, but some are very long. In particular, one rule uses `system_binaries`, which expands to something like `proc.name in (truncate, sha1sum, numfmt, fmt, fold, uniq,...`, enumerating over one hundred names. The full rule is `fd.sockfamily = ip and system_binaries`, which means that for every network read/write event, a comparison of the process name will be made against this list of 100+ names.


## Summary of results

For three benchmarks (apache, nginx, sqlite), digwatch has little or no performance degradation compared to sysdig. But two out of these (apache and nginx) show a significant degradation of both sysdig and digwatch compared to baseline.

For the redis benchmark, digwatch _does_ show a significant degradation compared to sysdig. My guess was that it might be the `system_binaries` rule (which has a chain of 100+ tests like`proc.name = truncate OR proc.name = ls OR ...`) but that turned out not to be the case. Running the same ruleset with the `fd.sockfamily = ip and system_binaries` rule disabled did not change the result. (As so often, obvious explanations are not the right ones when it comes to performance)...


So I tried running digwatch in a variety of ways with a subset of rules, and found there was basically a linear improvement as I removed more and more rules. There wasn't any single rule that explained the dropoff. Removing the first chunk of rules (the first two-thirds) made no difference. Then after that, each removed rule increased performance by order of 5-10%, until the sysdig performance was reached. This corresponds to the digwatch CPU going from 100% flatline down to the 30%-50% level.



Profile of system calls for redis:
(about 5m events per second per cpu from looking at the kernel docs with insmod verbose=1).

```
# Calls             Syscall             
--------------------------------------------------------------------------------
11609310            gettimeofday
1156646             epoll_ctl
352074              read
350443              write
332975              epoll_wait
7274                rt_sigprocmask
7236                clock_gettime
3621                select
2232                setrlimit
1908                procinfo
```


Profile of system calls for nginx:
(about 10-15m events per second per cpu from looking at the kernel docs with insmod verbose=1).



```
# Calls             Syscall             
--------------------------------------------------------------------------------
2935528             gettimeofday
2879033             epoll_ctl
1223131             close
1217542             write
1120296             recvfrom
909506              epoll_wait
906429              read
803527              fcntl
799420              connect
```







## Environment

I ran all these tests on a m3.large EC2 instance (2vCPU, 6.5 ECU, 7.5 GB RAM).


## Test results


Description: This is a test of ab, which is the Apache benchmark program. This test profile measures how many requests per second a given system can sustain when carrying out 1,000,000 requests with 100 requests being carried out concurrently.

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
    Estimated Time To Completion: 12 Minutes
        Running Pre-Test Script @ 02:58:35
        Started Run 1 @ 02:58:40
        Started Run 2 @ 03:01:23
        Started Run 3 @ 03:04:05  [Std. Dev: 0.40%]
        Running Post-Test Script @ 03:06:44

    Test Results:
        6255.81
        6297.79
        6300.71

    Average: 6284.77 Requests Per Second
```


#### digwatch

```

Apache Benchmark 2.4.7:
    pts/apache-1.6.1
    Test 1 of 1
    Estimated Trial Run Count:    3
    Estimated Time To Completion: 11 Minutes
        Running Pre-Test Script @ 03:17:04
        Started Run 1 @ 03:17:09
        Started Run 2 @ 03:21:44
        Started Run 3 @ 03:26:20  [Std. Dev: 0.70%]
        Running Post-Test Script @ 03:30:56

    Test Results:
        3688.38
        3662.13
        3637.37

    Average: 3662.63 Requests Per Second
```


### pts/nginx


Description: This is a test of ab, which is the Apache benchmark program. This test profile measures how many requests per second a given system can sustain when carrying out 500,000 requests with 100 requests being carried out concurrently.


#### baseline
```
NGINX Benchmark 1.0.11:
    pts/nginx-1.1.0
    Test 1 of 1
    Estimated Trial Run Count:    3
    Estimated Time To Completion: 5 Minutes
        Running Pre-Test Script @ 19:27:18
        Started Run 1 @ 19:27:23
        Started Run 2 @ 19:28:00
        Started Run 3 @ 19:28:37  [Std. Dev: 0.40%]
        Running Post-Test Script @ 19:29:11

    Test Results:
        14543.39
        14579.73
        14658.75

    Average: 14593.96 Requests Per Second
```

#### sysdig

```
NGINX Benchmark 1.0.11:
    pts/nginx-1.1.0
    Test 1 of 1
    Estimated Trial Run Count:    3
    Estimated Time To Completion: 5 Minutes
        Running Pre-Test Script @ 22:09:07
        Started Run 1 @ 22:09:15
        Started Run 2 @ 22:10:05
        Started Run 3 @ 22:10:55  [Std. Dev: 0.22%]
        Running Post-Test Script @ 22:11:44

    Test Results:
        10467.49
        10446.62
        10420.71

    Average: 10444.94 Requests Per Second
```
#### digwatch
```
NGINX Benchmark 1.0.11:
    pts/nginx-1.1.0
    Test 1 of 1
    Estimated Trial Run Count:    3
    Estimated Time To Completion: 5 Minutes
        Running Pre-Test Script @ 19:10:42
        Started Run 1 @ 19:10:47
        Started Run 2 @ 19:12:07
        Started Run 3 @ 19:13:28  [Std. Dev: 0.09%]
        Running Post-Test Script @ 19:14:47

    Test Results:
        6404.28
        6404.23
        6414.74

    Average: 6407.75 Requests Per Second
```
### pts/sqlite

Description: This is a simple benchmark of SQLite. At present this test profile just measures the time to perform a pre-defined number of insertions on an indexed database.

#### Baseline

```
SQLite 3.8.10.2:
    pts/sqlite-1.9.0 [Test Target: Default Test Directory]
    Test 1 of 1
    Estimated Trial Run Count:    3
    Estimated Time To Completion: 22 Minutes
        Running Pre-Test Script @ 17:25:06
        Started Run 1 @ 17:25:06
        Running Interim Test Script @ 17:25:41
        Started Run 2 @ 17:25:43
        Running Interim Test Script @ 17:26:14
        Started Run 3 @ 17:26:16  [Std. Dev: 0.26%]
        Running Post-Test Script @ 17:26:48

    Test Results:
        31.495387077332
        31.396175861359
        31.336725950241

    Average: 31.41 Seconds
```

#### sysdig

```
SQLite 3.8.10.2:
    pts/sqlite-1.9.0 [Test Target: Default Test Directory]
    Test 1 of 1
    Estimated Trial Run Count:    3
    Estimated Time To Completion: 2 Minutes
        Running Pre-Test Script @ 17:27:25
        Started Run 1 @ 17:27:25
        Running Interim Test Script @ 17:27:59
        Started Run 2 @ 17:28:01
        Running Interim Test Script @ 17:28:33
        Started Run 3 @ 17:28:35  [Std. Dev: 0.25%]
        Running Post-Test Script @ 17:29:06

    Test Results:
        31.677146911621
        31.592041015625
        31.519660949707
```

#### digwatch

```
SQLite 3.8.10.2:
    pts/sqlite-1.9.0 [Test Target: Default Test Directory]
    Test 1 of 1
    Estimated Trial Run Count:    3
    Estimated Time To Completion: 2 Minutes
        Running Pre-Test Script @ 17:35:03
        Started Run 1 @ 17:35:03
        Running Interim Test Script @ 17:35:38
        Started Run 2 @ 17:35:40
        Running Interim Test Script @ 17:36:12
        Started Run 3 @ 17:36:14  [Std. Dev: 0.12%]
        Running Post-Test Script @ 17:36:46

    Test Results:
        32.052881002426
        31.976752996445
        32.033918142319

```


### pts/redis

Description: Redis is an open-source data structure server.

#### Baseline

```
    pts/redis-1.0.0 [Test: LPOP]
    Average: 966618.46 
    pts/redis-1.0.0 [Test: SADD]
    Average: 823741.15 
   pts/redis-1.0.0 [Test: LPUSH]
    Average: 774072.29 
    pts/redis-1.0.0 [Test: GET]
    Average: 940949.52 
    pts/redis-1.0.0 [Test: SET]
    Average: 752518.65
```

#### scap-open 

Note: scap-open only uses 4-5% cpu (with redis-server and redis-benchmark each using ~95%) so why does it slow things down so much?

```
    pts/redis-1.0.0 [Test: LPOP]
    Average: 440146.12 
    pts/redis-1.0.0 [Test: SADD]
    Average: 459703.06 
    pts/redis-1.0.0 [Test: LPUSH]
    Average: 448121.10 
    pts/redis-1.0.0 [Test: GET]
    Average: 490705.68 
    pts/redis-1.0.0 [Test: SET]
    Average: 439883.30 
```

#### Sysdig


    pts/redis-1.0.0 [Test: LPOP]
    Average: 400705.42 
    pts/redis-1.0.0 [Test: SADD]
    Average: 413125.63 
    pts/redis-1.0.0 [Test: LPUSH]
    Average: 400857.47 
    pts/redis-1.0.0 [Test: GET]
    Average: 430744.76 
    pts/redis-1.0.0 [Test: SET]
    Average: 397147.63 


#### Digwatch

    pts/redis-1.0.0 [Test: LPOP]
    Average: 251661.67 
    pts/redis-1.0.0 [Test: SADD]
    Average: 263510.03 
    pts/redis-1.0.0 [Test: LPUSH]
    Average: 260832.80 
    pts/redis-1.0.0 [Test: GET]
    Average: 273704.97 
    pts/redis-1.0.0 [Test: SET]
    Average: 252833.55 