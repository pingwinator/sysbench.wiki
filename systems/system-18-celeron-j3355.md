# System 18: Intel Celeron J3355

[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)

---

## Specifications

- **Board/Platform**: Synology DS218+ NAS
- **Processor**: Intel Celeron J3355 (Apollo Lake)
- **Architecture**: x86_64
- **Cores/Threads**: 2/2
- **Max Frequency**: 2500 MHz
- **L2 Cache**: 1 MB
- **RAM**: 6 GB
- **Memory Type**: DDR3L

## Performance

### CPU
- **Single-Thread**: 467.41 events/sec
- **Multi-Thread**: 836.37 events/sec
- **Scaling Efficiency**: 90%

### Memory
- **Write**: 3,551 MiB/s
- **Read**: 5,441 MiB/s
- **Read/Write Ratio**: 1.5x

## Analysis

- **CPU**: The Celeron J3355 (Apollo Lake, 2016) is a solid mid-range NAS processor. It delivers single-threaded performance that is **3.1 times faster** than the older Bay Trail J1800, showing a significant generational improvement. Its dual-core design is also highly efficient, with **90% multi-thread scaling**. However, like other Celerons, it suffers a large **-60% performance penalty** in 32-bit mode.
- **Memory**: The system uses DDR3L memory, and its performance is adequate for its target market. The read/write ratio of 1.5x indicates a balanced memory subsystem suitable for mixed NAS workloads like file serving and media streaming.

## Key Findings

- A capable mid-range NAS processor that significantly outperforms older Bay Trail models.
- Excellent dual-core scaling efficiency (90%).
- Suffers a heavy performance penalty (-60%) in 32-bit mode.
- A well-balanced system for home and small business NAS workloads.

## Best Use Case

- Home NAS for file storage, backups, and media streaming (Plex/Jellyfin).
- A Docker host for running a moderate number of containerized services.

## Verdict

The Synology DS218+ with its Celeron J3355 is a capable and efficient mid-range NAS. While not as powerful as the newer DS220+, it represents a huge leap over older Bay Trail systems and provides a smooth experience for all common NAS tasks. It's a great choice for users who don't need the absolute best performance but still want a responsive and reliable device.

---
[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)
