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
* TuplDB: 1.8.0
    * Cache size: 44GB
    * DurabilityMode.NO_FLUSH
    * G1GC, -Xmx3g -XX:+UseLargePages -XX:+UseTransparentHugePages

Note regarding the RocksDB cache size: I did notice that a larger cache size improved performance, but eventually the process would consume all the RAM and would be killed by the OS. With 16GB, the tests just barely passed before running out of RAM.

### Random insert performance

For this round of tests, I didn't bother measuring insert performance when starting from an empty database. Older tests examined this and are still valid.
* [RocksDB vs TuplDB on 960 Pro](https://github.com/cojen/TuplDB/wiki/RocksDB-vs-TuplDB-on-960-Pro)
* [RocksDB vs TuplDB on Optane](https://github.com/cojen/TuplDB/wiki/RocksDB-vs-TuplDB-on-Optane)

### Random read performance

To prepare for this test, a fresh database was created with 1 billion sequentially ordered entries. The key size is 8 bytes, and the value size is 100 bytes.

The test measures the performance of transactionally reading one value against a randomly selected key, within a specific range. Initially, the key range is restricted to the first 10 million entries, and the test runs over this range for 10 seconds. The key range is expanded by an additional 10 million entries, tested for 10 seconds, and so on, up to a maximum range of 1 billion entries. Each time the range is expanded, the newly added key range is pre-scanned to populate the cache. The pre-scan time is not included in the test result time.

The entire test was run several times, with 1, 2, 4, 8, and 16 threads. This first chart shows the results for 1 thread. Charts which with more threads have a similar shape, and so they don't need to be included.

![rr_1](https://github.com/cojen/TuplDB/assets/2822640/fb82a8db-dae3-4a99-b405-4922033a0e4d)

TuplDB is much faster than RockDB at reading, but this is to be expected considering that log-structured designs like RockDB are slower than traditional B-Tree designs. TuplDB shows a dip in performance when the key range reaches about 380 million, because the database no longer fits in the cache. A similar dip can be seen with RocksDB, but it occurs sooner because the block cache size needed to be restricted to 16GB.

These next charts show how TuplDB and RocksDB scale as more read threads are added to the test.

![rr_scalability_1](https://github.com/cojen/TuplDB/assets/2822640/cda79b9a-df7b-474d-9843-4e263e67a28b)
![rr_scalability_2](https://github.com/cojen/TuplDB/assets/2822640/2847c11c-eeee-41cd-ab7e-6b4768a22655)

For the first chart, the performance over the 100 to 300 million key range was averaged together. This shows read performance when the entire range of requested entries fits entirely in memory. Both TuplDB and RocksDB scale well with more threads, but TuplDB is much faster overall. The test machine has 8 physical cores and 16 logical cores, which is why the chart has an asterisk with 16 threads.

The second chart is averaging over the 700 to 900 million key range, and so the range of entries doesn't fit in memory. Again, both TuplDB and RocksDB scale well with more threads, but TuplDB is still faster. It should be noted that the performance gap is narrower in this test, but that's because the bottleneck shifted more towards I/O.

### Random scan performance

This test ran with the same database which was prepared for the random read performance test. Like the earlier test, it randomly selects a key over a specific range. The difference is that it transactionally scans over 100 entries using a cursor instead of retrieving a single value.

Like before, the entire test was run several times, with 1, 2, 4, 8, and 16 threads. This first chart shows the results for 1 thread, and charts with more threads have a similar shape, but they aren't shown.

![rs2_1](https://github.com/cojen/TuplDB/assets/2822640/bd56291a-feb9-4912-8f27-4f8bd8c8f8c0)

TuplDB is much faster than RocksDB in this test. As before, both show a dip in performance when the key range reaches about 380 million, because the database no longer fits in the cache. There's no significant dip with RocksDB, suggesting that it has a CPU bottleneck.

These next charts show read scan scalability as more threads are added.

![rs2_scalability_1](https://github.com/cojen/TuplDB/assets/2822640/040c3177-2f67-4f5d-9928-9e2b3fb013d8)
![rs2_scalability_2](https://github.com/cojen/TuplDB/assets/2822640/c7413446-4d26-474b-bb5c-9e6a53e4c969)

TuplDB and RocksDB both scale as threads are added, but TuplDB is always faster. Like the simple read test, the performance gap between the two databases is narrower when the bottleneck shifts more towards I/O.

### Random update performance

The testing continues with the same database, except this time entries are randomly selected and transactionally updated with a new value of the same size (100 bytes). Like before, the entire test was run several times, with 1, 2, 4, 8, and 16 threads.

![ru_1](https://github.com/cojen/TuplDB/assets/2822640/1fe46340-43db-4598-924b-2d85c4b2870f)

This test shows that RocksDB has a clear advantage over TuplDB, but only when the range of updates exceeds the cache size. This is one area in which a log-structured design can out perform a traditional B-Tree, but it's only true when performing unchecked value replacement. A later section examines the performance of read-modify-write operations.

These next charts show update scalability as more threads are added.

![ru_scalability_1](https://github.com/cojen/TuplDB/assets/2822640/658c6ec7-ea14-4b5e-8b60-7407f5273ff2)
![ru_scalability_2](https://github.com/cojen/TuplDB/assets/2822640/790b093f-3ac5-4f5b-86d2-1db0c26f1ba8)

The first chart shows that both TuplDB and RocksDB scale with more threads, but TuplDB is faster when the active range fits in memory. The second chart shows that RocksDB doesn't scale well with more threads. With 4 threads, TuplDB performs better than RocksDB, and it keeps scaling with more threads. RocksDB performance peaks with 4 threads, and it gets slower with more threads.

It's possible that RocksDB needs to perform more background tasks to manage updates, but eventually these tasks get overwhelmed and can't keep up. These next charts suggest that this is likely the case.

![ru_rocks](https://github.com/cojen/TuplDB/assets/2822640/d57db8d0-d512-4359-aa15-077ff4f2d226)

With 1 or 2 threads, update performance is fairly smooth and consistent. The same is true with 4 threads, up to a point (600M). With 8 and 16 threads, update performance is completely chaotic. Compare this to TuplDB's update rate:

![ru_tupl](https://github.com/cojen/TuplDB/assets/2822640/6c2d29aa-98f8-4e8f-b422-514ec4bba6f9)

TuplDB does show some variation in performance with 8 and 16 threads, but it's much less severe than with RocksDB.

### Random read-modify-write performance

This test is similar to the previous update test except it performs read-modify-write style updates. For each transaction, an existing value is selected at random, the first and last bytes of the value are modified, and the value is stored back. With TuplDB, a cursor is used to perform the operation, but not with RocksDB because it doesn't support updatable cursors.

![ru2_1](https://github.com/cojen/TuplDB/assets/2822640/9a7511bb-54d9-42ea-a0c1-074563ccbdb7)

The shape of this chart looks every similar to that of the random read test, and RocksDB performance is dominated by the read operation. Unlike with unchecked updates, log-structured designs aren't able to optimize read-modify-write operations.

These next charts show read-modify-write scalability as more threads are added.

![ru2_scalability_1](https://github.com/cojen/TuplDB/assets/2822640/7464c839-506d-42fd-9a84-1cf957ca65f7)
![ru2_scalability_2](https://github.com/cojen/TuplDB/assets/2822640/610aef2e-1a35-45b7-af91-a6acd2389ee9)

Like with the random read test, TuplDB and RocksDB scale with more threads. In all cases, TuplDB outperforms RocksDB.

### Random mix performance

The random mix test combines scan performance with unchecked update performance. The threads randomly choose to perform a scan of 100 values (90% of the time) or else they do an update. Both operations are transactional.

![rm2_1](https://github.com/cojen/TuplDB/assets/2822640/1c4d753b-68c8-4340-b5b5-3f97d1a2a97d)

The presence of updates doesn't appear to affect the shape of the charts, and the overall performance is similar to the random scan test. For completeness, here's the scalability charts:

![rm2_scalability_1](https://github.com/cojen/TuplDB/assets/2822640/fd36aebb-73e1-41a7-bf9b-37ffb7d428f5)
![rm2_scalability_2](https://github.com/cojen/TuplDB/assets/2822640/8fc29dc4-34f5-4893-acb9-d43e863b21cf)

Again, TuplDB and RocksDB scale with more threads, and TuplDB outperforms RocksDB.

### Conclusions

TuplDB implements a traditional B-Tree, but RocksDB implements a log-structured merge-tree (LSM). Compared to a B-Tree, it's generally assumed that an LSM design is faster at writing, but slower at reading. These tests confirm that, but only for a very specific case. In particular, for unchecked updates, when the active set doesn't fit in memory, and when there are fewer than 4 writing threads.

Applications using a database typically perform more reads than writes, and so in general it doesn't make sense to choose an LSM design over a traditional B-Tree. A write-heavy application which works well with RocksDB would do just as well with TuplDB, as long as the work is being performed by many threads.

One thing this test did not examine is the effects of write amplification. The storage device used was an Optane 3D XPoint SSD, which has unmatched write performance when compared to NAND flash SSDs. Because write performance varies so much among the different NAND flash SSD models, these test results would also vary quite a bit. A write-heavy application which is storing to a low-end SSD might do much better with RocksDB than with TuplDB. However, low-end SSDs tend to be slow at reading too, and RocksDB is always slower than TuplDB when reading.

