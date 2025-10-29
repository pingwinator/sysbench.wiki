# System 17: Apple M1 Pro

[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)

---

## Specifications

- **Board/Platform**: MacBook Pro 14" (2021)
- **Processor**: Apple M1 Pro
- **Architecture**: ARM64
- **Cores/Threads**: 10 (8×P+2×E)
- **Max Frequency**: 3200 MHz
- **L2 Cache**: 24 MB
- **RAM**: 16 GB
- **Memory Type**: LPDDR5 (Unified)

## Performance

### CPU
- **Single-Thread**: 3,973.06 events/sec
- **Rosetta 2 Emulation Loss**: -26%

*(Multi-thread and memory benchmarks were not run on this system, but performance is expected to be higher than the base M1 due to more performance cores and faster memory.)*

## Analysis

- **CPU**: The Apple M1 Pro continues the legacy of the M1, delivering single-threaded performance that is **nearly identical (98%)** to the base M1 and still **2.42 times faster** than the Intel i5-13600. This demonstrates the consistency of Apple's Firestorm performance cores. With 8 performance cores (compared to the M1's 4), its multi-threaded performance is expected to be significantly higher.
- **Memory**: The M1 Pro features faster LPDDR5 memory on a wider 256-bit bus (vs. 128-bit on the M1) and a much larger 24MB L2 cache. This provides it with up to 200 GB/s of theoretical memory bandwidth, a huge increase over the base M1.
- **Emulation**: Rosetta 2 continues to be remarkably efficient, with a low **26% performance loss** when running x86_64 code, consistent with the base M1.

## Key Findings

- **Single-thread performance is consistent** with the base M1, showcasing the maturity of the Firestorm core design.
- Features double the performance cores (8 vs 4) of the M1 for greater multi-threaded capability.
- Upgraded LPDDR5 memory and a wider bus provide significantly more memory bandwidth.
- Rosetta 2 emulation remains exceptionally efficient.

## Best Use Case

- Mobile professional workstations.
- On-the-go content creation (video, 3D rendering).
- Demanding Xcode builds and iOS/macOS development.
- Machine learning with GPU acceleration.

## Verdict

The Apple M1 Pro is a scaled-up version of the revolutionary M1, designed for professional users who need more multi-threaded performance and memory bandwidth in a portable form factor. It solidifies Apple's performance leadership, offering desktop-class (and beyond) performance in a laptop.

---
[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)
