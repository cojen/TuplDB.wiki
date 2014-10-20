Lies, damn lies, and benchmarks. Here's a simple one that compares the performance of Tupl to LMDB. LMDB is a memory mapped database, limited to at most one writable transaction at any time. The LDMB [results](http://symas.com/mdb/inmem/scaling.html) pages provides comparisons to many database engines, which makes it possible to rank Tupl among them.

Rather than running the benchmark on a machine with a ton of RAM and CPU cores, I ran it on a relatively weak machine. This ensures that I/O activity is considered -- Tupl is not designed as a pure RAM database.

The test filled a database with 100M entries, mapping 16 byte keys to 100 byte values. A writer thread updates existing entries as quickly as possible, randomly selected. Concurrently, one or more threads randomly read entries as quickly as possible.

    CPU        2 * AMD Athlon(tm) X2 Dual Core Processor 3250e
    CPUCache   512 KB
    RAM        4 GB
    Storage    Intel SSD 320 120GB

* LMDB fill duration: 201 seconds
* Tupl fill duration: 208 seconds

| Reader threads | Write throughput<br>(writes per second) | Read throughput<br>(reads per second) |
|:---------------|:-----------------|:----------------|
| 1              | LMDB: 3064<br>Tupl: 2909<br>Tupl no txn: 3203 | LMDB: 3614<br>Tupl: 3032<br>Tupl no txn: 3306 |
| 2              | LMDB: 3074<br>Tupl: 2769<br>Tupl no txn: 3025 | LMDB: 6712<br>Tupl: 5757<br>Tupl no txn: 6230 |
| 4              | LMDB: 2582<br>Tupl: 2444<br>Tupl no txn: 2648 | LMDB: 12173<br>Tupl: 10316<br>Tupl no txn: 11060 |
| 8              | LMDB: 1798<br>Tupl: 1884<br>Tupl no txn: 2060 | LMDB: 20302<br>Tupl: 16761<br>Tupl no txn: 17908 |
| 16             | LMDB: 1056<br>Tupl: 1137<br>Tupl no txn: 1290 | LMDB: 26231<br>Tupl: 24350<br>Tupl no txn: 24961 |
| 32             | LMDB: 512<br>Tupl: 730<br>Tupl no txn: 809 | LMDB: 31560<br>Tupl: 26932<br>Tupl no txn: 28732 |
| 64             | LMDB: 212<br>Tupl: 332<br>Tupl no txn: 365 | LMDB: 34589<br>Tupl: 27423<br>Tupl no txn: 28382 |

