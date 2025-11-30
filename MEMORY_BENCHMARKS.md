# Memory Benchmark Results

[Back to Index](Benchmark-Index) | [Summary](SUMMARY)

This document details the memory performance benchmarks, including read and write throughput, across all 27 systems.

---

## Memory Performance

**Test Commands:**
```bash
# Memory write test
docker run --rm --entrypoint /usr/bin/sysbench pingwinator/sysbench:latest \
  memory --threads=$(nproc) --memory-total-size=100G run

# Memory read test
docker run --rm --entrypoint /usr/bin/sysbench pingwinator/sysbench:latest \
  memory --threads=$(nproc) --memory-total-size=100G --memory-oper=read run
```

### Results Summary

| System | Processor | RAM | Memory Type | Write (MiB/s) | Read (MiB/s) | Read/Write Ratio |
|--------|-----------|-----|-------------|---------------|--------------|------------------|
| **System 1** | Intel Core i5-13600 | 32 GB | DDR5-4800 | **18,617** | **104,141** | 5.6x |
| **System 16** | Intel Core i5-8250U | 16 GB | DDR4-2400 | **15,175** | **29,964** | 2.0x |
| **System 25** | Intel Core i7-8700T | 16 GB | DDR4-2666 | **11,857** | **27,620** | 2.3x |
| **System 3** | Intel Pentium N6005 | 16 GB | DDR4-2933 | **11,611** | **25,173** | 2.2x |
| **System 27** | Rockchip RK3588 | 16 GB | LPDDR4X | **11,605** | **19,237** | 1.7x |
| **System 24** | Intel Core i7-7700HQ | 16 GB | DDR4-2133 | **12,500** | **20,979** | 1.7x |
| **System 23** | Intel Core i7-2635QM | 8 GB | DDR3-1600 | **12,418** | **22,717** | 1.8x |
| **System 16 (WSL)** | Intel Core i5-8250U (WSL2) | 16 GB | DDR4 (WSL) | **2,956** | **3,597** | 1.2x |
| **System 15** | Apple M1 (Container) | 8 GB | LPDDR4X (Unified) | **9,277** | **29,623** | 3.2x |
| **System 15** | Apple M1 (Docker) | 8 GB | LPDDR4X (Unified) | **6,682** | **19,804** | 3.0x |
| **System 2** | Rockchip RK3588S | 16 GB | LPDDR4X/5 | **11,463** | **19,457** | 1.7x |
| **System 10** | Cortex-A76 (RPi 5) | 8 GB | LPDDR4X | **8,351** | **15,609** | 1.9x |
| **System 26** | Intel N100 | 8 GB | DDR4 | **7,279** | **8,949** | 1.2x |
| **System 12** | Intel Celeron J4025 | 10 GB | DDR4-2666 | **7,011** | **12,548** | 1.8x |
| **System 8** | Cortex-A72 (RPi 4) | 4 GB | LPDDR4 | **6,313** | **7,177** | 1.1x |
| **System 11** | AMD Ryzen R1505G | 6 GB | DDR4-2400 | **4,249** | **7,140** | 1.7x |
| **System 22** | Intel Pentium J5005 | 16 GB | DDR4-2400 | **4,145** | **N/A** | N/A |
| **System 9** | Cortex-A53 (RPi 3) | 1 GB | LPDDR2 | **3,354** | **4,026** | 1.2x |
| **System 18** | Intel Celeron J3355 | 6 GB | DDR3L | **3,551** | **5,441** | 1.5x |
| **System 5** | Intel Celeron 1007U | 8 GB | DDR3-1600 | **3,145** | **5,148** | 1.6x |
| **System 20** | Intel Core i5-6500 | 16 GB | DDR4 (dual-ch) | **2,504** | **3,029** | 1.2x |
| **System 19** | Intel Celeron J4105 | 8 GB | DDR4-2400 | **1,568** | **1,796** | 1.1x |
| **System 13** | Intel Celeron J1800 | 16 GB | DDR3L | **1,965** | **3,226** | 1.6x |
| **System 4** | SiFive U74-MC | 8 GB | LPDDR4 | **1,761** | **2,385** | 1.4x |
| **System 14** | AMD G-T56N | 3.4 GB | DDR3-1066 | **1,187** | **2,939** | 2.5x |
| **System 7** | BCM2835 (RPi Zero W) | 512 MB | LPDDR2 (shared) | **41.56** | **52.34** | 1.3x |

