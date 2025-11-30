# CPU Benchmark Results

[Back to Index](Benchmark-Index) | [Summary](SUMMARY)

This document details the CPU performance benchmarks, including single-threaded and multi-threaded tests, across all 27 systems.

---

## Single-Threaded Performance

**Test Command:**
```bash
docker run --rm pingwinator/sysbench:latest
# Default: cpu --threads=1 --cpu-max-prime=20000 run
```

### Results Summary

| System | Processor | Events/sec | Avg Latency | Relative Performance |
|--------|-----------|------------|-------------|---------------------|
| System 15 | Apple M1 | **4,046.19** | 0.25 ms | 246% (Fastest ARM) |
| System 17 | Apple M1 Pro | **3,973.06** | 0.25 ms | 242% |
| System 1 | Intel Core i5-13600 | **1,641.95** | 0.61 ms | 100% (Fastest x86) |
| System 10 | Cortex-A76 (RPi 5) | 1,013.19 | 0.99 ms | 62% |
| System 27 | Rockchip RK3588 | 981.50 | 1.02 ms | 60% |
| System 2 | Rockchip RK3588S | 979.66 | 1.02 ms | 60% |
| System 3 | Intel Pentium N6005 | 775.24 | 1.29 ms | 47% |
| System 12 | Intel Celeron J4025 | 642.11 | 1.56 ms | 39% |
| System 22 | Intel Pentium J5005 | 613.56 | 1.63 ms | 37% |
| System 8 | Cortex-A72 (RPi 4) | 575.31 | 1.74 ms | 35% |
| System 18 | Intel Celeron J3355 | 467.41 | 2.13 ms | 28% |
| System 16 | Intel Core i5-8250U | 436.43 | 2.29 ms | 27% |
| System 20 | Intel Core i5-6500 | 421.55 | 2.37 ms | 26% |
| System 6 | Intel Core i3-8100T | 398.65 | 2.51 ms | 24% |
| System 24 | Intel Core i7-7700HQ | 380.85 | 2.62 ms | 23% |
| System 23 | Intel Core i7-2635QM | 313.23 | 3.19 ms | 19% |
| System 25 | Intel Core i7-8700T | 308.33 | 3.24 ms | 19% |
| System 26 | Intel N100 | 279.16 | 3.58 ms | 17% |
| System 9 | Cortex-A53 (RPi 3) | 234.15 | 4.26 ms | 14% |
| System 16 (WSL) | Intel Core i5-8250U (WSL2) | 222.11 | 4.50 ms | 14% |
| System 21 | Intel Core i5-4590T | 220.87 | 4.53 ms | 13% |
| System 19 | Intel Celeron J4105 | 213.51 | 4.68 ms | 13% |
| System 4 | SiFive U74-MC | 198.82 | 5.03 ms | 12% |
| System 11 | AMD Ryzen R1505G | 192.97 | 5.18 ms | 12% |
| System 5 | Intel Celeron 1007U | 161.32 | 6.19 ms | 10% |
| System 13 | Intel Celeron J1800 | 153.20 | 6.52 ms | 9% |
| System 14 | AMD G-T56N | 63.01 | 15.86 ms | 4% |
| System 7 | BCM2835 (RPi Zero W) | 2.91 | 342.13 ms | 0.18% |

