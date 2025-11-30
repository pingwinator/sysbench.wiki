# System 27: Firefly ITX-3588J

[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)

---

## Specifications

- **Board/Platform**: Firefly ITX-3588J HDMI
- **Processor**: Rockchip RK3588 (ARM Cortex-A76/A55)
- **Architecture**: ARM64
- **Cores/Threads**: 8/8 (4×A76+4×A55)
- **Max Frequency**: 2304 MHz (A76), 1800 MHz (A55)
- **L3 Cache**: 3 MB
- **RAM**: 16 GB
- **Memory Type**: LPDDR4X

## Performance

### CPU
- **Single-Thread**: 981.50 events/sec
- **Multi-Thread**: 5,268.72 events/sec
- **Scaling Efficiency**: 67%

### Memory
- **Write**: 11,605 MiB/s
- **Read**: 19,237 MiB/s
- **Read/Write Ratio**: 1.66x

### 32-bit Performance (ARMv7)
- **CPU Single-Thread**: 61.08 events/sec (-93.8%)
- **CPU Multi-Thread**: 363.12 events/sec (-93.1%)
- **Memory Write**: 3,108 MiB/s (-73.2%)
- **Memory Read**: 3,526 MiB/s (-81.7%)

## Analysis

- **CPU**: The Rockchip RK3588 delivers excellent ARM performance with its big.LITTLE architecture combining 4× Cortex-A76 performance cores and 4× Cortex-A55 efficiency cores. Single-threaded performance of 981.50 events/sec puts it on par with the RK3588S variant, demonstrating the strong capabilities of the A76 cores. Multi-thread scaling of 67% is typical for big.LITTLE designs, with the performance cores doing the majority of heavy lifting.

- **Memory**: LPDDR4X memory delivers strong performance with 11.6 GB/s write and 19.2 GB/s read speeds. The 1.66x read/write ratio shows good balance, though the modest 3MB L3 cache limits peak read performance compared to desktop systems. These numbers are nearly identical to the Orange Pi 5 (RK3588S), confirming consistent memory subsystem performance across the RK3588 family.

- **32-bit Impact**: Running in 32-bit ARMv7 mode shows catastrophic performance loss: 93.8% CPU degradation and 73-82% memory bandwidth loss. This demonstrates that the RK3588 is optimized exclusively for 64-bit workloads and should never be used in 32-bit mode.

## Key Findings

- Nearly identical performance to RK3588S-based systems (Orange Pi 5)
- Excellent single-threaded ARM performance competitive with budget x86 CPUs
- Good multi-core scaling (67%) for heterogeneous core architecture
- Strong memory bandwidth for an embedded platform
- 32-bit mode is completely impractical with 93%+ performance loss

## Best Use Case

- ARM-based development workstations
- Compact home servers and NAS systems
- Edge computing and AI inference
- Energy-efficient computing clusters
- Container and Kubernetes nodes
- Video encoding/transcoding with hardware acceleration

## Verdict

The Firefly ITX-3588J delivers flagship ARM SoC performance in a compact ITX form factor. Its RK3588 processor provides the same excellent performance as other RK3588-based boards, making it ideal for users who need the power of this chip in a more traditional motherboard layout. The strong single-threaded performance, good multi-core scaling, and robust memory bandwidth make it suitable for serious workloads while maintaining the power efficiency ARM is known for.

---
[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)
