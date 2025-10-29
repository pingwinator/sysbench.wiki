# System 4: SiFive U74-MC

[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)

---

## Specifications

- **Board/Platform**: VisionFive 2
- **Processor**: SiFive U74-MC (JH7110)
- **Architecture**: RISC-V
- **Cores**: 4
- **Max Frequency**: 1500 MHz
- **L2 Cache**: 2 MB
- **RAM**: 8 GB
- **Memory Type**: LPDDR4

## Performance

### CPU
- **Single-Thread**: 198.82 events/sec
- **Multi-Thread**: 789.96 events/sec
- **Scaling Efficiency**: 99%

### Memory
- **Write**: 1,761 MiB/s
- **Read**: 2,385 MiB/s
- **Read/Write Ratio**: 1.4x

## Analysis

- **CPU**: The SiFive U74 demonstrates the architectural purity of RISC-V. Like the Pentium N6005, it achieves a near-perfect **99% multi-thread scaling efficiency** due to its clean, symmetrical quad-core design. The event distribution is exceptionally even (±15). While its absolute performance is low—beating only legacy x86 CPUs—its scaling proves the design is sound. It even manages to outperform the 10-year-old Celeron 1007U, showing that this emerging architecture is already competitive with older x86 designs.
- **Memory**: The memory subsystem is the critical weakness of this platform. With write speeds of only 1.7 GB/s, it is **10-40 times slower** than other modern systems. The test failed to even complete within the 10-second time limit. This bottleneck is likely caused by a combination of an immature memory controller in the JH7110 SoC and a single-channel LPDDR4 configuration. The balanced 1.4x read/write ratio indicates a simple architecture without aggressive caching.

## Key Findings

- **Perfect multi-thread scaling (99%)**, proving a clean and symmetrical core design.
- Outperforms a 10-year-old x86_64 processor (Celeron 1007U) in CPU tasks.
- **Critically slow memory performance** is the primary bottleneck of the platform.
- An excellent showcase of RISC-V's architectural potential, despite current hardware limitations.

## Best Use Case

- RISC-V software development and porting
- Technology experimentation and research
- Educational purposes for learning computer architecture.

## Verdict

The VisionFive 2 with its SiFive U74-MC processor is a glimpse into the future of RISC-V. While its absolute performance is held back by a severely underperforming memory subsystem, its perfect CPU scaling demonstrates the elegance and potential of the architecture. It is an essential tool for developers and researchers in the RISC-V ecosystem.

---
[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)