### Performance Chart
```
Apple M1       ████████████████████████████████████████████████ 4,046 evt/s (246% - NEW CHAMPION!)
Apple M1 Pro   ███████████████████████████████████████████████▌ 3,973 evt/s (242%)
i5-13600       ████████████████████ 1,642 evt/s (100%)
RPi 5 (A76)    ████████████▌        1,013 evt/s (62%)
RK3588         ████████████         982 evt/s   (60%)
RK3588S        ████████████         980 evt/s   (60%)
Pentium N6005  █████████            775 evt/s   (47%)
Celeron J4025  ████████             642 evt/s   (39%)
Pentium J5005  ████████             614 evt/s   (37%)
RPi 4 (A72)    ███████              575 evt/s   (35%)
Celeron J3355  ██████               467 evt/s   (28%)
i5-8250U       ██████               436 evt/s   (27%)
i5-6500        ██████               422 evt/s   (26%)
i3-8100T       █████                399 evt/s   (24%)
i7-7700HQ      █████                381 evt/s   (23%)
i7-2635QM      ████                 313 evt/s   (19%)
i7-8700T       ████                 308 evt/s   (19%)
N100           ███▌                 279 evt/s   (17%)
RPi 3 (A53)    ███                  234 evt/s   (14%)
i5-8250U (WSL) ███                  222 evt/s   (14%)
i5-4590T       ███                  221 evt/s   (13%)
Celeron J4105  ███                  214 evt/s   (13%)
RISC-V U74     ██                   199 evt/s   (12%)
Ryzen R1505G   ██                   193 evt/s   (12%)
Celeron 1007U  ██                   161 evt/s   (10%)
Celeron J1800  ██                   153 evt/s   (9%)
AMD G-T56N     █                    63 evt/s    (4%)
RPi Zero W     ░                    3 evt/s     (0.2%)
```

---

## Multi-Threaded Performance

**Test Commands:**
```bash
# Determine optimal thread count for your system
THREADS=$(nproc)

# Run with a specific thread count
docker run --rm --entrypoint /usr/bin/sysbench pingwinator/sysbench:latest \
  cpu --threads=$THREADS --cpu-max-prime=20000 run
```

### Results Summary

| System | Processor | Threads | Single-Thread (evt/s) | Multi-Thread (evt/s) | Speedup | Scaling Efficiency |
|--------|-----------|---------|----------------------|----------------------|---------|-------------------|
| System 15 | Apple M1 | 8 | 4,046.19 | **17,651.25** | 4.4x | 55% (Docker Desktop) |
| System 15 | Apple M1 | 8 | 4,046.19 | **14,725.96** | 3.6x | 45% (Apple Container) |
| System 1 | Intel Core i5-13600 | 20 | 1,641.95 | **18,113.55** | 11.0x | 55% |
| System 2 | Rockchip RK3588S | 8 | 979.66 | **5,273.76** | 5.4x | 67% |
| System 27 | Rockchip RK3588 | 8 | 981.50 | **5,268.72** | 5.4x | 67% |
| System 10 | Cortex-A76 (RPi 5) | 4 | 1,013.19 | **3,957.99** | 3.9x | 98% |
| System 3 | Intel Pentium N6005 | 4 | 775.24 | **3,077.02** | 4.0x | 99% |
| System 25 | Intel Core i7-8700T | 12 | 308.33 | **3,121.84** | 10.1x | 84% |
| System 16 | Intel Core i5-8250U | 8 | 436.43 | **2,951.56** | 6.8x | 85% |
| System 24 | Intel Core i7-7700HQ | 8 | 380.85 | **2,655.93** | 7.0x | 87% |
| System 22 | Intel Pentium J5005 | 4 | 613.56 | **2,306.69** | 3.8x | 94% |
| System 8 | Cortex-A72 (RPi 4) | 4 | 575.31 | **2,078.67** | 3.6x | 90% |
| System 23 | Intel Core i7-2635QM | 8 | 313.23 | **1,832.44** | 5.9x | 73% |
| System 16 (WSL) | Intel Core i5-8250U (WSL2) | 8 | 222.11 | **1,379.15** | 6.2x | 78% |
| System 20 | Intel Core i5-6500 | 4 | 421.55 | **1,653.10** | 3.9x | 98% |
| System 6 | Intel Core i3-8100T | 4 | 398.65 | **1,590.39** | 4.0x | 99% |
| System 9 | Cortex-A53 (RPi 3) | 4 | 234.15 | **808.37** | 3.5x | 86% |
| System 4 | SiFive U74-MC | 4 | 198.82 | **789.96** | 4.0x | 99% |
| System 11 | AMD Ryzen R1505G | 4 | 192.97 | **685.37** | 3.6x | 89% |
| System 12 | Intel Celeron J4025 | 2 | 642.11 | **1,230.64** | 1.9x | 96% |
| System 21 | Intel Core i5-4590T | 4 | 220.87 | **879.14** | 4.0x | 99% |
| System 19 | Intel Celeron J4105 | 4 | 213.51 | **822.24** | 3.9x | 96% |
| System 26 | Intel N100 | 4 | 279.16 | **926.65** | 3.3x | 83% |
| System 18 | Intel Celeron J3355 | 2 | 467.41 | **836.37** | 1.8x | 90% |
| System 5 | Intel Celeron 1007U | 2 | 161.32 | **290.40** | 1.8x | 90% |
| System 13 | Intel Celeron J1800 | 2 | 153.20 | **163.05** | 1.1x | 53% |
| System 14 | AMD G-T56N | 2 | 63.01 | **121.86** | 1.9x | 97% |

