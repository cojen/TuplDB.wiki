Test test compares the performance of RockDB to Tupl, in the same fashion as the [RocksDB vs Tupl on Optane](https://github.com/cojen/Tupl/wiki/RocksDB-vs-Tupl-on-Optane) test. The difference is that a Samsung 960 Pro SSD is used instead of an Intel Optane 900P. The RocksDB configuration is the same.

* Compression type: no compression
* Compaction style: level
* Write buffer size: 64MiB
* Max write buffer number: 3
* Max background compactions: 16
* Level 0 file num compaction trigger: 8
* Level 0 slowdown writes trigger: 17
* Num levels: 4
* Max bytes for base level: 512MiB
* Max bytes for level multiplier: 8
* Block cache size: 8GiB

For both the RocksDB and Tupl tests, 16 threads were inserting records in a random order, using an 8 byte key. RocksDB stored to the EXT4 file system, but Tupl was configured to write to the 960 Pro drive as a block device, using direct I/O. RocksDB doesn't have an option to write directly to the block device. The Tupl redo log does depend on a file system, and a smaller EXT4 partition was created on the 960 Pro drive for the redo logs. Before running each test, the SSD was [trimmed](https://en.wikipedia.org/wiki/Trim_(computing)).

* RAM: 16GB
* Storage: Samsung 960 Pro 512GB
* CPU: Ryzen 7 1700
* Kernel: 4.13.0-38

This first test shows the maximum insert rate achieved compared to the total number of records which have been inserted. The horizontal axis essentially shows time, but not in a linear fashion. The total record size is about 128 bytes, excluding any encoding overhead.

![](https://github.com/cojen/Tupl/blob/master/docs/960pro-v120.svg)

It should be clear from these results that RocksDB outperforms Tupl for most of the test, but the Tupl insert rate is much less erratic. Once the database reaches ~256GB in size, RockDB and Tupl insert at the same rate.

The next test is the same except the record size is doubled, to 256 bytes. The total number of records inserted is half as much (~1.1 billion) to match the total overall database size.

![](https://github.com/cojen/Tupl/blob/master/docs/960pro-v248.svg)

RocksDB initially inserts at a faster rate, but Tupl overtakes it as the database gets larger. It seems that the crossover occurs earlier, when the database reaches ~200GB, at which point Tupl outperforms RocksDB. The next test doubled the record size again, and the crossover occurs even earlier, when the database is ~128GB in size.

![](https://github.com/cojen/Tupl/blob/master/docs/960pro-v500.svg)

Also see the [RocksDB vs Tupl counters](https://github.com/cojen/Tupl/wiki/RocksDB-vs-Tupl-counters) test, which compares Tupl on the 960 Pro to RocksDB on the much faster Optane drive. At this time, no counters test data exists for RocksDB on the 960 Pro, because the test would likely take at least three weeks to complete.
