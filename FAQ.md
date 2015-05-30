## Q: What durability guarantees does Tupl offer?

A: Tupl follows a copy-on-write design, with periodic checkpoints. This ensures that the database will not become corrupt due to an unexpected crash or power failure. All changes made up to the last checkpoint are guaranteed to be durable, as well as everything recovered from the redo log. The [DurabilityMode](http://cojen.github.io/Tupl/javadoc/org/cojen/tupl/DurabilityMode.html) controls how changes are written to the redo log.

## Q: How can I perform non-transactional writes?

A: Pass [Transaction.BOGUS] (http://cojen.github.io/Tupl/javadoc/org/cojen/tupl/Transaction.html#BOGUS) to any parameter that accepts a Transaction instance. Passing null is not the same &mdash; it specifies an auto-commit transaction, which generates redo log entries. Non-transactional writes can be safely performed without risking database corruption, but checkpoints are required for the writes to become durable. By default, checkpoints are performed automatically every 1 to 60 seconds.

## Q: How can I perform bulk record insertion into an index?

A: Records should be ordered by key, and then use the [`findNearby`] (http://cojen.github.io/Tupl/javadoc/org/cojen/tupl/Cursor.html#findNearby%28byte[]%29) method as follows:

    Index ix = ...
    // For best performance, inserts are non-transactional.
    Cursor fill = ix.newCursor(Transaction.BOGUS);
    try {
        while (more records to insert) {
            byte[] key = ...
            byte[] value = ...
            fill.findNearby(key);
            fill.store(value);
        }
    } finally {
        fill.reset();
    }
    // Ensure that all non-transactional changes are committed.
    db.checkpoint();

By using the `findNearby` method, the search cost to find the next ordered key is effectively nothing. If the records to insert are only mostly ordered, `findNearby` still works properly, but not optimally. For randomly ordered records, the regular [`find`] (http://cojen.github.io/Tupl/javadoc/org/cojen/tupl/Cursor.html#find%28byte[]%29) method should be used instead, but it will perform much more slowly than with ordered records.

