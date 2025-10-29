# Benchmark Summary & Key Findings

[Back to Index](Benchmark-Index)

This document provides a high-level summary of the benchmark results, including top-performing systems, key insights, and overall rankings.

## Executive Summary

The `pingwinator/sysbench:latest` Docker image was tested on **21 diverse systems** across **5 architectures**. The results reveal a vast performance landscape, with modern ARM processors like the **Apple M1** showing dominance in single-threaded tasks, while high-end x86 CPUs such as the **Intel Core i5-13600** lead in multi-threaded workloads.

Simpler, homogeneous architectures found in budget-friendly CPUs and RISC-V platforms demonstrate near-perfect multi-thread scaling efficiency (99%), whereas complex hybrid designs (P-cores + E-cores) trade some efficiency for higher absolute performance.

The benchmarks also highlight the critical impact of memory subsystems, with DDR5 providing a significant advantage and some platforms (like RISC-V) being severely bottlenecked by memory bandwidth. Emulation and virtualization layers like Apple's Rosetta 2 are remarkably efficient, while Microsoft's WSL2 shows significant performance degradation.

---

## Key Findings

- **Single-Thread Champion**: Apple M1 is the king of single-threaded performance with **4,046 events/sec**, outperforming the Intel i5-13600 by 2.46x.
- **Multi-Thread Champion**: The Intel i5-13600 dominates multi-threaded workloads with **18,113 events/sec**, leveraging its 20-core hybrid architecture. The Apple M1 is a close second at 17,651 evt/s with only 8 cores.
- **Best Scaling Efficiency**: Simpler, homogeneous architectures excel at multi-threading. The Intel Pentium N6005, Core i3-8100T, SiFive U74 (RISC-V), and Core i5-4590T all achieve near-perfect **99% scaling efficiency**.
- **ARM vs x86**: Modern ARM SoCs are highly competitive. The Apple M1 demonstrates ARM's dominance in performance-per-watt, while the Rockchip RK3588S and Raspberry Pi 5 outperform many budget x86 CPUs.
- **RISC-V Potential**: The SiFive U74 shows excellent architectural design with 99% scaling efficiency, but is held back by a critically slow memory subsystem (10-40x slower than competitors).
- **32-bit Performance**: There is a significant performance penalty when running in 32-bit mode on modern 64-bit CPUs.
    - **ARM64**: Catastrophic **94% CPU performance loss** in 32-bit mode.
    - **Intel x86**: 40-75% performance loss on modern CPUs.
    - **AMD Zen**: A standout achievement, the AMD Ryzen R1505G shows **0% performance loss** in 32-bit mode.
- **NAS & Mini PC Performance**:
    - The Synology DS220+ (Celeron J4025) is a strong performer for NAS workloads (642 evt/s).
    - Older NAS devices like the QNAP TS-251+ (Celeron J1800) are severely outdated and slow (153 evt/s, with 53% scaling efficiency).
    - The fanless Futro S740 (Celeron J4105) is the first system tested to show **0% 32-bit performance loss** for both CPU and memory, though its single-channel RAM is a bottleneck.
- **Virtualization & Emulation**:
    - **Rosetta 2**: Apple's x86_64 emulation is remarkably efficient, with only a **27% performance loss**.
    - **WSL2**: Shows catastrophic performance degradation for memory-intensive tasks (**-88% memory bandwidth**) and significant CPU overhead (**-50% CPU performance**). Not recommended for performance-critical work.
- **Performance Range**: An incredible **1,400x performance gap** exists between the fastest system (Apple M1: 4,046 evt/s) and the slowest (Raspberry Pi Zero W: 2.91 evt/s), showcasing the vast landscape of compute performance.

---

## Performance Rankings

### Top 5: Single-Threaded CPU Performance

| Rank | System | Processor | Events/sec | Relative Perf. |
|------|--------|-----------|------------|------------------|
| 1 | System 15 | Apple M1 | **4,046.19** | 246% |
| 2 | System 17 | Apple M1 Pro | **3,973.06** | 242% |
| 3 | System 1 | Intel Core i5-13600 | **1,641.95** | 100% |
| 4 | System 10 | Cortex-A76 (RPi 5) | 1,013.19 | 62% |
| 5 | System 2 | Rockchip RK3588S | 979.66 | 60% |

### Top 5: Multi-Threaded CPU Performance

| Rank | System | Processor | Events/sec |
|------|--------|-----------|------------|
| 1 | System 1 | Intel Core i5-13600 | **18,113.55** |
| 2 | System 15 | Apple M1 | **17,651.25** |
| 3 | System 2 | Rockchip RK3588S | **5,273.76** |
| 4 | System 10 | Cortex-A76 (RPi 5) | **3,957.99** |
| 5 | System 3 | Intel Pentium N6005 | **3,077.02** |

### Top 5: Memory Write Speed

| Rank | System | Processor | Write (MiB/s) |
|------|--------|-----------|---------------|
| 1 | System 1 | Intel Core i5-13600 | **18,617** |
| 2 | System 16 | Intel Core i5-8250U | **15,175** |
| 3 | System 3 | Intel Pentium N6005 | **11,611** |
| 4 | System 2 | Rockchip RK3588S | **11,463** |
| 5 | System 15 | Apple M1 (Container) | **9,277** |

### Top 5: Memory Read Speed

| Rank | System | Processor | Read (MiB/s) |
|------|--------|-----------|--------------|
| 1 | System 1 | Intel Core i5-13600 | **104,141** |
| 2 | System 16 | Intel Core i5-8250U | **29,964** |
| 3 | System 15 | Apple M1 (Container) | **29,623** |
| 4 | System 3 | Intel Pentium N6005 | **25,173** |
| 5 | System 6 | Intel Core i3-8100T | **25,138** |

---

## Quick Comparison Charts

### Single-Thread CPU Performance
```
Apple M1       ████████████████████████████████████████████████ 4,046 evt/s
Apple M1 Pro   ███████████████████████████████████████████████▌ 3,973 evt/s
i5-13600       ████████████████████ 1,642 evt/s
RPi 5 (A76)    ████████████▌        1,013 evt/s
RK3588S        ████████████         980 evt/s
```

### Multi-Thread CPU Performance
```
i5-13600       ████████████████████ 18,113 evt/s
M1 (Docker)    ████████████████████ 17,651 evt/s
RK3588S        ██████               5,274 evt/s
RPi 5 (A76)    ████                 3,958 evt/s
Pentium N6005  ████                 3,077 evt/s
```

### Memory Write Performance
```
i5-13600       ████████████████████ 18,617 MiB/s
i5-8250U       ████████████████▌    15,175 MiB/s
Pentium N6005  ████████████▌        11,611 MiB/s
RK3588S        ████████████▍        11,463 MiB/s
M1 (Container) ██████████            9,277 MiB/s
```

### Memory Read Performance
```
i5-13600       ████████████████████ 104,141 MiB/s
i5-8250U       ██████                29,964 MiB/s
M1 (Container) ██████                29,623 MiB/s
Pentium N6005  █████                 25,173 MiB/s
M1 (Docker)    ████                  19,804 MiB/s
```

---
[Back to Index](Benchmark-Index)
