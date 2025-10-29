# System 7: Raspberry Pi Zero W

[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)

---

## Specifications

- **Board/Platform**: Raspberry Pi Zero W
- **Processor**: Broadcom BCM2835
- **Architecture**: ARMv6
- **Cores/Threads**: 1/1
- **Max Frequency**: 1000 MHz
- **L1 Cache**: 16 KB
- **RAM**: 512 MB
- **Memory Type**: LPDDR2 (shared)

## Performance

### CPU
- **Single-Thread**: 2.91 events/sec

### Memory
- **Write**: 41.56 MiB/s
- **Read**: 52.34 MiB/s
- **Read/Write Ratio**: 1.3x

## Analysis

- **CPU**: The Raspberry Pi Zero W represents the absolute minimum performance for a usable, modern Linux system. Its single-core ARMv6 processor from 2011 is **564 times slower** than the i5-13600. The fact that it can run a modern Docker container and execute the benchmark at all is a testament to the backward compatibility and scalability of both Linux and Docker.
- **Memory**: Memory performance is extremely slow, bottlenecked by a narrow, single-channel LPDDR2 bus and the fact that the RAM is shared with the VideoCore IV GPU. With no L2 or L3 cache, the system relies entirely on its tiny 16KB L1 cache, resulting in memory speeds that are thousands of times slower than modern systems. The balanced 1.3x read/write ratio is characteristic of a simple architecture with minimal caching.

## Key Findings

- The slowest system tested by a massive margin.
- Successfully runs modern Docker containers, validating ARMv6 support.
- Performance is severely limited by its single-core CPU, shared LPDDR2 memory, and lack of cache.
- Establishes a baseline for ultra-low-power IoT and embedded device performance.

## Best Use Case

- IoT devices and sensor nodes
- Educational projects for learning electronics and programming
- Legacy ARMv6 software testing
- Any application where ultra-low power consumption and a tiny form factor are the absolute priorities.

## Verdict

The Raspberry Pi Zero W is in a class of its own. While its performance is negligible compared to any other system, its ability to run modern containerized benchmarks is a powerful statement about software scalability. It is a crucial platform for the IoT world and serves as a reminder of the extreme low end of the performance spectrum.

---
[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)