### Write Performance Chart
```
i5-13600       ████████████████████ 18,617 MiB/s (100%)
i5-8250U       ████████████████▌    15,175 MiB/s (82%)
i7-7700HQ      █████████████▌       12,500 MiB/s (67%)
i7-2635QM      █████████████▌       12,418 MiB/s (67%)
i7-8700T       ████████████▌        11,857 MiB/s (64%)
Pentium N6005  ████████████▌        11,611 MiB/s (62%)
RK3588         ████████████▍        11,605 MiB/s (62%)
RK3588S        ████████████▍        11,463 MiB/s (62%)
M1 (Container) ██████████            9,277 MiB/s (50%)
RPi 5 (A76)    █████████             8,351 MiB/s (45%)
N100           ████████              7,279 MiB/s (39%)
Celeron J4025  ████████              7,011 MiB/s (38%)
M1 (Docker)    ███████▌              6,682 MiB/s (36%)
RPi 4 (A72)    ███████               6,313 MiB/s (34%)
Ryzen R1505G   █████                 4,249 MiB/s (23%)
Pentium J5005  ████▌                 4,145 MiB/s (22%)
Celeron J3355  ████                  3,551 MiB/s (19%)
RPi 3 (A53)    ████                  3,354 MiB/s (18%)
Celeron 1007U  ████                  3,145 MiB/s (17%)
Celeron J1800  ██                    1,965 MiB/s (11%)
RISC-V U74     █                     1,761 MiB/s (9%)
AMD G-T56N     █                     1,187 MiB/s (6%)
RPi Zero W     ░                        41 MiB/s (0.2%)
```

### Read Performance Chart
```
i5-13600       ████████████████████ 104,141 MiB/s (100%)
i5-8250U       ██████                29,964 MiB/s (29%)
M1 (Container) ██████                29,623 MiB/s (28%)
i7-8700T       █████▌                27,620 MiB/s (27%)
Pentium N6005  █████                 25,173 MiB/s (24%)
i7-2635QM      ████▌                 22,717 MiB/s (22%)
i7-7700HQ      ████                  20,979 MiB/s (20%)
M1 (Docker)    ████                  19,804 MiB/s (19%)
RK3588S        ████                  19,457 MiB/s (19%)
RK3588         ████                  19,237 MiB/s (18%)
RPi 5 (A76)    ███                   15,609 MiB/s (15%)
Celeron J4025  ███                   12,548 MiB/s (12%)
N100           ██                     8,949 MiB/s (9%)
RPi 4 (A72)    ██                     7,177 MiB/s (7%)
Ryzen R1505G   ██                     7,140 MiB/s (7%)
Celeron J3355  █                      5,441 MiB/s (5%)
Celeron 1007U  █                      5,148 MiB/s (5%)
RPi 3 (A53)    █                      4,026 MiB/s (4%)
Celeron J1800  █                      3,226 MiB/s (3%)
AMD G-T56N     █                      2,939 MiB/s (3%)
RISC-V U74     █                      2,385 MiB/s (2%)
RPi Zero W     ░                         52 MiB/s (0.05%)
```

---

## Memory Type Comparison

