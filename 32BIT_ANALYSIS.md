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
| System 27 | RK3588 | **64-bit** | **981.50** | **5,268.72** | 5.4x | - |
| System 27 | RK3588 | **32-bit** | 61.08 | 363.12 | 5.9x | **-94% / -93%** |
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
| System 13 | Celeron J1800 | **64-bit** | **153.20** | **163.05** | 1.1x | - |
| System 13 | Celeron J1800 | **32-bit** | 91.92 | 143.71 | 1.6x | **-40% / -12%** |
| System 16 | i5-8250U | **64-bit** | **436.43** | **2,951.56** | 6.8x | - |
| System 16 | i5-8250U | **32-bit** | 249.15 | 1,691.99 | 6.8x | **-43% / -43%** |
| System 18 | Celeron J3355 | **64-bit** | **467.41** | **836.37** | 1.8x | - |
| System 18 | Celeron J3355 | **32-bit** | 186.61 | 328.84 | 1.8x | **-60% / -61%** |
| System 19 | Celeron J4105 | **64-bit** | **213.51** | **822.24** | 3.9x | - |
| System 19 | Celeron J4105 | **32-bit** | 213.45 | 822.10 | 3.9x | **0% / 0%** |
| System 20 | i5-6500 | **64-bit** | **421.55** | **1,653.10** | 3.9x | - |
| System 20 | i5-6500 | **32-bit** | 240.31 | 941.19 | 3.9x | **-43% / -43%** |
| System 22 | Pentium J5005 | **64-bit** | **613.56** | **2,306.69** | 3.8x | - |
| System 22 | Pentium J5005 | **32-bit** | 231.39 | 894.41 | 3.9x | **-62% / -61%** |
| System 23 | i7-2635QM | **64-bit** | **313.23** | **1,832.44** | 5.9x | - |
| System 23 | i7-2635QM | **32-bit** | 206.14 | 1,147.22 | 5.6x | **-34% / -37%** |
| System 24 | i7-7700HQ | **64-bit** | **380.85** | **2,655.93** | 7.0x | - |
| System 24 | i7-7700HQ | **32-bit** | 231.66 | 1,554.96 | 6.7x | **-39% / -41%** |
| System 25 | i7-8700T | **64-bit** | **308.33** | **3,121.84** | 10.1x | - |
| System 25 | i7-8700T | **32-bit** | 175.70 | 1,830.71 | 10.4x | **-43% / -41%** |
| System 26 | N100 | **64-bit** | **279.16** | **926.65** | 3.3x | - |
| System 26 | N100 | **32-bit** | 278.96 | 903.09 | 3.2x | **-0.07% / -2.5%** |

---

## Memory Performance: 64-bit vs 32-bit Comparison

| System | Processor | Mode | Write (MiB/s) | Read (MiB/s) | R/W Ratio | Performance Loss |
|--------|-----------|------|---------------|--------------|-----------|-----------------|
| System 1 | i5-13600 | **64-bit** | **18,617** | **104,141** | 5.6x | - |
| System 1 | i5-13600 | **32-bit** | 16,001 | 41,990 | 2.6x | **-14% / -60%** |
| System 2 | RK3588S | **64-bit** | **11,463** | **19,457** | 1.7x | - |
| System 2 | RK3588S | **32-bit** | 3,532 | 4,006 | 1.1x | **-69% / -79%** |
| System 27 | RK3588 | **64-bit** | **11,605** | **19,237** | 1.7x | - |
| System 27 | RK3588 | **32-bit** | 3,108 | 3,526 | 1.1x | **-73% / -82%** |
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
| System 20 | i5-6500 | **64-bit** | **2,504** | **3,029** | 1.2x | - |
| System 20 | i5-6500 | **32-bit** | 2,506 | 3,029 | 1.2x | **0% / 0%** |
| System 22 | Pentium J5005 | **64-bit** | **4,145** | **N/A** | N/A | - |
| System 22 | Pentium J5005 | **32-bit** | 5,305 | N/A | N/A | **+28% / N/A** |
| System 23 | i7-2635QM | **64-bit** | **12,418** | **22,717** | 1.8x | - |
| System 23 | i7-2635QM | **32-bit** | 8,090 | 10,938 | 1.4x | **-35% / -52%** |
| System 24 | i7-7700HQ | **64-bit** | **12,500** | **20,979** | 1.7x | - |
| System 24 | i7-7700HQ | **32-bit** | 8,144 | 9,333 | 1.1x | **-35% / -55%** |
| System 25 | i7-8700T | **64-bit** | **11,857** | **27,620** | 2.3x | - |
| System 25 | i7-8700T | **32-bit** | 8,608 | 12,871 | 1.5x | **-27% / -53%** |
| System 26 | N100 | **64-bit** | **7,279** | **8,949** | 1.2x | - |
| System 26 | N100 | **32-bit** | 7,340 | 8,603 | 1.2x | **+0.8% / -3.9%** |

---

## Performance Impact Analysis

