# I/O Benchmark Results

[Back to Index](Benchmark-Index) | [Summary](SUMMARY)

This document is intended to detail I/O performance benchmarks.

---

## File I/O Performance

**Test Commands:**
```bash
# Prepare test files
docker run --rm -v $(pwd)/testfiles:/testfiles \
  --entrypoint /usr/bin/sysbench pingwinator/sysbench:latest \
  fileio --file-total-size=2G --file-test-mode=rndrw prepare

# Run random read/write test
docker run --rm -v $(pwd)/testfiles:/testfiles \
  --entrypoint /usr/bin/sysbench pingwinator/sysbench:latest \
  fileio --file-total-size=2G --file-test-mode=rndrw run

# Cleanup
docker run --rm -v $(pwd)/testfiles:/testfiles \
  --entrypoint /usr/bin/sysbench pingwinator/sysbench:latest \
  fileio --file-total-size=2G cleanup
```

### Results

*No comprehensive I/O benchmark results are available at this time.*

The only data point available is for **System 21 (Fujitsu ESPRIMO Q920)**:
- Read: 1,683.45 MiB/s
- Write: 1,122.30 MiB/s

A full comparison across all systems will be added in a future update.

---
[Back to Index](Benchmark-Index) | [Summary](SUMMARY)
