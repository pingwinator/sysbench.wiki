# System 5: Intel Celeron 1007U

[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)

---

## Specifications

- **Board/Platform**: ASUS VM40B
- **Processor**: Intel Celeron 1007U (Ivy Bridge)
- **Architecture**: x86_64
- **Cores/Threads**: 2/2
- **Max Frequency**: 1500 MHz
- **L3 Cache**: 2 MB
- **RAM**: 8 GB
- **Memory Type**: DDR3-1600

## Performance

### CPU
- **Single-Thread**: 161.32 events/sec
- **Multi-Thread**: 290.40 events/sec
- **Scaling Efficiency**: 90%

### Memory
- **Write**: 3,145 MiB/s
- **Read**: 5,148 MiB/s
- **Read/Write Ratio**: 1.6x

## Analysis

- **CPU**: This 10-year-old Ivy Bridge processor (2012-2013) represents the low end of legacy x86_64 performance. Its single-threaded performance is notably poor, falling behind even the modern RISC-V CPU. However, its dual-core design shows excellent **90% scaling efficiency**, indicating a solid, if dated, architecture. It successfully runs modern containerized workloads, proving the longevity of the x86_64 instruction set.
- **Memory**: The system is limited by its old DDR3 memory and small 2MB L3 cache. Despite this, it delivers a balanced memory profile with a 1.6x read/write ratio and manages to be 1.8x faster in writes and 2.2x faster in reads than the much newer RISC-V platform, highlighting the maturity of Intel's memory controllers even a decade ago.

## Key Findings

- Represents a baseline for legacy x86_64 performance.
- Slower single-threaded performance than modern RISC-V.
- Excellent multi-thread scaling (90%) for a dual-core CPU.
- Old but balanced memory subsystem, outperforming the immature RISC-V memory controller.
- Successfully runs modern containerized workloads despite its age.

## Best Use Case

- Legacy hardware repurposing
- Very light server workloads
- E-waste reduction projects
- Testing backward compatibility of modern software.

## Verdict

The Celeron 1007U is a testament to the longevity of x86, still capable of running modern software a decade after its release. While its performance is at the bottom of the x86 pile and it is easily beaten by modern ARM and RISC-V CPUs, it serves as a valuable benchmark for the absolute minimum performance required for a usable container host.

---
[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)
