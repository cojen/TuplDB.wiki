##  Specify a large cache size

The default cache size is 4MiB (with the default page size), which is good enough for TuplDB to function well enough, but a [larger cache](https://tupl.cojen.org/javadoc/org.cojen.tupl/org/cojen/tupl/DatabaseConfig.html#cacheSize(long)) is usually better.

## Use large OS pages

The cache is allocated using large OS pages (transparent huge pages on Linux), but the JVM can benefit from large pages too. Enable it with `-XX:+UseLargePages -XX:+UseTransparentHugePages`. The latter option is for Linux only.

The operating system requires [special configuration](https://docs.oracle.com/en/java/javase/26/docs/specs/man/java.html#large-pages) to enable large pages, and ZGC requires [additional configuration](https://wiki.openjdk.org/display/zgc/Main#Main-EnablingTransparentHugePagesOnLinux) to ensure that it works effectively.

## Enable Unsafe memory access

TuplDB requires unsafe memory access in order to function, which is provided by the [FFM](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/foreign/package-summary.html) API. Access to it must be enabled with `--enable-native-access=org.cojen.tupl` or `--enable-native-access=ALL-UNNAMED` (if not loaded as a module).

If possible, TuplDB will attempt to bypass the FFM API for improved performance, by using `sun.misc.Unsafe` or `jdk.internal.misc.Unsafe`. To ensure that this works, use `--add-exports java.base/jdk.internal.misc=org.cojen.tupl` or `--add-exports java.base/jdk.internal.misc=ALL-UNNAMED` (if not loaded as a module).

When an [event listener](https://tupl.cojen.org/javadoc/org.cojen.tupl/org/cojen/tupl/DatabaseConfig.html#eventListener(org.cojen.tupl.diag.EventListener)) is configured, a debug message is generated at startup:
 
```
DEBUG: DirectPageOps kind: internal
```

* internal &mdash; is using `jdk.internal.misc.Unsafe`
* sun &mdash; is using `sun.misc.Unsafe`
* ffm &mdash; is using the FFM API

The type can be explicitly specified using a system property: `-Dorg.cojen.tupl.core.DirectPageOpsSelector=internal`.

## Disable G1 GC concurrent refinement

[JEP 522](https://openjdk.org/jeps/522) introduced a performance regression. It causes G1 GC refinement threads to run too frequently, consuming extra CPU resources. As a workaround, use ZGC or use one of these options: `-XX:G1ConcRefinementThreads=0` or `-XX:-G1UseConcRefinement`.

See also: [JDK-8368946](https://bugs.openjdk.org/browse/JDK-8368946)


