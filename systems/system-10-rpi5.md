# System 10: Raspberry Pi 5 Model B

[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)

---

## Specifications

- **Board/Platform**: Raspberry Pi 5 Model B
- **Processor**: Broadcom BCM2712 (Cortex-A76)
- **Architecture**: ARM64
- **Cores/Threads**: 4/4
- **Max Frequency**: 2400 MHz
- **L2 Cache**: 2 MB
- **RAM**: 8 GB
- **Memory Type**: LPDDR4X

## Performance

### CPU
- **Single-Thread**: 1,013.19 events/sec
- **Multi-Thread**: 3,957.99 events/sec
- **Scaling Efficiency**: 98%

### Memory
- **Write**: 8,351 MiB/s
- **Read**: 15,609 MiB/s
- **Read/Write Ratio**: 1.9x

## Analysis

- **CPU**: The Raspberry Pi 5 is a powerhouse, representing a massive leap in performance for the Raspberry Pi family. Its quad-core Cortex-A76 processor delivers single-threaded performance that is **76% faster than the Pi 4** and competitive with the 8-core Rockchip RK3588S. It achieves near-perfect **98% multi-thread scaling efficiency**, showcasing the raw power and excellent design of its homogeneous core layout.
- **Memory**: The move to LPDDR4X RAM provides a significant boost, with **1.3x faster writes and 2.2x faster reads** compared to the Pi 4. The larger 2MB L2 cache also contributes to this improvement. The 1.9x read/write ratio indicates a more aggressive caching strategy than its predecessor, balancing raw performance with efficiency.

## Key Findings

- A major performance upgrade over all previous Raspberry Pi models.
- Near-perfect multi-thread scaling (98%).
- Single-threaded performance is competitive with more expensive, higher core-count ARM SoCs.
- Significant memory performance gains from LPDDR4X and a larger L2 cache.
- The fastest single-board computer in the Raspberry Pi family.

## Best Use Case

- Home servers and NAS for demanding workloads.
- Kubernetes nodes for building powerful ARM clusters.
- ARM64 development and CI/CD runners.
- AI/ML edge computing.
- A legitimate desktop replacement for many users.

## Verdict

The Raspberry Pi 5 is a game-changer, delivering performance that is competitive with low-end x86 systems in a tiny, affordable package. Its exceptional CPU scaling and strong memory performance make it suitable for a wide range of medium-to-heavy server workloads, solidifying its position as the king of single-board computers.

---
[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)
