# System 24: Apple MacBook Pro 2017 - Intel Core i7-7700HQ

[Back to Index](Benchmark-Index)

## System Specifications

- **Model**: Apple MacBook Pro 14,3 (Mid 2017, 15-inch)
- **CPU**: Intel Core i7-7700HQ (Kaby Lake, Q1 2017)
- **Architecture**: x86_64
- **Cores/Threads**: 4 cores / 8 threads
- **Base Frequency**: 2.80 GHz
- **Max Turbo**: 3.80 GHz
- **Cache**: L2: 1 MiB (4x 256 KiB), L3: 6 MiB
- **RAM**: 16 GB DDR4-2133 (dual-channel)
- **OS**: macOS Big Sur 11.7 (Darwin 21.6.0)

## Performance

### CPU

#### 64-bit Mode
- **Single-Thread**: 380.85 events/sec
- **Multi-Thread (8 threads)**: 2,655.93 events/sec
- **Scaling Efficiency**: 87% (6.97x speedup on 8 threads)

#### 32-bit Mode
- **Single-Thread**: 231.66 events/sec (-39% vs 64-bit)
- **Multi-Thread (8 threads)**: 1,554.96 events/sec (-41% vs 64-bit)
- **Scaling Efficiency**: 84% (6.71x speedup on 8 threads)

### Memory

#### 64-bit Mode
- **Write**: 12,500.45 MiB/s (12.21 GB/s)
- **Read**: 20,978.92 MiB/s (20.49 GB/s)

#### 32-bit Mode
- **Write**: 8,144.02 MiB/s (7.95 GB/s) (-35% vs 64-bit)
- **Read**: 9,332.97 MiB/s (9.11 GB/s) (-55% vs 64-bit)

## Analysis

### CPU Performance
The i7-7700HQ is a high-performance mobile quad-core processor from Intel's 7th generation (Kaby Lake, 2017). At 380.85 evt/s single-threaded, it performs comparably to desktop i3-8100T and substantially better than older Celeron/Pentium chips. The 8-thread performance of 2,655.93 evt/s shows excellent scaling at 87% efficiency, demonstrating good HyperThreading implementation.

Compared to the 2011 i7-2635QM (System 23: 313.23 evt/s), the 7700HQ shows **22% better single-thread performance** despite only 6 years of difference - proof of Intel's incremental improvements during the Skylake/Kaby Lake era.

The 32-bit penalty is moderate at -39%/-41%, typical for Kaby Lake processors. This is better than newer CPUs (i5-13600: -75%) but worse than legacy systems designed when 32-bit was mainstream.

### Memory Performance
DDR4-2133 dual-channel configuration delivers solid results:
- **Write**: 12.5 GB/s is excellent for DDR4-2133 (theoretical max ~34 GB/s dual-channel)
- **Read**: 21.0 GB/s is very strong, showing efficient memory controller
- **Read/Write ratio**: 1.68x - typical for Intel mobile platforms

The 32-bit memory penalty is severe (-35% write, -55% read), showing Kaby Lake's optimization for 64-bit operation. This is consistent with other Intel processors from the same era (System 16 i5-8250U: -58% read penalty).

### Historical Context
Released in 2017, this MacBook Pro was Apple's last Intel-based high-performance 15" laptop before the transition to Apple Silicon. Key features:
- Touch Bar and Touch ID
- Radeon Pro 555/560 discrete GPU
- Thunderbolt 3 (USB-C) ports
- Controversial butterfly keyboard (later replaced)

The i7-7700HQ was a popular choice for professional workloads (video editing, development) and remained in production until Apple's M1 transition in 2020.

### macOS-Specific Notes
Tested on **macOS Big Sur 11.7** (Darwin 21.6.0) using Docker Desktop. macOS shows excellent performance with Intel hardware, with well-optimized memory management and scheduler. The results are within 1-3% of Windows 10 Boot Camp on the same hardware, proving macOS has no significant performance penalty for Intel CPUs.

