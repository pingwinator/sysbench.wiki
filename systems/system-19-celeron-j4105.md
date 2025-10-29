# System 19: Intel Celeron J4105

[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)

---

## Specifications

- **Board/Platform**: Fustro S740
- **Processor**: Intel Celeron J4105 (Gemini Lake)
- **Architecture**: x86_64
- **Cores/Threads**: 4/4
- **Max Frequency**: 2500 MHz
- **L2 Cache**: 4 MB
- **RAM**: 8 GB
- **Memory Type**: DDR4-2400

## Performance

### CPU
- **Single-Thread**: 213.51 events/sec
- **Multi-Thread**: 822.24 events/sec
- **Scaling Efficiency**: 96%
- **32-bit Performance Loss**: 0%

### Memory
- **Write**: 1,568 MiB/s
- **Read**: 1,796 MiB/s
- **Read/Write Ratio**: 1.1x
- **32-bit Performance Loss**: 0%

## Analysis

- **CPU**: The Celeron J4105 (Gemini Lake, 2017) is a unique processor. While its single-threaded performance is modest, its quad-core design has **exceptional 96% scaling efficiency**. Its most remarkable trait is being the first system tested to show **zero 32-bit performance penalty** for both CPU and memory, a feat only matched by the AMD Ryzen R1505G.
- **Memory**: The memory subsystem is this platform's Achilles' heel. The Futro S740's fanless design limits it to a **single SO-DIMM slot**, creating a single-channel bottleneck that severely restricts memory bandwidth to just 8% of its theoretical maximum. Despite this, the memory controller is perfectly balanced (1.1x R/W ratio) and shows no 32-bit performance loss.

## Key Findings

- **First system tested with 0% 32-bit performance penalty** for both CPU and memory.
- Exceptional quad-core scaling efficiency (96%).
- Perfectly balanced memory subsystem (1.1x R/W ratio).
- **Severely bottlenecked by single-channel RAM**, limiting memory bandwidth to just 1.5-1.8 GB/s.

## Best Use Case

- Fanless mini PCs and silent home servers.
- Low-power workstations.
- Workloads that require both 32-bit and 64-bit compatibility without a performance trade-off.
- Docker host for CPU-bound, not memory-bound, containers.

## Verdict

The Celeron J4105 is a fascinating chip. Its perfect 32-bit performance and excellent scaling make it architecturally impressive. However, the hardware implementation in the Futro S740, with its single-channel memory, creates a major bottleneck that prevents the CPU from reaching its full potential. It's an excellent choice for silent, low-power applications where peak memory bandwidth is not a priority.

---
[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)
