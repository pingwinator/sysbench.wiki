# System 11: AMD Ryzen Embedded R1505G

[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)

---

## Specifications

- **Board/Platform**: HP t640 Thin Client
- **Processor**: AMD Ryzen Embedded R1505G (Zen+)
- **Architecture**: x86_64
- **Cores/Threads**: 2/4
- **Max Frequency**: 2400 MHz
- **L3 Cache**: 4 MB
- **RAM**: 6 GB
- **Memory Type**: DDR4-2400

## Performance

### CPU
- **Single-Thread**: 192.97 events/sec
- **Multi-Thread**: 685.37 events/sec
- **Scaling Efficiency**: 89% (with SMT)
- **32-bit Performance Loss**: 0%

### Memory
- **Write**: 4,249 MiB/s
- **Read**: 7,140 MiB/s
- **Read/Write Ratio**: 1.7x

## Analysis

- **CPU**: The Ryzen R1505G delivers mid-range performance, comparable to a Raspberry Pi 3 but with the advantage of the x86 ecosystem. Its most remarkable feature is its **perfect 32-bit compatibility**, showing **0% performance loss** when running in 32-bit mode—a unique achievement among all CPUs tested. Its multi-thread scaling with SMT is also excellent at 89%.
- **Memory**: The system uses a dual-channel DDR4-2400 setup, but in an asymmetric 4GB+2GB configuration. Performance is solid and balanced, with a 1.7x read/write ratio. Like the CPU, memory performance shows **zero degradation in 32-bit mode**, reinforcing this platform's strength for legacy compatibility.

## Key Findings

- **ZERO performance loss in 32-bit mode** for both CPU and memory.
- Excellent multi-thread scaling (89%) with SMT.
- Solid, balanced memory performance.
- A unique processor that provides perfect 32-bit and 64-bit performance parity.

## Best Use Case

- Thin clients and VDI (Virtual Desktop Infrastructure).
- Budget desktops for home or office.
- Running legacy 32-bit x86 applications at full speed.
- Environments requiring a mix of 32-bit and 64-bit software without performance trade-offs.

## Verdict

The AMD Ryzen Embedded R1505G is a standout processor for its flawless 32-bit performance. While its 64-bit performance is modest, its ability to run legacy software without any penalty makes it an invaluable and unique platform for specific industrial, commercial, and home-use cases where backward compatibility is critical.

---
[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)
