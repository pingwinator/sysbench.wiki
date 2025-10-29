# System 14: AMD G-T56N

[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)

---

## Specifications

- **Board/Platform**: Fustro S900 - D3003
- **Processor**: AMD G-T56N (Ontario/Zacate)
- **Architecture**: x86_64
- **Cores/Threads**: 2/2
- **Max Frequency**: 1650 MHz
- **L2 Cache**: 1 MB
- **RAM**: 3.4 GB
- **Memory Type**: DDR3-1066

## Performance

### CPU
- **Single-Thread**: 63.01 events/sec
- **Multi-Thread**: 121.86 events/sec
- **Scaling Efficiency**: 97%

### Memory
- **Write**: 1,187 MiB/s
- **Read**: 2,939 MiB/s
- **Read/Write Ratio**: 2.5x

## Analysis

- **CPU**: The AMD G-T56N (2011) is the **slowest x86_64 CPU tested** in single-threaded performance, falling 2.4x behind the flawed Celeron J1800. Its first-generation "Bobcat" microarchitecture is severely limited. However, despite its terrible absolute performance, it shows its architectural soundness with **excellent 97% multi-thread scaling efficiency**.
- **Memory**: Performance is at the very bottom of the charts, limited by slow DDR3-1066 memory and a tiny 1MB L2 cache. Its memory write speed is even slower than the RISC-V development board. The 2.5x read/write ratio indicates a moderate reliance on caching despite the overall low performance.

## Key Findings

- **Slowest x86_64 CPU** in single-threaded performance.
- Excellent multi-thread scaling (97%) despite poor absolute performance.
- Memory write speed is slower than the RISC-V board.
- A historical marker showing how far AMD's APU architecture has come.

## Best Use Case

- Ultra-low-power, fanless applications.
- Legacy x86 compatibility testing.
- E-waste reduction and retro-computing projects.

## Verdict

The AMD G-T56N is a piece of computing history. While its performance is completely outclassed by every other system (including the Raspberry Pi 3), its excellent scaling efficiency shows that the core design was sound, just slow. It serves as a fascinating example of AMD's first-generation APUs and should be replaced by almost any modern hardware for any practical use.

---
[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)
