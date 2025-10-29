# System 2: Rockchip RK3588S

[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)

---

## Specifications

- **Board/Platform**: Orange Pi 5
- **Processor**: Rockchip RK3588S
- **Architecture**: ARM64
- **Cores/Threads**: 8 (4×A76+4×A55)
- **Max Frequency**: 2400 MHz
- **L3 Cache**: 3 MB
- **RAM**: 16 GB
- **Memory Type**: LPDDR4X

## Performance

### CPU
- **Single-Thread**: 979.66 events/sec
- **Multi-Thread**: 5,273.76 events/sec
- **Scaling Efficiency**: 67%

### Memory
- **Write**: 11,463 MiB/s
- **Read**: 19,457 MiB/s
- **Read/Write Ratio**: 1.7x

## Analysis

- **CPU**: The Rockchip RK3588S proves that ARM is highly competitive in server workloads, outperforming budget x86 CPUs in single-threaded tasks. Its big.LITTLE architecture (4x Cortex-A76 performance cores + 4x Cortex-A55 efficiency cores) results in good, but not perfect, multi-thread scaling (67%). The huge standard deviation in event distribution (±2,972) clearly shows the performance difference between the A76 and A55 cores, with the former doing the vast majority of the work.
- **Memory**: Memory performance is strong for a Single-Board Computer (SBC), with write speeds that are competitive with budget desktop systems. The LPDDR4X memory is optimized for power efficiency, which results in a balanced, if not chart-topping, read/write profile (1.7x ratio). The smaller 3MB L3 cache limits its ability to achieve the high read speeds seen in desktop CPUs.

## Key Findings

- Excellent overall performance that is competitive with modern budget x86_64 systems.
- big.LITTLE architecture provides a good balance of power and efficiency.
- Multi-thread scaling is good (67%) but not perfect due to core heterogeneity.
- LPDDR4X memory offers a balanced read/write profile.

## Best Use Case

- ARM servers
- Energy-efficient computing clusters
- Embedded systems
- Home automation and NAS setups
- Android development and testing

## Verdict

The Rockchip RK3588S is a powerful and efficient ARM SoC that punches well above its weight class. It offers excellent performance for its price and power budget, making it a fantastic choice for a wide range of ARM-based server and embedded applications.

---
[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)