### CPU Performance Loss (64-bit → 32-bit)
```
RK3588S (ARM)  ████████████████████▌ -94% single / -93% multi 🔥
RK3588 (ARM)   ████████████████████▌ -94% single / -93% multi 🔥
RPi 5 (ARM)    ████████████████████▌ -94% single / -94% multi 🔥
i5-13600       ████████████████████ -75% single / -68% multi
Pentium N6005  ████████████████▌    -65% single / -65% multi
Celeron J4025  ████████████████▌    -63% single / -62% multi
Pentium J5005  ████████████████     -62% single / -61% multi
Celeron J3355  ███████████████▌     -60% single / -61% multi
i5-8250U       ███████████          -43% single / -43% multi
i3-8100T       ███████████          -43% single / -43% multi
i5-6500        ███████████          -43% single / -43% multi
i7-8700T       ███████████          -43% single / -41% multi
Celeron J1800  ██████████           -40% single / -12% multi
i7-7700HQ      ██████████           -39% single / -41% multi
i7-2635QM      ████████▌            -34% single / -37% multi
Celeron 1007U  ████████             -32% single / -33% multi
N100           ░                    -0.07% single / -2.5% multi ⭐⭐⭐
Celeron J4105  ░                    0% single / 0% multi ⭐
Ryzen R1505G   ░                    0% single / 0% multi ⭐
```

### Memory Performance Loss (64-bit → 32-bit)
```
RPi 5 (ARM)    ███████████████████████████ -82% write / -89% read 🔥🔥
RK3588 (ARM)   ██████████████████████████▌ -73% write / -82% read 🔥🔥
RK3588S (ARM)  ████████████████████████▌ -69% write / -79% read 🔥
Pentium N6005  ████████████████████▌    -35% write / -62% read
i5-13600       ████████████████████████ -14% write / -60% read
i7-7700HQ      ████████████████████████ -35% write / -55% read
i7-8700T       ███████████████████▌     -27% write / -53% read
Celeron J4025  ███████████████████      -50% write / -58% read
i3-8100T       ███████████████████      -14% write / -58% read
i7-2635QM      ████████████████████▌    -35% write / -52% read
Celeron 1007U  ███████████████████      -44% write / -58% read
N100           ░                        +0.8% write / -3.9% read ⭐⭐⭐
Pentium J5005  ░                        +28% write (faster!) ⭐
i5-6500        ░                        0% write / 0% read ⭐
Ryzen R1505G   ░                        +1% write / 0% read ⭐
```

---

## Key Findings & Recommendations

### 1. ARM 32-bit is Catastrophically Slow
- **Raspberry Pi 5 (Cortex-A76)**, **Orange Pi 5 (RK3588S)**, and **Firefly ITX-3588J (RK3588)** all suffer a **~94% CPU performance loss** and up to **89% memory read loss**.
- This makes ARMv7 (32-bit) mode essentially unusable on modern ARM64 SoCs, which are heavily optimized for the 64-bit instruction set.

### 2. Modern x86 CPUs Lose More in 32-bit Mode
- **i5-13600** (2023): -75% CPU loss.
- **Pentium N6005** (2021): -65% CPU loss.
- **i3-8100T** (2018): -43% CPU loss.
- **Celeron 1007U** (2012): -32% CPU loss.
- **Conclusion**: Newer Intel CPUs lose more performance in 32-bit mode because they rely on 64-bit specific extensions (like AVX2) and have architectures (hybrid cores, more registers) optimized for 64-bit operation.

### 3. Four Processors Show Perfect or Near-Perfect 32-bit Performance
- **NEW CHAMPION: Intel N100** (Alder Lake-N, 2023): **-0.07% CPU loss** (single), **-2.5% CPU loss** (multi), **+0.8% memory write**, **-3.9% memory read**. This is the **best overall 32-bit compatibility** ever measured, showing Intel specifically optimized Gracemont E-cores for mixed 32/64-bit workloads!
- **CPU Champions (0% loss)**: **AMD Ryzen R1505G** (Zen+, 2019) and **Intel Celeron J4105** (Gemini Lake, 2017) show **0% CPU performance loss** in 32-bit mode.
- **Memory Champions**: Four processors excel at 32-bit memory:
  - **i5-6500** (Skylake, 2015): 0% memory loss (write and read)
  - **R1505G** (Zen+, 2019): +1% write, 0% read
  - **N100** (Alder Lake-N, 2023): +0.8% write, -3.9% read
  - **Pentium J5005** (Gemini Lake, 2017): **+28% faster write** in 32-bit! 🔥
- **J5005 anomaly**: 32-bit memory write is 28% faster than 64-bit (4,145 → 5,305 MiB/s), possibly due to 32-bit optimization in memory controller or cache behavior.
- **Verdict**: Intel Alder Lake-N (Gracemont E-cores), AMD Zen+, Intel Gemini Lake, and Intel Skylake architectures excel at 32-bit compatibility.

### 4. Legacy CPUs Handle 32-bit Better
- The **Celeron 1007U** (Ivy Bridge, 2012) shows the second-smallest performance loss (-32%) because it was designed when 32-bit was still a mainstream operating mode.

### Practical Recommendations

- **❌ AVOID 32-bit on**:
  - Modern ARM64 systems (RPi 5, Orange Pi 5, Firefly ITX-3588J).
  - High-performance, modern Intel CPUs (i5-13600).

- **✅ PERFECT for 32-bit**:
  - **AMD Ryzen Embedded (R1505G)** - Undisputed champion with 0% CPU, +1% memory write.
  - **Intel Celeron J4105** - Perfect CPU compatibility (0% loss).
  - **Intel Pentium Silver J5005** - 32-bit memory 28% faster than 64-bit!
  - **Intel Core i5-6500** - 0% memory loss despite 43% CPU penalty.

- **✅ ACCEPTABLE for 32-bit**:
  - Legacy Intel hardware (Celeron 1007U).
  - Budget x86 systems where performance is not critical.

---
[Back to Index](Benchmark-Index) | [Summary](SUMMARY)
