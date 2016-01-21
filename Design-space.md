## Partitioning the design space
### Dimension: Statistical vs learning vs rule-based
There are broadly two kinds of approaches to detecting anomalies: 
- A _statistical_ (or _learning_) approach establishes a baseline and then considers any behavior to be anomalous if it deviates significantly from that baseline. The statistical variants (e.g. or exponential smoothing) use mathematical models of the underlying properties' to compute the baseline  while the learning variants use machine learning algorithms that make fewer (if any) assumptions on statistical properties of the underlying data.
- A _rule_-based (or signature-based) approach defines attributes or patterns of anomalous behavior and uses those to deterministically decide which behavior is anomalous.

### Dimension: Discrete events vs numeric time-series

An anomaly detection system can operate on discrete event data and/or on time-series data.
- Discrete events could be individual file accesses, network connections, or process creations
- Time series could be cpu use over time, or bandwidth over time

## Proposed approach: Build a rule-based approach driven with discrete events

xxx explain why!