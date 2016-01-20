### Digwatch.

*Bandits beware: The sheriff is coming to containerville*

The goal of this project is to build a security incident detection system that is driven by a stream of sysdig events. 

## Background

There is a considerable prior work in incident detection systems for security, both in open source and in commercial implementations. One way to classify these existing systems is by the kind of input data they consume. This input is typically either network traffic (e.g. Snort, Suricata) or file data (e.g. Tripwire, OSSEC, Logwatch). Each domain of data is independently valuable, and each one has different strengths when it comes to detecting particular types of incidents. As such, a system that is driven exclusively by network traffic or by file data misses out on a lot of valuable signals. Combining both domains is desirable, but typically involves stitching together disparate tools for capture and analysis.

Enter sysdig, whose event stream comprises both network and host activity. By operating off a combined stream, with a uniform representation, the promise is that we can build an intrusion detection system that is far simpler and that outperforms existing network- or file-specific approaches. 