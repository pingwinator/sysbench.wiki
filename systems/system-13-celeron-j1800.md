# System 13: Intel Celeron J1800

[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)

---

## Specifications

- **Board/Platform**: QNAP TS-251+ NAS
- **Processor**: Intel Celeron J1800 (Bay Trail)
- **Architecture**: x86_64
- **Cores/Threads**: 2/2
- **Max Frequency**: 2410 MHz
- **L2 Cache**: 1 MB
- **RAM**: 16 GB
- **Memory Type**: DDR3L

## Performance

### CPU
- **Single-Thread**: 153.20 events/sec
- **Multi-Thread**: 163.05 events/sec
- **Scaling Efficiency**: 53%

### Memory
- **Write**: 1,965 MiB/s
- **Read**: 3,226 MiB/s
- **Read/Write Ratio**: 1.6x

## Analysis

- **CPU**: The Celeron J1800 (Bay Trail, 2013) is a critically underperforming processor. It is the **slowest x86 CPU tested**, with single-threaded performance even worse than the older Celeron 1007U. Its most significant issue is a **severe architectural bottleneck** that prevents it from scaling properly, resulting in the **worst multi-thread scaling efficiency (53%)** of any system. The second core provides almost no additional performance.
- **Memory**: Despite having 16GB of RAM, the system is severely limited by its old DDR3L memory and a tiny 1MB L2 cache. Memory bandwidth is extremely low, and performance is slower than all but the most bottom-tier systems like RISC-V and the Raspberry Pi Zero.

## Key Findings

- **Critically low performance** across the board.
- **Worst multi-thread scaling (53%)** of all systems, indicating a severe architectural flaw.
- Slower than even a Raspberry Pi 3.
- The large amount of RAM cannot compensate for the CPU and memory controller bottlenecks.

## Best Use Case

- Basic file storage or cold backups.
- Repurposing as a very light, non-critical server.
- As a case study in poor CPU architecture.

## Verdict

The QNAP TS-251+ is a NAS with good software features, but its 11-year-old Celeron J1800 processor is severely outdated and flawed. Its inability to scale beyond a single core makes it frustratingly slow for any modern workload. Users should strongly consider upgrading to a newer NAS or even a Raspberry Pi 4, which offers significantly better performance.

---
[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)
