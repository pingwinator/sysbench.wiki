# Sysbench Multi-Architecture Benchmark Results

This document contains comprehensive benchmark results for the `pingwinator/sysbench:latest` Docker image tested across 27 different systems spanning five architectures: x86_64, ARM64, ARMv6, and RISC-V 64-bit.

All tests were conducted on real hardware running various operating systems. See [Test Methodology](#test-methodology) for more details.

## Navigation

- [**Summary & Key Findings**](SUMMARY)
- [**CPU Benchmarks**](CPU_BENCHMARKS)
- [**Memory Benchmarks**](MEMORY_BENCHMARKS)
- [**I/O Benchmarks**](IO_BENCHMARKS)
- [**32-bit vs 64-bit Analysis**](32BIT_ANALYSIS)
- [**Kubernetes Cluster Benchmark**](Kubernetes-Cluster-Benchmark)
- [**Detailed System Analysis**](#detailed-system-analysis)

---

## System Specifications

| System | Board/Platform | Processor | Architecture | Cores/Threads | Max Frequency | L2/L3 Cache | RAM | Memory Type |
|--------|----------------|-----------|--------------|---------------|---------------|-------------|-----|-------------|
| **System 1** | Desktop PC (Gigabyte B760M AORUS ELITE AX) | Intel Core i5-13600 (Raptor Lake) | x86_64 | 14/20 | 5000 MHz | L3: 24 MB | 32 GB | DDR5-4800 |
| **System 2** | Orange Pi 5 | Rockchip RK3588S | ARM64 | 8 (4×A76+4×A55) | 2400 MHz | L3: 3 MB | 16 GB | LPDDR4X |
| **System 3** | Dell Wyse 3000 Thin Client | Intel Pentium Silver N6005 | x86_64 | 4/4 | 3300 MHz | L3: 4 MB | 16 GB | DDR4-2933 |
| **System 4** | VisionFive 2 | SiFive U74-MC (JH7110) | RISC-V | 4 | 1500 MHz | L2: 2 MB | 8 GB | LPDDR4 |
| **System 5** | ASUS VM40B | Intel Celeron 1007U (Ivy Bridge) | x86_64 | 2/2 | 1500 MHz | L3: 2 MB | 8 GB | DDR3-1600 |
| **System 6** | Lenovo ThinkCentre M720q Tiny | Intel Core i3-8100T (Coffee Lake) | x86_64 | 4/4 | 3100 MHz | L3: 6 MB | 16 GB | DDR4-2666 |
| **System 7** | Raspberry Pi Zero W | Broadcom BCM2835 | ARMv6 | 1/1 | 1000 MHz | L1: 16 KB | 512 MB | LPDDR2 (shared) |
| **System 8** | Raspberry Pi 4 Model B | Broadcom BCM2711 (Cortex-A72) | ARM64 | 4/4 | 1500 MHz | L2: 1 MB | 4 GB | LPDDR4 |
| **System 9** | Raspberry Pi 3 Model B | Broadcom BCM2837 (Cortex-A53) | ARM64 | 4/4 | 1200 MHz | L2: 512 KB | 1 GB | LPDDR2 |
| **System 10** | Raspberry Pi 5 Model B | Broadcom BCM2712 (Cortex-A76) | ARM64 | 4/4 | 2400 MHz | L2: 2 MB | 8 GB | LPDDR4X |
| **System 15** | Mac mini (2020) | Apple M1 | ARM64 | 8 (4×P+4×E) | 3200 MHz | L2: 12 MB | 8 GB | LPDDR4X (Unified) |
| **System 11** | HP t640 Thin Client | AMD Ryzen Embedded R1505G (Zen+) | x86_64 | 2/4 | 2400 MHz | L3: 4 MB | 6 GB | DDR4-2400 |
| **System 12** | Synology DS220+ NAS | Intel Celeron J4025 (Gemini Lake) | x86_64 | 2/2 | 2000 MHz | L2: 4 MB | 10 GB | DDR4-2666 |
| **System 13** | QNAP TS-251+ NAS | Intel Celeron J1800 (Bay Trail) | x86_64 | 2/2 | 2410 MHz | L2: 1 MB | 16 GB | DDR3L |
| **System 14** | Fustro S900 - D3003 | AMD G-T56N (Ontario/Zacate) | x86_64 | 2/2 | 1650 MHz | L2: 1 MB | 3.4 GB | DDR3-1066 |
| **System 16** | Lenovo ThinkPad T480 | Intel Core i5-8250U (Kaby Lake R) | x86_64 | 4/8 | 3400 MHz | L3: 6 MB | 16 GB | DDR4-2400 |
| **System 17** | MacBook Pro 14" (2021) | Apple M1 Pro | ARM64 | 10 (8×P+2×E) | 3200 MHz | L2: 24 MB | 16 GB | LPDDR5 (Unified) |
| **System 18** | Synology DS218+ NAS | Intel Celeron J3355 (Apollo Lake) | x86_64 | 2/2 | 2500 MHz | L2: 1 MB | 6 GB | DDR3L |
| **System 19** | Fustro S740 | Intel Celeron J4105 (Gemini Lake) | x86_64 | 4/4 | 2500 MHz | L2: 4 MB | 8 GB | DDR4-2400 |
| **System 20** | ASUS Z170I PRO GAMING | Intel Core i5-6500 (Skylake) | x86_64 | 4/4 | 3600 MHz | L3: 6 MB | 16 GB | DDR4 (dual-channel) |
| **System 21** | Fujitsu ESPRIMO Q920 | Intel Core i5-4590T (Haswell) | x86_64 | 4/4 | 3000 MHz | L3: 6 MB | 14 GB | DDR3 |
| **System 22** | Fujitsu FUTRO S940 | Intel Pentium Silver J5005 (Gemini Lake) | x86_64 | 4/4 | 2800 MHz | L2: 4 MB | 16 GB | DDR4-2400 |
| **System 23** | Apple Mac mini Server (Mid 2011) | Intel Core i7-2635QM (Sandy Bridge) | x86_64 | 4/8 | 2900 MHz | L3: 6 MB | 8 GB | DDR3-1600 |
| **System 24** | Apple MacBook Pro 15" (Mid 2017) | Intel Core i7-7700HQ (Kaby Lake) | x86_64 | 4/8 | 3800 MHz | L3: 6 MB | 16 GB | DDR4-2133 |
| **System 25** | Dell OptiPlex 7060 Micro | Intel Core i7-8700T (Coffee Lake) | x86_64 | 6/12 | 4000 MHz | L3: 12 MB | 16 GB | DDR4-2666 |
| **System 26** | ASRock N100DC-ITX | Intel N100 (Alder Lake-N) | x86_64 | 4/4 | 3400 MHz | L3: 6 MB | 8 GB | DDR4 |
| **System 27** | Firefly ITX-3588J HDMI | Rockchip RK3588 | ARM64 | 8 (4×A76+4×A55) | 2304 MHz | L3: 3 MB | 16 GB | LPDDR4X |

---

## Test Methodology

All benchmarks were conducted using Docker containers to ensure consistency across platforms. Tests were run on real hardware (not emulated) with Ubuntu 24.04.3 LTS.

**Test Date:** October 2025

**Sysbench Version:**
- 1.0.20 (amd64, arm64, armv6, riscv64 on Debian sid)
- 1.0.18 (amd64 on older system)

**Docker Image:** `pingwinator/sysbench:latest`

**Test Duration:** 10 seconds per test (default sysbench setting)

---

## Reproducibility

To reproduce these results on your own systems:

```bash
# Determine the optimal number of threads for your system
THREADS=$(nproc)
echo "Your system has $THREADS CPUs"

# Single-threaded CPU test
docker run --rm pingwinator/sysbench:latest

# Multi-threaded CPU test (using all available CPUs)
docker run --rm --entrypoint /usr/bin/sysbench pingwinator/sysbench:latest \
  cpu --threads=$THREADS --cpu-max-prime=20000 run

# Or with a fixed thread count (adjust based on your CPU)
docker run --rm --entrypoint /usr/bin/sysbench pingwinator/sysbench:latest \
  cpu --threads=4 --cpu-max-prime=20000 run

# Memory write test
docker run --rm --entrypoint /usr/bin/sysbench pingwinator/sysbench:latest \
  memory --threads=$THREADS --memory-total-size=50G run

# Memory read test
docker run --rm --entrypoint /usr/bin/sysbench pingwinator/sysbench:latest \
  memory --threads=$THREADS --memory-total-size=50G --memory-oper=read run

# ARMv6 systems (Raspberry Pi Zero/1) require seccomp workaround:
docker run --rm --security-opt seccomp=unconfined pingwinator/sysbench:latest

# ARMv6 memory test (use smaller size due to limited RAM)
docker run --rm --security-opt seccomp=unconfined --entrypoint /usr/bin/sysbench \
  pingwinator/sysbench:latest memory --threads=1 --memory-total-size=1G run
```

---

## Detailed System Analysis

Click on a system below for a detailed performance analysis, including CPU, memory, and I/O results, along with our verdict and best use case.

### x86_64 Systems
- [System 1: Intel Core i5-13600](./systems/system-01-i5-13600.md)
- [System 3: Intel Pentium Silver N6005](./systems/system-03-pentium-n6005.md)
- [System 5: Intel Celeron 1007U](./systems/system-05-celeron-1007u.md)
- [System 6: Intel Core i3-8100T](./systems/system-06-i3-8100t.md)
- [System 11: AMD Ryzen Embedded R1505G](./systems/system-11-ryzen-r1505g.md)
- [System 12: Intel Celeron J4025](./systems/system-12-celeron-j4025.md)
- [System 13: Intel Celeron J1800](./systems/system-13-celeron-j1800.md)
- [System 14: AMD G-T56N](./systems/system-14-amd-g-t56n.md)
- [System 16: Intel Core i5-8250U](./systems/system-16-i5-8250u.md)
- [System 18: Intel Celeron J3355](./systems/system-18-celeron-j3355.md)
- [System 19: Intel Celeron J4105](./systems/system-19-celeron-j4105.md)
- [System 20: Intel Core i5-6500](./systems/system-20-i5-6500.md)
- [System 21: Intel Core i5-4590T](./systems/system-21-i5-4590t.md)
- [System 22: Intel Pentium Silver J5005](./systems/system-22-pentium-j5005.md)
- [System 23: Intel Core i7-2635QM](./systems/system-23-i7-2635qm.md)
- [System 24: Intel Core i7-7700HQ](./systems/system-24-i7-7700hq.md)
- [System 25: Intel Core i7-8700T](./systems/system-25-i7-8700t.md)
- [System 26: Intel N100](./systems/system-26-n100.md)

### ARM64 Systems
- [System 2: Rockchip RK3588S](./systems/system-02-rk3588s.md)
- [System 8: Raspberry Pi 4 Model B](./systems/system-08-rpi4.md)
- [System 9: Raspberry Pi 3 Model B](./systems/system-09-rpi3.md)
- [System 10: Raspberry Pi 5 Model B](./systems/system-10-rpi5.md)
- [System 15: Apple M1](./systems/system-15-apple-m1.md)
- [System 17: Apple M1 Pro](./systems/system-17-apple-m1-pro.md)
- [System 27: Rockchip RK3588](./systems/system-27-rk3588.md)

### ARMv6 Systems
- [System 7: Raspberry Pi Zero W](./systems/system-07-rpi-zero-w.md)

### RISC-V Systems
- [System 4: SiFive U74-MC](./systems/system-04-sifive-u74.md)
