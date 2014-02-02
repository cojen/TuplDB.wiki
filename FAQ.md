## Q: How can I perform bulk record insertion into an index?

A: Records should be ordered by key, and then use the `findNearby` method as follows:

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

By using the `findNearby` method, the search cost to find the next ordered key is effectively nothing. If the records to insert are only mostly ordered, `findNearby` still works properly, but not optimally. For randomly ordered records, the regular `find` method should be used instead, but it will perform much more slowly than with ordered records.

