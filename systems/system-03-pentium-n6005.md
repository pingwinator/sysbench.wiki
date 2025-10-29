# System 3: Intel Pentium Silver N6005

[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)

---

## Specifications

- **Board/Platform**: Dell Wyse 3000 Thin Client
- **Processor**: Intel Pentium Silver N6005
- **Architecture**: x86_64
- **Cores/Threads**: 4/4
- **Max Frequency**: 3300 MHz
- **L3 Cache**: 4 MB
- **RAM**: 16 GB
- **Memory Type**: DDR4-2933

## Performance

### CPU
- **Single-Thread**: 775.24 events/sec
- **Multi-Thread**: 3,077.02 events/sec
- **Scaling Efficiency**: 99%

### Memory
- **Write**: 11,611 MiB/s
- **Read**: 25,173 MiB/s
- **Read/Write Ratio**: 2.2x

## Analysis

- **CPU**: The Pentium N6005 is a budget performer that showcases the power of simple, homogeneous architectures. It achieves near-perfect **99% multi-thread scaling efficiency**, as all four of its cores are identical (no P/E separation). The event distribution is almost perfectly even (±9), indicating that work is spread uniformly across the cores. While its single-threaded performance is bested by modern ARM SoCs, its multi-threaded efficiency is a testament to its clean design.
- **Memory**: For a thin client platform, the memory performance is surprisingly fast. The dual-channel DDR4-2933 configuration allows it to beat the ARM-based RK3588S in both read and write throughput, demonstrating that conventional DDR4 can be more effective than LPDDR for raw speed. The 2.2x read/write ratio points to a balanced memory subsystem with moderate caching from its 4MB L3 cache.

## Key Findings

- **Perfect multi-thread scaling (99%)** due to its homogeneous quad-core design.
- Surprisingly fast memory performance for a thin client.
- Dual-channel DDR4 outperforms LPDDR4X in raw throughput.
- A great example of a simple, efficient, and balanced architecture.

## Best Use Case

- Thin clients and VDI workloads
- NAS and home servers
- Mini PCs and budget desktops
- Home labs requiring predictable, efficient multi-core performance.

## Verdict

The Intel Pentium N6005 is a standout budget processor that delivers excellent, predictable performance thanks to its simple and efficient design. Its perfect multi-thread scaling makes it an ideal choice for containerized workloads and other parallel tasks in a low-power environment.

---
[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)