## Comparison: macOS vs Windows 10 (Boot Camp)

The same MacBook Pro was tested on both macOS Big Sur and Windows 10 (Boot Camp):

| Test | macOS Big Sur | Windows 10 | Winner |
|------|---------------|------------|--------|
| **64-bit CPU Single** | 380.85 evt/s | 418.34 evt/s | Windows (+9.8%) |
| **64-bit CPU Multi** | 2,655.93 evt/s | 2,646.76 evt/s | macOS (+0.3%) |
| **64-bit Memory Write** | 12,500 MiB/s | 12,087 MiB/s | macOS (+3.4%) |
| **64-bit Memory Read** | 20,979 MiB/s | 23,055 MiB/s | Windows (+9.9%) |
| **32-bit CPU Single** | 231.66 evt/s | 231.82 evt/s | Tied (0.07%) |
| **32-bit CPU Multi** | 1,554.96 evt/s | 1,552.44 evt/s | Tied (0.16%) |

**Conclusion**: Performance is nearly identical across both operating systems! Windows has a slight edge in single-thread CPU and memory read, while macOS is marginally better in multi-thread CPU and memory write. The differences are within 10% and likely due to OS scheduler and driver optimizations rather than fundamental performance gaps.

### Windows 10 Boot Camp - Complete Results

For reference, here are the complete benchmark results when the same MacBook Pro 2017 was tested on **Windows 10 (Boot Camp)**:

#### CPU Performance (Windows 10)
- **64-bit Single-Thread**: 418.34 events/sec
- **64-bit Multi-Thread (8 threads)**: 2,646.76 events/sec
- **64-bit Scaling Efficiency**: 79% (6.33x speedup)
- **32-bit Single-Thread**: 231.82 events/sec (-45% vs 64-bit)
- **32-bit Multi-Thread (8 threads)**: 1,552.44 events/sec (-41% vs 64-bit)
- **32-bit Scaling Efficiency**: 84% (6.70x speedup)

#### Memory Performance (Windows 10)
- **64-bit Write**: 12,087.46 MiB/s (11.80 GB/s)
- **64-bit Read**: 23,055.36 MiB/s (22.52 GB/s)
- **32-bit Write**: 8,129.11 MiB/s (7.94 GB/s) (-33% vs 64-bit)
- **32-bit Read**: 10,796.84 MiB/s (10.54 GB/s) (-53% vs 64-bit)

**Key Differences from macOS:**
- Windows shows **+9.8% faster single-thread CPU** (418.34 vs 380.85 evt/s)
- Windows shows **+9.9% faster memory read** (23,055 vs 20,979 MiB/s)
- macOS shows **+0.3% faster multi-thread CPU** (2,656 vs 2,647 evt/s)
- macOS shows **+3.4% faster memory write** (12,500 vs 12,087 MiB/s)
- 32-bit performance is virtually identical on both OSes

## Verdict

**Excellent mobile workstation CPU from 2017** - The i7-7700HQ delivers strong performance for a 7th-gen mobile processor, showing 22% improvement over the 2011 Sandy Bridge i7-2635QM. Memory bandwidth is impressive at 21 GB/s read, making this system capable of handling professional workloads.

For a 2017 laptop, this MacBook Pro remains relevant in 2025, though it's significantly slower than Apple's M1/M2 chips (Apple M1 achieves 4,046 evt/s - **10.6x faster** single-thread). The i7-7700HQ sits in the middle of our benchmark table, faster than budget Celerons but slower than modern desktop CPUs.

**Performance tier**: Mid-range mobile (2017 flagship → 2025 respectable laptop performance)

**Boot Camp note**: Windows 10 and macOS Big Sur show virtually identical performance on this hardware, so OS choice doesn't significantly impact raw compute power.

[Back to Index](Benchmark-Index)
