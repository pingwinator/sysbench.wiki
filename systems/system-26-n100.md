# System 26: Intel N100 Mini-ITX

[Back to Index](../Benchmark-Index)

## System Specifications

- **Board/Platform**: ASRock N100DC-ITX
- **Processor**: Intel N100 (Alder Lake-N, Q1 2023)
- **Architecture**: x86_64
- **Cores/Threads**: 4 cores / 4 threads (E-cores only)
- **Base Frequency**: 800 MHz
- **Max Turbo**: 3.40 GHz
- **Cache**: L2: 2 MiB, L3: 6 MiB
- **RAM**: 8 GB DDR4
- **OS**: Ubuntu 24.04.3 LTS

## Performance

### CPU

#### 64-bit Mode
- **Single-Thread**: 279.16 events/sec
- **Multi-Thread (4 threads)**: 926.65 events/sec
- **Scaling Efficiency**: 83% (3.32x speedup on 4 threads)

#### 32-bit Mode
- **Single-Thread**: 278.96 events/sec (-0.07% vs 64-bit)
- **Multi-Thread (4 threads)**: 903.09 events/sec (-2.5% vs 64-bit)
- **Scaling Efficiency**: 81% (3.24x speedup on 4 threads)

### Memory

#### 64-bit Mode
- **Write**: 7,278.77 MiB/s (7.11 GB/s)
- **Read**: 8,948.51 MiB/s (8.74 GB/s)
- **Read/Write Ratio**: 1.23x

#### 32-bit Mode
- **Write**: 7,339.96 MiB/s (7.17 GB/s) (+0.8% vs 64-bit)
- **Read**: 8,603.34 MiB/s (8.40 GB/s) (-3.9% vs 64-bit)
- **Read/Write Ratio**: 1.17x

## Analysis

### CPU Performance

The Intel N100 is part of Intel's Alder Lake-N series, launched in Q1 2023 as an ultra-low-power processor (6W TDP) for fanless mini PCs, thin clients, and NAS devices. It features 4 Gracemont E-cores (efficiency cores) with no P-cores, making it fundamentally different from traditional desktop processors.

At 279.16 evt/s single-threaded, the N100 delivers respectable performance for its power class. This is:
- **+12%** faster than Pentium N6005 (249.58 evt/s) - previous generation Jasper Lake
- **-9%** slower than Celeron 1007U (308.28 evt/s) - older Ivy Bridge U-series
- **Similar** to older dual-core mobile chips despite being E-cores only

The 4-thread performance of 926.65 evt/s with 83% scaling efficiency is excellent for a low-power chip. This demonstrates good multi-core optimization of the Gracemont microarchitecture.

### 32-bit Performance: Near-Zero Penalty

**This is the most remarkable finding**: The N100 shows almost no performance difference between 64-bit and 32-bit modes:
- **CPU**: Only -0.07% single-thread, -2.5% multi-thread
- **Memory Write**: Actually +0.8% faster in 32-bit (within margin of error)
- **Memory Read**: Only -3.9% slower in 32-bit

This is exceptional compared to other Intel processors:
- **Coffee Lake** (i7-8700T): -43% CPU, -27% memory write
- **Skylake** (i5-6500): -43% CPU, -30% memory write
- **Ivy Bridge** (i7-2635QM): -37% CPU, -20% memory write

The Gracemont E-cores appear to have been specifically optimized for 32-bit workloads, possibly for compatibility with legacy embedded applications and IoT devices where 32-bit code is still common.

### Memory Performance

DDR4 configuration delivers:
- **Write**: 7.1 GB/s - solid for entry-level DDR4
- **Read**: 8.7 GB/s - good read performance
- **Read/Write ratio**: 1.23x - lower than typical Intel systems (usually 2-3x)

The balanced read/write performance suggests an efficient memory controller tuned for consistent performance rather than peak bandwidth. This makes sense for a processor targeting NAS and storage applications where both read and write matter equally.

### Historical Context

The N100 represents Intel's answer to ARM-based mini PCs and fanless systems. Released in Q1 2023, it competes directly with:
- **Rockchip RK3588S**: ARM-based 8-core SoC
- **Raspberry Pi 4**: ARM Cortex-A72
- **Previous Intel Atom/Celeron**: Older x86 low-power chips

