# System 15: Apple M1

[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)

---

## Specifications

- **Board/Platform**: Mac mini (2020)
- **Processor**: Apple M1
- **Architecture**: ARM64
- **Cores/Threads**: 8 (4×P+4×E)
- **Max Frequency**: 3200 MHz
- **L2 Cache**: 12 MB
- **RAM**: 8 GB
- **Memory Type**: LPDDR4X (Unified)

## Performance

### CPU
- **Single-Thread**: 4,046.19 events/sec (NEW CHAMPION)
- **Multi-Thread**: 17,651.25 events/sec (Docker) / 14,725.96 events/sec (Apple Container)
- **Scaling Efficiency**: 55% (Docker) / 45% (Container)
- **Rosetta 2 Emulation Loss**: -27%

### Memory
- **Write**: 9,277 MiB/s (Container) / 6,682 MiB/s (Docker)
- **Read**: 29,623 MiB/s (Container) / 19,804 MiB/s (Docker)
- **Read/Write Ratio**: 3.2x (Container) / 3.0x (Docker)

## Analysis

- **CPU**: The Apple M1 is the undisputed **single-thread champion**, delivering performance **2.46 times faster** than the flagship Intel i5-13600. In multi-threaded tasks, it nearly matches the 20-core Intel chip despite having only 8 cores, showcasing its incredible per-core performance. The moderate scaling efficiency (45-55%) is a result of its big.LITTLE design, which prioritizes both peak performance and power saving.
- **Memory**: The Unified Memory Architecture is a key advantage. While absolute throughput is slightly behind the top desktop systems, the zero-copy nature of the shared memory provides benefits not captured in this benchmark. The results also show a significant performance difference between container runtimes: **Apple's native Container framework is 39-50% faster** for memory operations than Docker Desktop.
- **Emulation**: Apple's Rosetta 2 translation layer is a marvel of engineering, incurring only a **27% performance penalty** when running x86_64 code. This makes the M1 a viable platform for almost any workload, native or emulated.

## Key Findings

- **The undisputed single-thread performance champion.**
- Nearly matches a 20-core Intel CPU in multi-threaded tasks with only 8 cores.
- Apple's native Container framework offers significantly better memory performance than Docker Desktop.
- Rosetta 2 x86_64 emulation is remarkably efficient.
- Proves that ARM can dominate x86 in both raw performance and efficiency.

## Best Use Case

- Development workstations (especially for macOS and iOS)
- Content creation (video, photo, audio)
- ARM64 native development and testing
- General purpose desktop with excellent performance-per-watt.

## Verdict

The Apple M1 is a revolutionary processor that redefined the performance landscape. Its combination of world-class single-threaded speed, powerful multi-core performance, and incredible efficiency makes it one of the best all-around CPUs ever made. It is the benchmark against which all other ARM and many x86 processors are now measured.

---
[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)
