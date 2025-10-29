# 32-bit vs. 64-bit Performance Analysis

[Back to Index](Benchmark-Index) | [Summary](SUMMARY)

This document provides a detailed analysis of the performance impact of running 32-bit containers on 64-bit host systems.

---

## Test Methodology

- **32-bit validation**: Confirmed with `getconf LONG_BIT` returning 32.
- **Library verification**: Checked linked libraries (i386-linux-gnu for x86, armhf for ARM).
- **Platforms tested**:
  - `linux/386` (32-bit x86) on Intel/AMD 64-bit systems.
  - `linux/arm/v7` (32-bit ARM) on ARM64 systems.

### Test Commands

```bash
# Single-threaded 32-bit CPU test
docker run --rm --platform linux/386 pingwinator/sysbench:latest

# Multi-threaded 32-bit CPU test
docker run --rm --platform linux/386 --entrypoint /usr/bin/sysbench \
  pingwinator/sysbench:latest cpu --threads=4 --cpu-max-prime=20000 run

# 32-bit memory write test
docker run --rm --platform linux/386 --entrypoint /usr/bin/sysbench \
  pingwinator/sysbench:latest memory --threads=4 --memory-total-size=20G run

# Verify 32-bit mode
docker run --rm --platform linux/386 --entrypoint /bin/bash \
  pingwinator/sysbench:latest -c 'getconf LONG_BIT'
```

---

## CPU Performance: 64-bit vs 32-bit Comparison

| System | Processor | Mode | Single-Thread | Multi-Thread | MT Speedup | Performance Loss |
|--------|-----------|------|---------------|--------------|------------|-----------------|
| System 1 | i5-13600 | **64-bit** | **1,641.95** | **18,113.55** | 11.0x | - |
| System 1 | i5-13600 | **32-bit** | 409.28 | 5,723.67 | 14.0x | **-75% / -68%** |
| System 2 | RK3588S | **64-bit** | **979.66** | **5,273.76** | 5.4x | - |
| System 2 | RK3588S | **32-bit** | 58.92 | 362.49 | 6.2x | **-94% / -93%** |
| System 3 | Pentium N6005 | **64-bit** | **775.24** | **3,077.02** | 4.0x | - |
| System 3 | Pentium N6005 | **32-bit** | 268.34 | 1,064.23 | 4.0x | **-65% / -65%** |
| System 6 | i3-8100T | **64-bit** | **398.65** | **1,590.39** | 4.0x | - |
| System 6 | i3-8100T | **32-bit** | 227.06 | 908.70 | 4.0x | **-43% / -43%** |
| System 5 | Celeron 1007U | **64-bit** | **161.32** | **290.40** | 1.8x | - |
| System 5 | Celeron 1007U | **32-bit** | 108.98 | 193.44 | 1.8x | **-32% / -33%** |
| System 10 | RPi 5 (A76) | **64-bit** | **1,013.19** | **3,957.99** | 3.9x | - |
| System 10 | RPi 5 (A76) | **32-bit** | 63.32 | 246.96 | 3.9x | **-94% / -94%** |
| System 11 | Ryzen R1505G | **64-bit** | **192.97** | **685.37** | 3.6x | - |
| System 11 | Ryzen R1505G | **32-bit** | 192.94 | 685.69 | 3.6x | **0% / 0%** |
| System 12 | Celeron J4025 | **64-bit** | **642.11** | **1,230.64** | 1.9x | - |
| System 12 | Celeron J4025 | **32-bit** | 238.93 | 461.86 | 1.9x | **-63% / -62%** |

---

## Memory Performance: 64-bit vs 32-bit Comparison