Key features:
- **6W TDP**: Enables completely fanless designs
- **Gracemont E-cores**: Same architecture as Alder Lake-P efficiency cores
- **PCIe 3.0 support**: Better I/O than ARM alternatives
- **x86-64 compatibility**: Full Windows and Linux support

The N100 has become extremely popular in the mini PC market (Beelink, GMKtec, Minisforum) and NAS market (QNAP, Asustor) due to its excellent performance-per-watt and fanless operation.

### Comparison with Similar Systems

#### vs Pentium N6005 (System 3, Jasper Lake)
- **CPU Single**: 279.16 vs 249.58 evt/s (+12% - newer Gracemont vs Tremont)
- **CPU Multi**: 926.65 vs 795.31 evt/s (+17% - better architecture)
- **Memory**: 8.7 GB/s read vs 6.1 GB/s read (+43% - improved memory controller)
- **32-bit penalty**: -0.07%/-2.5% vs -35%/-33% (massively better 32-bit support)

#### vs Celeron 1007U (System 5, Ivy Bridge 2013)
- **CPU Single**: 279.16 vs 308.28 evt/s (-9% - E-cores vs older full cores)
- **CPU Multi**: 926.65 vs 617.46 evt/s (+50% - 4 cores vs 2 cores)
- **TDP**: 6W vs 17W (65% lower power consumption!)

#### vs Celeron J4105 (System 19, Gemini Lake)
- **CPU Single**: 279.16 vs 220.62 evt/s (+27% - huge improvement)
- **CPU Multi**: 926.65 vs 719.89 evt/s (+29% - better cores and scaling)

**Conclusion**: The N100 is Intel's most efficient low-power x86 processor, offering desktop-class performance at 6W TDP with exceptional 32-bit compatibility.

## Key Findings

- **Exceptional 32-bit performance**: First Intel processor with near-zero 32-bit penalty (-0.07% CPU, +0.8% memory write)
- **Excellent scaling**: 83% efficiency on 4 E-cores shows Gracemont optimization
- **Best-in-class efficiency**: Delivers mid-range performance at 6W TDP
- **Balanced memory**: 1.23x read/write ratio suggests storage/NAS optimization
- **Modern architecture**: Gracemont E-cores from 2023, not outdated Atom cores

## Best Use Case

Perfect for:
- **Fanless mini PCs** - Silent home/office computers
- **NAS devices** - Low power, good I/O, full x86 compatibility
- **Thin clients** - Efficient VDI endpoints
- **Home servers** - 24/7 operation with minimal power consumption
- **Edge computing** - Small form factor, low heat, modern ISA support

The N100's exceptional 32-bit support makes it ideal for running legacy applications and containerized workloads where mixed 32/64-bit environments are common.

## Verdict

**Outstanding ultra-low-power processor** - The Intel N100 delivers 279 evt/s single-thread and 927 evt/s multi-thread performance while consuming only 6W TDP, making it the efficiency champion of this benchmark suite.

The **near-zero 32-bit penalty** (-0.07% CPU, +0.8% memory write) is a groundbreaking achievement, making the N100 the first modern Intel processor with true 32/64-bit parity. This suggests Intel specifically optimized Gracemont E-cores for embedded and IoT markets where 32-bit code remains prevalent.

Memory performance is balanced (1.23x read/write ratio) rather than read-optimized, indicating design focus on NAS and storage applications. The 83% scaling efficiency across 4 cores demonstrates excellent multi-threaded optimization.

For a 2023 entry-level processor, the N100 outperforms previous-generation Pentium/Celeron chips by 12-27% while using less power. It represents Intel's successful pivot to ARM-competitive efficiency in the mini PC and embedded markets.

**Performance tier**: Entry-level efficient (2023 flagship 6W → excellent for fanless/NAS)

**Best use case**: Fanless mini PCs, NAS devices, home servers, thin clients, any application prioritizing efficiency over peak performance.

[Back to Index](../Benchmark-Index)
