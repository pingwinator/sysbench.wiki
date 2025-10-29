# System 8: Raspberry Pi 4 Model B

[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)

---

## Specifications

- **Board/Platform**: Raspberry Pi 4 Model B
- **Processor**: Broadcom BCM2711 (Cortex-A72)
- **Architecture**: ARM64
- **Cores/Threads**: 4/4
- **Max Frequency**: 1500 MHz
- **L2 Cache**: 1 MB
- **RAM**: 4 GB
- **Memory Type**: LPDDR4

## Performance

### CPU
- **Single-Thread**: 575.31 events/sec
- **Multi-Thread**: 2,078.67 events/sec
- **Scaling Efficiency**: 90%

### Memory
- **Write**: 6,313 MiB/s
- **Read**: 7,177 MiB/s
- **Read/Write Ratio**: 1.1x

## Analysis

- **CPU**: The Raspberry Pi 4 delivers solid mid-range ARM64 performance. Its quad-core Cortex-A72 processor provides a significant uplift over older Pi models and achieves **excellent 90% multi-thread scaling efficiency** thanks to its homogeneous design. The performance is more than adequate for light-to-medium server workloads.
- **Memory**: The Pi 4's memory subsystem is the **best balanced of all systems tested**, with a near-perfect 1.1x read/write ratio. This indicates a simple, highly efficient memory controller design. While its absolute throughput is mid-range, its balance and predictability are top-tier. The upgrade to LPDDR4 was a significant improvement over the LPDDR2 used in the Pi 3.

## Key Findings

- **The most balanced memory subsystem tested (1.1x R/W ratio)**.
- Excellent multi-thread scaling (90%) on its quad-core Cortex-A72 CPU.
- A capable ARM64 platform for light-to-medium server workloads.
- Successfully ran benchmarks using the Podman container runtime.

## Best Use Case

- Home servers and NAS
- Kubernetes or Docker Swarm edge nodes
- ARM64 development and learning platform
- A wide variety of hobbyist and educational projects.

## Verdict

The Raspberry Pi 4 Model B remains a highly capable and versatile single-board computer. Its excellent multi-thread scaling and exceptionally balanced memory system make it a reliable and predictable performer for a wide range of server and development tasks. It represents a sweet spot of performance, price, and community support.

---
[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)
