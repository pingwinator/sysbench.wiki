# System 12: Intel Celeron J4025

[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)

---

## Specifications

- **Board/Platform**: Synology DS220+ NAS
- **Processor**: Intel Celeron J4025 (Gemini Lake)
- **Architecture**: x86_64
- **Cores/Threads**: 2/2
- **Max Frequency**: 2000 MHz
- **L2 Cache**: 4 MB
- **RAM**: 10 GB
- **Memory Type**: DDR4-2666

## Performance

### CPU
- **Single-Thread**: 642.11 events/sec
- **Multi-Thread**: 1,230.64 events/sec
- **Scaling Efficiency**: 96%

### Memory
- **Write**: 7,011 MiB/s
- **Read**: 12,548 MiB/s
- **Read/Write Ratio**: 1.8x

## Analysis

- **CPU**: The Celeron J4025 is a strong performer for a NAS device, delivering single-threaded performance that is **3.3 times faster** than the AMD R1505G, despite a lower clock speed. Its dual-core design is highly efficient, with **96% multi-thread scaling**. However, it suffers a significant **-63% CPU performance loss** in 32-bit mode, making it a poor choice for legacy 32-bit applications.
- **Memory**: With 10GB of dual-channel DDR4-2666 RAM, the DS220+ has plenty of memory headroom. Throughput is good for a NAS, and the memory subsystem is well-balanced with a 1.8x read/write ratio, making it suitable for mixed-use workloads like file serving and media streaming.

## Key Findings

- Excellent performance for a 2-bay NAS device.
- Highly efficient dual-core scaling (96%).
- Significantly faster than the AMD Ryzen Embedded R1505G in 64-bit tasks.
- Suffers a major performance penalty (-63%) in 32-bit mode.

## Best Use Case

- Home NAS for file serving, backups, and media streaming.
- A Docker host for running a variety of containerized services.
- A lightweight virtualization host (Synology's DSM supports VMs).

## Verdict

The Synology DS220+ with its Celeron J4025 processor provides an excellent balance of performance, power efficiency, and features for the home and small business NAS market. Its strong 64-bit performance and excellent software ecosystem make it a top choice, but users should avoid 32-bit workloads.

---
[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)
