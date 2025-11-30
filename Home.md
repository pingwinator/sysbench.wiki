# Sysbench Multi-Architecture Benchmarks

Welcome to the comprehensive benchmark results for the `pingwinator/sysbench:latest` Docker image!

## 📊 Quick Navigation

- **[Benchmark Index](Benchmark-Index)** - Complete system specifications and test methodology
- **[Summary & Key Findings](SUMMARY)** - Executive summary and top performers
- **[CPU Benchmarks](CPU_BENCHMARKS)** - Single and multi-threaded performance
- **[Memory Benchmarks](MEMORY_BENCHMARKS)** - Memory type comparison and performance
- **[I/O Benchmarks](IO_BENCHMARKS)** - Storage performance results
- **[32-bit Analysis](32BIT_ANALYSIS)** - 32-bit vs 64-bit performance comparison
- **[Kubernetes Cluster Benchmark](Kubernetes-Cluster-Benchmark)** - K3s 6-node cluster aggregate performance
- **[Testing Guide](Testing-Guide)** - How to test and collect benchmark results

## 🖥️ Tested Systems

This benchmark suite includes **27 different systems** across **6 architectures**:

- **x86_64 systems** - Intel 13th/8th/6th/4th Gen, Pentium, Celeron, AMD Ryzen & G-series
- **ARM64 systems** - Apple M1/M1 Pro, Rockchip RK3588/RK3588S, Raspberry Pi 5/4/3
- **ARMv6 systems** - Raspberry Pi Zero W
- **RISC-V systems** - SiFive U74-MC (VisionFive 2)

### By Architecture

#### x86_64 Systems
- [System 1: Intel Core i5-13600](systems/system-01-i5-13600)
- [System 3: Intel Pentium Silver N6005](systems/system-03-pentium-n6005)
- [System 5: Intel Celeron 1007U](systems/system-05-celeron-1007u)
- [System 6: Intel Core i3-8100T](systems/system-06-i3-8100t)
- [System 11: AMD Ryzen Embedded R1505G](systems/system-11-ryzen-r1505g)
- [System 12: Intel Celeron J4025](systems/system-12-celeron-j4025)
- [System 13: Intel Celeron J1800](systems/system-13-celeron-j1800)
- [System 14: AMD G-T56N](systems/system-14-amd-g-t56n)
- [System 16: Intel Core i5-8250U](systems/system-16-i5-8250u)
- [System 18: Intel Celeron J3355](systems/system-18-celeron-j3355)
- [System 19: Intel Celeron J4105](systems/system-19-celeron-j4105)
- [System 20: Intel Core i5-6500](systems/system-20-i5-6500)
- [System 21: Intel Core i5-4590T](systems/system-21-i5-4590t)
- [System 22: Intel Pentium Silver J5005](systems/system-22-pentium-j5005)
- [System 23: Intel Core i7-2635QM](systems/system-23-i7-2635qm)
- [System 24: Intel Core i7-7700HQ](systems/system-24-i7-7700hq)
- [System 25: Intel Core i7-8700T](systems/system-25-i7-8700t)
- [System 26: Intel N100](systems/system-26-n100)

#### ARM64 Systems
- [System 2: Rockchip RK3588S](systems/system-02-rk3588s)
- [System 8: Raspberry Pi 4 Model B](systems/system-08-rpi4)
- [System 9: Raspberry Pi 3 Model B](systems/system-09-rpi3)
- [System 10: Raspberry Pi 5 Model B](systems/system-10-rpi5)
- [System 15: Apple M1](systems/system-15-apple-m1)
- [System 17: Apple M1 Pro](systems/system-17-apple-m1-pro)
- [System 27: Rockchip RK3588](systems/system-27-rk3588)

#### ARMv6 Systems
- [System 7: Raspberry Pi Zero W](systems/system-07-rpi-zero-w)

#### RISC-V Systems
- [System 4: SiFive U74-MC](systems/system-04-sifive-u74)

## 🏆 Champions

- **Single-Thread**: Apple M1 (4,046 evt/s) - 2.46x faster than i5-13600
- **Multi-Thread**: Intel i5-13600 (18,113 evt/s) with 20 cores
- **Best Efficiency**: Intel Pentium N6005, i3-8100T, i5-4590T, SiFive U74 (99% scaling)
- **Memory Performance**: i5-13600 with DDR5 (101.7 GB/s read)
- **32-bit Champion**: Intel N100 (-0.07% CPU loss, best ever!)

## 📖 About

All benchmarks were conducted using Docker containers on real hardware (not emulated) to ensure consistency across platforms. Tests include CPU (single/multi-thread), memory (read/write), and I/O performance.

**Test Date:** October 2025
**Docker Image:** `pingwinator/sysbench:latest`

For testing instructions and Docker image usage, see the [Testing Guide](Testing-Guide) or [main repository](https://github.com/pingwinator/sysbench).
