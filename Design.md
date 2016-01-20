*draft notes draft notes draft 

## High-level questions
### Statistical vs learning vs rule-based?
There are broadly two kinds of approaches to detecting anomalies: 
- A _statistical_ (or _learning_) approach establishes a baseline and then considers any behavior to be anomalous if it deviates significantly from that baseline. The statistical variants (e.g. or exponential smoothing) use mathematical models of the underlying properties' to compute the baseline  while the learning variants use machine learning algorithms that make fewer (if any) assumptions on statistical properties of the underlying data.
- A _rule_-based (or signature-based) approach defines attributes or patterns of anomalous behavior and uses those to deterministically decide which behavior is anomalous.