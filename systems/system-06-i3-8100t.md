# System 6: Intel Core i3-8100T

[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)

---

## Specifications

- **Board/Platform**: Lenovo ThinkCentre M720q Tiny
- **Processor**: Intel Core i3-8100T (Coffee Lake)
- **Architecture**: x86_64
- **Cores/Threads**: 4/4
- **Max Frequency**: 3100 MHz
- **L3 Cache**: 6 MB
- **RAM**: 16 GB
- **Memory Type**: DDR4-2666

## Performance

### CPU
- **Single-Thread**: 398.65 events/sec
- **Multi-Thread**: 1,590.39 events/sec
- **Scaling Efficiency**: 99%

### Memory
- **Write**: 7,824 MiB/s
- **Read**: 25,138 MiB/s
- **Read/Write Ratio**: 3.2x

## Analysis

- **CPU**: The i3-8100T from the 8th Gen Coffee Lake family (2018) is a strong performer, showcasing the benefits of a mature architecture. It achieves near-perfect **99% multi-thread scaling efficiency** due to its homogeneous quad-core design, with an exceptionally even event distribution (±11). This demonstrates that simple, identical core designs scale more predictably than complex hybrid ones.
- **Memory**: This tiny form factor PC delivers excellent memory performance. Its read speed (24.5 GB/s) is exceptional for its class, matching the much newer Pentium N6005. The high 3.2x read/write ratio indicates that its 6MB L3 cache is being used very effectively to accelerate read operations.

## Key Findings

- **Perfect multi-thread scaling (99%)** on a homogeneous quad-core design.
- Excellent memory read performance for its form factor, thanks to a mature architecture and effective L3 cache.
- A great balance of size, power consumption, and performance.
- Demonstrates that older, mature architectures can provide extremely predictable scaling.

## Best Use Case

- Small form factor home servers or NAS.
- Kubernetes or Docker Swarm nodes.
- Compact desktop workstations.
- Any environment where space and power are at a premium but reliable performance is required.

## Verdict

The Core i3-8100T is an impressive processor that packs a significant punch in a tiny, power-efficient package. Its perfect multi-thread scaling and strong memory performance make it an ideal choice for compact server and desktop applications where predictable performance is paramount.

---
[Back to Index](../Benchmark-Index) | [Summary](../SUMMARY)
