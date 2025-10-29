# Testing Guide

Instructions for testing sysbench on different systems and collecting benchmark results.

[Back to Home](Home)

---

## Prerequisites

Before you begin, make sure you have:

- ✅ Docker or Podman installed
- ✅ Command-line access to the system you want to test
- ✅ At least 10-15 minutes for the complete test suite
- ✅ Sufficient disk space (2+ GB for I/O tests)

## Quick Start

The fastest way to test your system:

```bash
# Run the default CPU benchmark
docker run --rm pingwinator/sysbench:latest
```

You'll see output like this:

```
CPU speed:
    events per second:   1651.90
```

That's your single-threaded performance!

---

## Complete Test Suite

For a comprehensive benchmark, run all four tests:

### 1. Single-Threaded CPU Test

```bash
docker run --rm pingwinator/sysbench:latest
```

**Record**: `events per second` value

### 2. Multi-Threaded CPU Test

```bash
# Automatically detect CPU count
THREADS=$(nproc)
echo "Testing with $THREADS threads"

docker run --rm --entrypoint /usr/bin/sysbench pingwinator/sysbench:latest \
  cpu --threads=$THREADS --cpu-max-prime=20000 run
```

**Record**: `events per second` value and number of threads used

### 3. Memory Tests

#### Write Performance

```bash
docker run --rm --entrypoint /usr/bin/sysbench pingwinator/sysbench:latest \
  memory --threads=$THREADS --memory-total-size=50G run
```

**Record**: `transferred` value (in MiB/sec)

#### Read Performance

```bash
docker run --rm --entrypoint /usr/bin/sysbench pingwinator/sysbench:latest \
  memory --threads=$THREADS --memory-total-size=50G --memory-oper=read run
```

**Record**: `transferred` value (in MiB/sec)

### 4. I/O Performance Test

```bash
# Create test directory
mkdir -p ~/testfiles

# Run complete I/O test (prepare, run, cleanup)
docker run --rm -v ~/testfiles:/testfiles --entrypoint /bin/bash \
  pingwinator/sysbench:latest -c 'cd /testfiles && \
  /usr/bin/sysbench fileio --file-total-size=2G --file-test-mode=rndrw prepare && \
  /usr/bin/sysbench fileio --file-total-size=2G --file-test-mode=rndrw run && \
  /usr/bin/sysbench fileio --file-total-size=2G cleanup'

# Clean up
rm -rf ~/testfiles
```

**Record**: Read and Write MiB/s from the `Throughput:` section

---

## Collecting System Information

To properly document your results, collect these system details:

### Basic System Info

```bash
# Architecture
uname -m

# Operating System
lsb_release -a
# or
cat /etc/os-release

# CPU details
lscpu

# Memory
free -h
```

### Hardware Model (if available)

```bash
# System manufacturer and model
sudo dmidecode -t system | grep -E "Manufacturer|Product Name"

# Motherboard info
sudo dmidecode -t baseboard | grep -E "Manufacturer|Product Name"

# For Mac
system_profiler SPHardwareDataType
```

### CPU Model Name

```bash
cat /proc/cpuinfo | grep "model name" | head -1
```

---

## Special Cases

### ARMv6 Systems (Raspberry Pi Zero/1)

These systems require a security workaround:

```bash
docker run --rm --security-opt seccomp=unconfined pingwinator/sysbench:latest
```

Use smaller memory size due to limited RAM:

```bash
docker run --rm --security-opt seccomp=unconfined \
  --entrypoint /usr/bin/sysbench pingwinator/sysbench:latest \
  memory --threads=1 --memory-total-size=1G run
```

### Systems with Limited RAM

If you have less than 4GB RAM, reduce the memory test size:

```bash
# Use 10G instead of 50G
docker run --rm --entrypoint /usr/bin/sysbench pingwinator/sysbench:latest \
  memory --threads=$THREADS --memory-total-size=10G run
```

### Docker Permission Issues

If you get "permission denied" errors:

```bash
# Option 1: Add your user to docker group (requires logout/login)
sudo usermod -aG docker $USER

# Option 2: Use sudo
sudo docker run --rm pingwinator/sysbench:latest
```

### Podman Users

Replace `docker` with `podman` in all commands:

```bash
podman run --rm pingwinator/sysbench:latest
```

---

## Reproducibility

All benchmarks use:
- **Docker Image**: `pingwinator/sysbench:latest`
- **Sysbench Version**: 1.0.20
- **Test Duration**: 10 seconds (default)
- **Prime Calculation**: 20,000 (for CPU tests)

This ensures your results are directly comparable to all other systems in the Wiki!

---

## FAQ

**Q: How long does the complete test suite take?**
A: About 10-15 minutes total for all tests.

**Q: Can I test on virtual machines?**
A: Yes, but please note it's virtualized in your submission. Performance will differ from bare metal.

**Q: Do I need to run the I/O test?**
A: It's optional but recommended for complete results.

**Q: My results seem slower than expected. Is something wrong?**
A: Check if your system is under load, throttling due to heat, or running in power-saving mode. Also verify Docker has access to all CPU cores.

---

## Links

- **[Benchmark Index](Benchmark-Index)** - See results from 20+ systems
- **[CPU Benchmarks](CPU_BENCHMARKS)** - Compare CPU performance
- **[Memory Benchmarks](MEMORY_BENCHMARKS)** - Compare memory performance
- **[Wiki Home](Home)** - Back to main page
- **[Main Repository](https://github.com/pingwinator/sysbench)** - Docker image and source code

