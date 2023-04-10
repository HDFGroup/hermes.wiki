# Performance Analysis

## Single-Node Experiments

### Multi-Tier I/O performance

In this experiment, we measure the effect of multi-tiering on overall I/O throughput. To do this, we measure the impact of adding additional tiers on I/O bandwidth for a write-only IOR workload. we define 3 different configurations. 
1. SSD: The baseline configuration contains only a SATA SSD, which has the least performance. This is meant to emulate a PFS. We did not use the actual PFS since it has the ability to distribute and gain performance by parallelism 
2. +NVMe: Add on an NVMe. We used 150GB for this.
3. +RAM: Add on RAM. We used 24GB for this. We found that the bandwidth of RAM on our system was actually lower than that of our NVMe. This is likely due to NUMA effects

We benchmarked each of the devices without Hermes individually to get performance baselines. We used IOR with 1M transfer sizes. The results are as follows:

https://drive.google.com/file/d/1wUl6hmrWiqr2FJnnTglaHoyn14mFqmHh/view?usp=share_link

After benchmarking the individual storage, we benchmarked Hermes with each configuration. We used a 40GB total dataset size, and 12 ranks. 

![image](https://drive.google.com/file/d/1DNKK9TsAoatZa7g9xEMAwIbTXfl_n18v/view?usp=share_link)

This experiment was conducted on the Ares cluster at IIT. The script for this experiment is located [here](https://github.com/lukemartinlogan/hermes_scripts/blob/master/ares/ior_write_tiered.sh)

### Metadata

In this experiment, we measure the overall throughput of various metadata operations and data structures. 