| System | Processor | Mode | Write (MiB/s) | Read (MiB/s) | R/W Ratio | Performance Loss |
|--------|-----------|------|---------------|--------------|-----------|-----------------|
| System 1 | i5-13600 | **64-bit** | **18,617** | **104,141** | 5.6x | - |
| System 1 | i5-13600 | **32-bit** | 16,001 | 41,990 | 2.6x | **-14% / -60%** |
| System 2 | RK3588S | **64-bit** | **11,463** | **19,457** | 1.7x | - |
| System 2 | RK3588S | **32-bit** | 3,532 | 4,006 | 1.1x | **-69% / -79%** |
| System 3 | Pentium N6005 | **64-bit** | **11,611** | **25,173** | 2.2x | - |
| System 3 | Pentium N6005 | **32-bit** | 7,524 | 9,661 | 1.3x | **-35% / -62%** |
| System 6 | i3-8100T | **64-bit** | **7,824** | **25,138** | 3.2x | - |
| System 6 | i3-8100T | **32-bit** | 6,697 | 10,436 | 1.6x | **-14% / -58%** |
| System 5 | Celeron 1007U | **64-bit** | **3,145** | **5,148** | 1.6x | - |
| System 5 | Celeron 1007U | **32-bit** | 1,768 | 2,152 | 1.2x | **-44% / -58%** |
| System 10 | RPi 5 (A76) | **64-bit** | **8,351** | **15,609** | 1.9x | - |
| System 10 | RPi 5 (A76) | **32-bit** | 1,535 | 1,653 | 1.1x | **-82% / -89%** |
| System 11 | Ryzen R1505G | **64-bit** | **4,249** | **7,140** | 1.7x | - |
| System 11 | Ryzen R1505G | **32-bit** | 4,313 | 7,168 | 1.7x | **+1% / 0%** |
| System 12 | Celeron J4025 | **64-bit** | **5,939** | **9,188** | 1.5x | - |
| System 12 | Celeron J4025 | **32-bit** | 2,950 | 3,821 | 1.3x | **-50% / -58%** |

---

## Performance Impact Analysis

### CPU Performance Loss (64-bit → 32-bit)
```
RK3588S (ARM)  ████████████████████▌ -94% single / -93% multi 🔥
RPi 5 (ARM)    ████████████████████▌ -94% single / -94% multi 🔥
i5-13600       ████████████████████ -75% single / -68% multi
Pentium N6005  ████████████████▌    -65% single / -65% multi
Celeron J4025  ████████████████▌    -63% single / -62% multi
i3-8100T       ███████████          -43% single / -43% multi
Celeron 1007U  ████████             -32% single / -33% multi
Ryzen R1505G   ░                    0% single / 0% multi ⭐
```

### Memory Read Performance Loss (64-bit → 32-bit)
```
RPi 5 (ARM)    ███████████████████████████ -89% read 🔥🔥
RK3588S (ARM)  ████████████████████████▌ -79% read 🔥
Pentium N6005  ████████████████████▌    -62% read
i5-13600       ████████████████████████ -60% read
Celeron J4025  ███████████████████      -58% read
i3-8100T       ███████████████████      -58% read
Celeron 1007U  ███████████████████      -58% read
Ryzen R1505G   ░                        0% read ⭐
```

---

## Key Findings & Recommendations

### 1. ARM 32-bit is Catastrophically Slow
- **Raspberry Pi 5 (Cortex-A76)** and **Orange Pi 5 (RK3588S)** both suffer a **~94% CPU performance loss** and up to **89% memory read loss**.
- This makes ARMv7 (32-bit) mode essentially unusable on modern ARM64 SoCs, which are heavily optimized for the 64-bit instruction set.

### 2. Modern x86 CPUs Lose More in 32-bit Mode
- **i5-13600** (2023): -75% CPU loss.
- **Pentium N6005** (2021): -65% CPU loss.
- **i3-8100T** (2018): -43% CPU loss.
- **Celeron 1007U** (2012): -32% CPU loss.
- **Conclusion**: Newer Intel CPUs lose more performance in 32-bit mode because they rely on 64-bit specific extensions (like AVX2) and have architectures (hybrid cores, more registers) optimized for 64-bit operation.

### 3. AMD Ryzen Shows ZERO Performance Loss
- The **AMD Ryzen R1505G** (Zen+, 2019) is the only processor tested that shows **0% CPU and memory performance loss** in 32-bit mode.
- **Verdict**: This makes AMD's Zen-based embedded processors the ideal choice for running legacy 32-bit applications at full speed without any performance compromise.

### 4. Legacy CPUs Handle 32-bit Better
- The **Celeron 1007U** (Ivy Bridge, 2012) shows the second-smallest performance loss (-32%) because it was designed when 32-bit was still a mainstream operating mode.

### Practical Recommendations

- **❌ AVOID 32-bit on**:
  - Modern ARM64 systems (RPi 5, Orange Pi 5).
  - High-performance, modern Intel CPUs (i5-13600).

- **✅ PERFECT for 32-bit**:
  - **AMD Ryzen Embedded (R1505G)** is the undisputed champion for 32-bit compatibility, offering identical performance to 64-bit.

- **✅ ACCEPTABLE for 32-bit**:
  - Legacy Intel hardware (Celeron 1007U).
  - Budget x86 systems where performance is not critical.

---
[Back to Index](Benchmark-Index) | [Summary](SUMMARY)