| Memory Type | Processor | Platform | Write | Read | Overall Rating |
|------------|-----------|----------|-------|------|----------------|
| DDR5-4800 | i5-13600 | Desktop PC | 18.2 GB/s | 101.7 GB/s | ⭐⭐⭐⭐⭐ |
| DDR4 | i5-8250U | ThinkPad T480 | 14.8 GB/s | 29.3 GB/s | ⭐⭐⭐⭐ |
| DDR4-2666 | i7-8700T | Dell OptiPlex 7060 | 11.6 GB/s | 27.0 GB/s | ⭐⭐⭐⭐ |
| DDR4-2933 | Pentium N6005 | Dell Wyse 3000 | 11.3 GB/s | 24.6 GB/s | ⭐⭐⭐⭐ |
| LPDDR4X | RK3588 | Firefly ITX-3588J | 11.3 GB/s | 18.8 GB/s | ⭐⭐⭐ |
| LPDDR4X | RK3588S | Orange Pi 5 | 11.2 GB/s | 19.0 GB/s | ⭐⭐⭐ |
| LPDDR4X Unified | Apple M1 | Mac mini (Container) | 9.1 GB/s | 28.9 GB/s | ⭐⭐⭐⭐ (Memory) |
| LPDDR4X Unified | Apple M1 | Mac mini (Docker) | 6.5 GB/s | 19.3 GB/s | ⭐⭐⭐ (Memory) |
| LPDDR4X | Cortex-A76 | Raspberry Pi 5 | 8.2 GB/s | 15.2 GB/s | ⭐⭐⭐ |
| DDR4 | i3-8100T | ThinkCentre M720q | 7.6 GB/s | 24.5 GB/s | ⭐⭐⭐⭐ |
| DDR4 | N100 | ASRock N100DC-ITX | 7.1 GB/s | 8.7 GB/s | ⭐⭐⭐ |
| DDR4-2666 | Celeron J4025 | Synology DS220+ | 6.8 GB/s | 12.3 GB/s | ⭐⭐⭐ |
| LPDDR4 | Cortex-A72 | Raspberry Pi 4 | 6.2 GB/s | 7.0 GB/s | ⭐⭐⭐ |
| DDR4-2400 | Ryzen R1505G | HP t640 | 4.1 GB/s | 7.0 GB/s | ⭐⭐ |
| DDR3 | i5-4590T | Fujitsu ESPRIMO Q920 | 3.6 GB/s | 4.4 GB/s | ⭐⭐ |
| LPDDR2 | Cortex-A53 | Raspberry Pi 3 | 3.3 GB/s | 3.9 GB/s | ⭐⭐ |
| DDR3L | Celeron J3355 | Synology DS218+ | 3.5 GB/s | 5.3 GB/s | ⭐⭐ |
| DDR3 | Celeron 1007U | ASUS VM40B | 3.1 GB/s | 5.0 GB/s | ⭐⭐ |
| DDR3L | Celeron J1800 | QNAP TS-251+ | 1.9 GB/s | 3.1 GB/s | ⭐ |
| LPDDR4 | SiFive U74 | VisionFive 2 | 1.7 GB/s | 2.3 GB/s | ⭐ |
| DDR3-1066 | AMD G-T56N | Fustro S900 - D3003 | 1.2 GB/s | 2.9 GB/s | ⭐ |
| LPDDR2 | BCM2835 | Raspberry Pi Zero W | 0.04 GB/s | 0.05 GB/s | ⚠️ (IoT only) |

---

## Key Findings

1.  **DDR5 Dominates in Read Performance**: The i5-13600 achieves an incredible 101.7 GB/s read speed, thanks to the combination of DDR5, a huge 24MB L3 cache, and 20 threads.
2.  **Desktop DDR4 Outperforms LPDDR**: The budget Pentium N6005 with dual-channel DDR4-2933 delivers better throughput than the Rockchip RK3588S with LPDDR4X, showing that desktop memory is optimized for speed over power efficiency.
3.  **Read/Write Ratio Reveals Architecture**: The ratio between read and write speeds is a good indicator of cache size and architecture.
    -   **i5-13600 (5.6x)**: A massive L3 cache aggressively caches reads.
    -   **Pentium N6005 (2.2x)**: A moderate 4MB L3 cache.
    -   **RK3588S (1.7x)**: A smaller 3MB L3 cache.
    -   **RISC-V (1.4x)**: Minimal caching, leading to a more balanced but slower profile.
4.  **RISC-V's Memory Bottleneck**: The memory subsystem is the weakest link in the VisionFive 2 RISC-V platform, proving to be 10-40x slower than other modern systems. This is likely due to an immature memory controller and single-channel configuration.
5.  **System Balance is Key**: The Raspberry Pi 4 has the most balanced memory subsystem with a 1.1x Read/Write ratio, indicating an efficient, simple design. In contrast, high-performance systems are heavily optimized for read operations.

---
[Back to Index](Benchmark-Index) | [Summary](SUMMARY)
