# System 9: Raspberry Pi 3 Model B

[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)

---

## Specifications

- **Board/Platform**: Raspberry Pi 3 Model B
- **Processor**: Broadcom BCM2837 (Cortex-A53)
- **Architecture**: ARM64
- **Cores/Threads**: 4/4
- **Max Frequency**: 1200 MHz
- **L2 Cache**: 512 KB
- **RAM**: 1 GB
- **Memory Type**: LPDDR2

## Performance

### CPU
- **Single-Thread**: 234.15 events/sec
- **Multi-Thread**: 808.37 events/sec
- **Scaling Efficiency**: 86%

### Memory
- **Write**: 3,354 MiB/s
- **Read**: 4,026 MiB/s
- **Read/Write Ratio**: 1.2x

## Analysis

- **CPU**: The Raspberry Pi 3 was one of the first widely accessible 64-bit ARM single-board computers. Its quad-core Cortex-A53 processor (a 2012 design) is focused on efficiency over raw performance. It still achieves a very respectable **86% multi-thread scaling efficiency**, demonstrating the maturity of ARM's quad-core design even in older products.
- **Memory**: Despite being held back by old LPDDR2 memory technology, the Pi 3's memory performance is surprisingly decent, matching the 10-year-old Celeron 1007U. Its memory subsystem is the second-best balanced of all systems tested, with an excellent **1.2x read/write ratio**.

## Key Findings

- An excellent, budget-friendly entry into 64-bit ARM computing.
- Good multi-thread scaling (86%) from its efficiency-focused Cortex-A53 cores.
- Second-best memory balance (1.2x R/W ratio) of all systems tested.
- Remains a viable platform for basic containerized workloads.

## Best Use Case

- Budget home servers and lightweight NAS.
- Learning ARM64 development.
- Retro gaming and media centers.
- Educational projects.

## Verdict

The Raspberry Pi 3 Model B is a classic for a reason. While it has been surpassed by newer models, it remains a capable and affordable platform for learning and for running basic server workloads. Its strong scaling and balanced memory make it a reliable choice for less demanding tasks.

---
[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)
