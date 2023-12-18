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

TBD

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
