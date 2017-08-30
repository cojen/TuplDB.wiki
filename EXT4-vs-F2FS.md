Here's a simple performance comparison between EXT4 and F2FS. Before each test, the file system was freshly formatted. The test inserted random keys into a new database, as quickly as possible, with no transactions. The file wasn't striped.

* Threads: 16
* Key: 8 bytes
* Value: 0 bytes
* RAM: 16GB
* Storage: Samsung 960 Pro 512GB
* Kernel: 4.10.0-33

![EXT4 vs F2FS](http://tupl.cojen.org/ext4_vs_f2fs.png)

The first kink in the graph at about 1 billion records is when RAM was exhausted. For several hours F2FS outpaced EXT4, but something odd happens at 2.75 billion records. F2FS performance drops quite a bit and never recovers. Perhaps the file system needed to do aggressive cleanup that wasn't necessary when it was freshly created? It should also be noted that by the end of the F2FS test, the drive was less than 10% full.