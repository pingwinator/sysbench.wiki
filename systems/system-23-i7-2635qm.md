# System 23: Apple Mac mini Server 2011 - Intel Core i7-2635QM

[Back to Index](Benchmark-Index)

## System Specifications

- **Model**: Apple Mac mini Server (Mid 2011)
- **CPU**: Intel Core i7-2635QM (Sandy Bridge, Q2 2011)
- **Architecture**: x86_64
- **Cores/Threads**: 4 cores / 8 threads
- **Base Frequency**: 2.00 GHz
- **Max Turbo**: 2.90 GHz
- **Cache**: L2: 1 MiB (4x 256 KiB), L3: 6 MiB
- **RAM**: 8 GB DDR3-1600 (2x 4GB)
- **OS**: Ubuntu 24.04.3 LTS

## Performance

### CPU

#### 64-bit Mode
- **Single-Thread**: 313.23 events/sec
- **Multi-Thread (8 threads)**: 1,832.44 events/sec
- **Scaling Efficiency**: 73% (5.85x speedup on 8 threads)

#### 32-bit Mode
- **Single-Thread**: 206.14 events/sec (-34% vs 64-bit)
- **Multi-Thread (8 threads)**: 1,147.22 events/sec (-37% vs 64-bit)
- **Scaling Efficiency**: 69% (5.57x speedup on 8 threads)

### Memory

#### 64-bit Mode
- **Write**: 12,417.71 MiB/s (12.13 GB/s)
- **Read**: 22,717.40 MiB/s (22.19 GB/s)

#### 32-bit Mode
- **Write**: 8,090.39 MiB/s (7.90 GB/s) (-35% vs 64-bit)
- **Read**: 10,937.99 MiB/s (10.68 GB/s) (-52% vs 64-bit)

## Analysis

### CPU Performance
The i7-2635QM is a mobile quad-core processor from 2011, part of Intel's Sandy Bridge generation. At 313.23 evt/s single-threaded, it performs significantly better than older Atom/Celeron processors but below modern CPUs. The 8-thread performance of 1,832.44 evt/s shows decent scaling at 73% efficiency, though HyperThreading doesn't provide the full 2x boost.

The 32-bit penalty is substantial at -34%/-37%, typical for older Intel processors without optimizations for legacy modes.

### Memory Performance
DDR3-1600 dual-channel configuration delivers excellent results:
- **Write**: 12.4 GB/s is exceptional for DDR3-1600 (theoretical max ~25 GB/s)
- **Read**: 22.7 GB/s is near the theoretical maximum
- **Read/Write ratio**: 1.83x - typical for Intel's memory controller

The 32-bit memory penalty is severe (-35% write, -52% read), showing Sandy Bridge's strong preference for 64-bit operation.

### Historical Context
Released in 2011, this was Apple's server-oriented Mac mini with:
- Dual hard drives (no optical drive)
- Server-grade i7 processor (vs i5 in consumer models)
- Up to 16GB RAM support
- Popular for home servers and Xcode build machines

The i7-2635QM was designed for laptops but Apple used it in the Mac mini for better thermals in the compact chassis. At 45W TDP, it was power-efficient while delivering strong performance for its era.

## Verdict

**Good vintage server CPU for 2011 hardware** - The i7-2635QM in this Mac mini delivers respectable performance 14 years after release. While it can't compete with modern processors, it shows why these Mac minis remained popular for development and server tasks throughout the 2010s. The excellent memory bandwidth (22.7 GB/s read) is a standout feature, approaching theoretical DDR3 limits.

For collectors and retro computing enthusiasts, this represents peak 2011 small-form-factor server design. Running modern Ubuntu 24.04 shows the longevity of Sandy Bridge architecture.

**Performance tier**: Mid-range vintage (2011 flagship mobile → 2025 low-end desktop equivalent)

[Back to Index](Benchmark-Index)
