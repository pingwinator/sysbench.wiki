# System 22: Fujitsu FUTRO S940

[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)

---

## Specifications

- **Board/Platform**: Fujitsu FUTRO S940 Thin Client
- **Processor**: Intel Pentium Silver J5005 (Gemini Lake)
- **Architecture**: x86_64
- **Cores/Threads**: 4/4
- **Max Frequency**: 2800 MHz
- **L2 Cache**: 4 MB
- **RAM**: 16 GB
- **Memory Type**: DDR4-2400

## Performance

### CPU
- **Single-Thread**: 613.56 events/sec
- **Multi-Thread**: 2,306.69 events/sec
- **Scaling Efficiency**: 94%

### Memory
- **Write**: 4,145.45 MiB/s (4.05 GB/s)

### I/O
- **Not tested**

## Analysis

- **CPU**: The Intel Pentium Silver J5005 is a low-power Gemini Lake processor designed for thin clients and compact systems. Single-threaded performance of 613 evt/s places it between the Celeron J4105 (551 evt/s) and Celeron J4025 (638 evt/s). Multi-threaded performance scales to 94% efficiency across 4 cores, which is excellent for a 10W TDP processor.

- **Memory**: DDR4-2400 memory delivers 4.05 GB/s write bandwidth, typical for this platform. The 16GB configuration is generous for a thin client, though dmidecode reports maximum capacity of 8GB - likely the system was upgraded with higher-density modules.

## Key Findings

- Excellent scaling efficiency (94%) for a low-power processor
- Single-threaded performance competitive with other Gemini Lake/Apollo Lake chips
- Well-suited for thin client workloads with low power consumption
- Remote testing via SSH demonstrates easy deployment and benchmarking

## Best Use Case

Ideal for VDI thin clients, digital signage, light office workloads, and remote desktop environments. The 10W TDP and fanless design make it perfect for quiet environments. The 4-core design provides enough headroom for multitasking while maintaining excellent power efficiency.

## Verdict

The Fujitsu FUTRO S940 with Pentium Silver J5005 delivers solid performance for its thin client category. With 94% scaling efficiency and performance comparable to other Gemini Lake processors, it's an excellent choice for energy-efficient computing scenarios. The generous 16GB RAM configuration makes it capable of handling modern web applications and virtualized desktop environments with ease.

---
[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)
