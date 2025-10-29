# System 16: Intel Core i5-8250U

[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)

---

## Specifications

- **Board/Platform**: Lenovo ThinkPad T480
- **Processor**: Intel Core i5-8250U (Kaby Lake R)
- **Architecture**: x86_64
- **Cores/Threads**: 4/8
- **Max Frequency**: 3400 MHz
- **L3 Cache**: 6 MB
- **RAM**: 16 GB
- **Memory Type**: DDR4-2400

## Performance

### CPU
- **Single-Thread**: 436.43 events/sec
- **Multi-Thread**: 2,951.56 events/sec
- **Scaling Efficiency**: 85% (with HyperThreading)

### Memory
- **Write**: 15,175 MiB/s
- **Read**: 29,964 MiB/s
- **Read/Write Ratio**: 2.0x

### Virtualization (WSL2)
- **CPU Performance Loss**: -49% to -53%
- **Memory Performance Loss**: -80% to -88%

## Analysis

- **CPU**: This 8th Gen laptop CPU is a strong performer, with single-threaded performance that beats its desktop i3 counterpart (System 6). Its most impressive feature is its **excellent 85% scaling efficiency** with HyperThreading, demonstrating a very effective SMT implementation.
- **Memory**: The memory performance is a highlight, delivering the **second-fastest DDR4 throughput** of all systems tested, just behind the flagship i5-13600. This makes the T480 feel very responsive for a laptop of its era (2017).
- **WSL2**: When tested under WSL2 on Windows, the system suffers a **catastrophic performance loss**, especially in memory bandwidth (-88%). This highlights that WSL2, while convenient, is not suitable for performance-critical workloads compared to native Linux.

## Key Findings

- A laptop CPU that is competitive with contemporary desktop systems.
- Excellent HyperThreading implementation with 85% scaling efficiency.
- Very strong memory performance, the second-fastest DDR4 system tested.
- WSL2 imposes a severe performance penalty, especially on memory.

## Best Use Case

- Mobile development workstation.
- General purpose business laptop.
- A portable environment for Docker development and virtualization (on native Linux).

## Verdict

The Core i5-8250U in the Lenovo ThinkPad T480 proves that a well-designed laptop can offer performance that rivals desktop systems. Its combination of strong CPU scaling and excellent memory bandwidth makes it a durable and powerful choice for mobile developers. The WSL2 results also provide a crucial data point on the overhead of virtualization on Windows.

---
[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)
