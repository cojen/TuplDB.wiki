Test setup:

* RAM: 48GB
* Storage: Intel Optane SSD 900P 480GB
* CPU: Ryzen 7 1700
    * 8 physical cores, 16 logical cores
* Kernel: 5.4.0-169
* File system: ext4
* RocksDB JNI: 8.8.1
    * Compression type: NO_COMPRESSION
    * Compaction style: LEVEL
    * Write buffer size: 64MiB
    * Max write buffer number: 3
    * Target file size base: 64MiB
    * Level 0 file num compaction trigger: 8 
    * Level 0 slowdown writes trigger: 17
    * Level 0 stop writes trigger: 24
    * Num levels: 4
    * Max bytes for level base: 512MiB
    * Max bytes for level multiplier: 8
    * Background threads: 16
    * Block cache: LRU cache 16GB (recommended to be ⅓ the size of total RAM)
    * Cache index and filter blocks: true
* Tupl: 1.8.0
    * Cache size: 44GB
    * DurabilityMode.NO_REDO

Note regarding RocksDB cache size: I did notice that a larger cache size improved performance, but eventually the process would consume all the RAM and would be killed by the OS. With 16GB, the tests just barely passed before running out of RAM.

### Random insert performance

For this round of tests, I didn't bother measuring insert performance when starting from an empty database. Older tests examined this and are still valid.
* [RocksDB vs Tupl on 960 Pro](https://github.com/cojen/Tupl/wiki/RocksDB-vs-Tupl-on-960-Pro)
* [RocksDB vs Tupl on Optane](https://github.com/cojen/Tupl/wiki/RocksDB-vs-Tupl-on-Optane)

### Random read performance


To prepare for this test, a fresh database was created with 1 billion sequentially ordered entries. The key size is 8 bytes, and the value size is 100 bytes.

The test measures the performance of transactionally reading one value against a randomly selected key, within a specific range. Initially, the key range is restricted to the first 10 million entries, and the test runs over this range for 10 seconds. The key range is expanded by an additional 10 million entries, tested for 10 seconds, and so on, up to a maximum range of 1 billion entries. Each time the range is expanded, the newly added key range is pre-scanned to populate the cache. The pre-scan time is not included in the test result time.

The entire test was run several times, with 1, 2, 4, 8, and 16 threads. This first chart shows the results for 1 thread. Charts which with more threads have a similar shape, and so they don't need to be included.

![rr_1](https://github.com/cojen/Tupl/assets/2822640/fb82a8db-dae3-4a99-b405-4922033a0e4d)

Tupl is much faster than RockDB at reading, but this is to be expected considering that log-structured designs like RockDB are slower than traditional B-Tree designs. Tupl shows a dip in performance when the key range reaches about 380 million, because the database no longer fits in the cache. A similar dip can be seen with RocksDB, but it occurs sooner because the block cache size need to be restricted to 16GB.

These next charts show how Tupl and RocksDB scale as more read threads are added to the test.

![rr_scalability_1](https://github.com/cojen/Tupl/assets/2822640/cda79b9a-df7b-474d-9843-4e263e67a28b)
![rr_scalability_2](https://github.com/cojen/Tupl/assets/2822640/2847c11c-eeee-41cd-ab7e-6b4768a22655)

For the first chart, the performance over the 100 to 300 million key range was averaged together. This shows read performance when the entire range of requested entries fits entirely in memory. Both Tupl and RocksDB scale well with more threads, but Tupl is much faster overall. The test machine has 8 physical cores and 16 logical cores, which is why the chart has an asterisk with 16 threads.

The second chart is averaging over the 700 to 900 million key range, and so the range of entries doesn't fit in memory. Again, both Tupl and RocksDB scale well with more threads, but Tupl is still faster. It should be noted that the performance gap is narrower in this test, but that's because the bottleneck shifted more towards I/O.

### Random scan performance

TBD

### Random update performance

TBD

### Random read-modify-write performance

TBD

### Random mix performance

TBD

### Conclusions

TBD
