# System 25: Dell OptiPlex 7060 - Intel Core i7-8700T

[Back to Index](Benchmark-Index)

## System Specifications

- **Model**: Dell OptiPlex 7060 Micro
- **CPU**: Intel Core i7-8700T (Coffee Lake, Q2 2018)
- **Architecture**: x86_64
- **Cores/Threads**: 6 cores / 12 threads
- **Base Frequency**: 2.40 GHz
- **Max Turbo**: 4.00 GHz
- **Cache**: L3: 12 MiB
- **RAM**: 16 GB DDR4-2666 (dual-channel)
- **OS**: Ubuntu 24.04.3 LTS

## Performance

### CPU

#### 64-bit Mode
- **Single-Thread**: 308.33 events/sec
- **Multi-Thread (12 threads)**: 3,121.84 events/sec
- **Scaling Efficiency**: 84% (10.12x speedup on 12 threads)

#### 32-bit Mode
- **Single-Thread**: 175.70 events/sec (-43% vs 64-bit)
- **Multi-Thread (12 threads)**: 1,830.71 events/sec (-41% vs 64-bit)
- **Scaling Efficiency**: 87% (10.42x speedup on 12 threads)

### Memory

#### 64-bit Mode
- **Write**: 11,857.18 MiB/s (11.58 GB/s)
- **Read**: 27,619.73 MiB/s (26.97 GB/s)

#### 32-bit Mode
- **Write**: 8,608.23 MiB/s (8.41 GB/s) (-27% vs 64-bit)
- **Read**: 12,871.36 MiB/s (12.57 GB/s) (-53% vs 64-bit)

## Analysis

### CPU Performance
The i7-8700T is a power-efficient 35W TDP version of the Coffee Lake i7-8700, featuring 6 cores and 12 threads. At 308.33 evt/s single-threaded, it performs comparably to the older i7-2635QM (313.23 evt/s) but significantly below higher-clocked Coffee Lake chips. This is expected given the T-suffix designation indicating lower base/turbo frequencies (2.4/4.0 GHz vs 3.2/4.6 GHz on the i7-8700).

The 12-thread performance of 3,121.84 evt/s shows good scaling at 84% efficiency, demonstrating effective HyperThreading implementation. This puts it slightly ahead of the i5-8250U (2,951.56 evt/s) and i7-7700HQ (2,655.93 evt/s), but behind the more modern i5-13600 (18,113 evt/s with 20 threads).

The 32-bit penalty is moderate at -43%/-41%, typical for Coffee Lake processors. This is identical to the i3-8100T, i5-6500, and i5-8250U, showing consistent 32-bit handling across Intel's 8th generation.

### Memory Performance
DDR4-2666 dual-channel configuration delivers strong results:
- **Write**: 11.6 GB/s is excellent for DDR4-2666 (theoretical max ~42 GB/s dual-channel)
- **Read**: 27.6 GB/s is very strong, showing efficient memory controller
- **Read/Write ratio**: 2.33x - typical for Intel Coffee Lake with 12MB L3 cache

The 32-bit memory penalty is significant (-27% write, -53% read), consistent with other 8th-gen Intel processors (i5-8250U: -14% write, -58% read; i3-8100T: -14% write, -58% read). This shows Coffee Lake's optimization for 64-bit operation.

### Historical Context
Released in Q2 2018, the i7-8700T was Intel's answer to the need for powerful yet energy-efficient desktop processors. Key features:
- **35W TDP** - Half the power of the standard i7-8700 (65W)
- **6 cores / 12 threads** - First mainstream 6-core i7 (previous generations had 4 cores)
- **Coffee Lake Refresh** - 14nm++ process with improved clock speeds
- **Ideal for SFF PCs** - Perfect for Dell OptiPlex Micro, HP EliteDesk Mini, Lenovo ThinkCentre Tiny

The i7-8700T was popular in corporate environments for business workstations requiring quiet operation and low power consumption without sacrificing too much performance.

### Dell OptiPlex 7060 Micro
The OptiPlex 7060 Micro is Dell's flagship ultra-small form factor (1L chassis) business desktop. Notable features:
- **1L chassis** - 7.2" x 7.2" x 1.4" (182mm x 182mm x 36mm)
- **Tool-less access** - Easy maintenance and upgrades
- **Multiple display outputs** - DisplayPort, HDMI, VGA (model dependent)
- **Enterprise features** - vPro, TPM 2.0, secure boot
- **Mounting options** - VESA mount, under-desk bracket

This system represents a typical modern business workstation, balancing performance, size, and energy efficiency. The OptiPlex 7060 series was one of Dell's best-selling commercial desktops from 2018-2020.

## Comparison with Similar Systems

### vs i5-8250U (System 16, Mobile)
- **CPU Single**: 308.33 vs 436.43 evt/s (-29% - i7-8700T is slower due to lower TDP)
- **CPU Multi**: 3,121.84 vs 2,951.56 evt/s (+6% - i7-8700T wins with 6c/12t vs 4c/8t)
- **Memory**: 27.6 GB/s read vs 30.0 GB/s read (-8% - both DDR4, similar bandwidth)

### vs i7-7700HQ (System 24, MacBook Pro 2017)
- **CPU Single**: 308.33 vs 380.85 evt/s (-19% - 7700HQ has higher base clock)
- **CPU Multi**: 3,121.84 vs 2,655.93 evt/s (+18% - i7-8700T wins with 6 cores vs 4)
- **Memory**: 27.6 GB/s read vs 21.0 GB/s read (+31% - DDR4-2666 vs DDR4-2133)

### vs i3-8100T (System 6, Coffee Lake Budget)
- **CPU Single**: 308.33 vs 398.65 evt/s (-23% - i3-8100T has higher clock)
- **CPU Multi**: 3,121.84 vs 1,590.39 evt/s (+96% - double the cores!)
- **32-bit penalty**: Both show identical -43%/-43% CPU loss

**Conclusion**: The i7-8700T sacrifices single-thread performance for multi-thread capability and power efficiency. It excels in multi-threaded workloads while staying within 35W TDP, making it ideal for compact business desktops.

## Verdict

**Excellent power-efficient 6-core workstation CPU** - The i7-8700T delivers strong multi-threaded performance (3,122 evt/s) while maintaining 35W TDP, making it perfect for ultra-small form factor business desktops. Despite lower single-thread performance (308 evt/s) compared to higher-clocked variants, the 6-core design provides ample compute power for professional workloads.

Memory bandwidth is excellent at 27.6 GB/s read with DDR4-2666, placing this system in the upper tier of business workstations. The 84% scaling efficiency demonstrates good thread utilization across all 12 threads.

For a 2018 compact business desktop, this system remains highly relevant in 2025, offering significantly better multi-threaded performance than quad-core predecessors while consuming less power. The i7-8700T represents the sweet spot for small form factor workstations.

**Performance tier**: Mid-range business workstation (2018 flagship SFF → 2025 solid performer)

**Best use case**: Compact business workstations, multi-threaded productivity tasks, virtualization, quiet operation requirements.

[Back to Index](Benchmark-Index)