### Absolute Performance Chart
```
i5-13600       ████████████████████ 18,113 evt/s (100%)
M1 (Docker)    ████████████████████ 17,651 evt/s (97% - Fastest per-core!)
M1 (Container) ████████████████     14,726 evt/s (81%)
RK3588S        ██████               5,274 evt/s  (29%)
RK3588         ██████               5,269 evt/s  (29%)
RPi 5 (A76)    ████                 3,958 evt/s  (22%)
i7-8700T       ███                  3,122 evt/s  (17%)
Pentium N6005  ████                 3,077 evt/s  (17%)
i5-8250U       ███                  2,952 evt/s  (16%)
i7-7700HQ      ███                  2,656 evt/s  (15%)
Pentium J5005  ███                  2,307 evt/s  (13%)
RPi 4 (A72)    ███                  2,079 evt/s  (11%)
i7-2635QM      ██                   1,832 evt/s  (10%)
i3-8100T       ██                   1,590 evt/s  (9%)
N100           █                    927 evt/s    (5%)
Celeron J3355  █                    836 evt/s    (5%)
RPi 3 (A53)    █                    808 evt/s    (4%)
RISC-V U74     █                    790 evt/s    (4%)
Ryzen R1505G   █                    685 evt/s    (4%)
Celeron 1007U  █                    290 evt/s    (2%)
```

---

## Scaling Efficiency Analysis

**Efficiency = (Speedup / Thread Count) × 100%**

#### Perfect Scaling (98-99%):
- **Intel Pentium N6005**: 4.0x speedup on 4 threads = 99% efficiency
- **Intel Core i3-8100T**: 4.0x speedup on 4 threads = 99% efficiency
- **SiFive U74 (RISC-V)**: 4.0x speedup on 4 threads = 99% efficiency
- **Intel Core i5-4590T**: 4.0x speedup on 4 threads = 99% efficiency
- **Cortex-A76 (Raspberry Pi 5)**: 3.9x speedup on 4 threads = 98% efficiency
- **Intel Core i5-6500**: 3.9x speedup on 4 threads = 98% efficiency

These processors show nearly linear scaling! Each core works at full capacity without losses.

#### Excellent Scaling (86-90%):
- **Cortex-A72 (Raspberry Pi 4)**: 3.6x speedup on 4 threads = 90% efficiency
- **Intel Celeron 1007U**: 1.8x speedup on 2 threads = 90% efficiency
- **AMD Ryzen R1505G**: 3.6x speedup on 4 threads = 89% efficiency (SMT)
- **Cortex-A53 (Raspberry Pi 3)**: 3.5x speedup on 4 threads = 86% efficiency

Simple homogeneous architectures with identical cores achieve excellent scaling.

#### Good Scaling (67%):
- **Rockchip RK3588S**: 5.4x speedup on 8 threads = 67% efficiency
- **Rockchip RK3588**: 5.4x speedup on 8 threads = 67% efficiency

The big.LITTLE architecture loses efficiency due to different core performance (4×A76 fast + 4×A55 slow).

#### Moderate Scaling (55%):
- **Intel i5-13600**: 11.0x speedup on 20 threads = 55% efficiency

Hybrid architecture (6 P-cores + 8 E-cores) and high L3 cache contention reduce efficiency.

---
[Back to Index](Benchmark-Index) | [Summary](SUMMARY)
