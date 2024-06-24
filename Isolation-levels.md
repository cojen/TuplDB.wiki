When using the base API, the [isolation level](https://en.wikipedia.org/wiki/Isolation_(database_systems)) is controlled by the [lock mode](https://tupl.cojen.org/javadoc/org.cojen.tupl/org/cojen/tupl/LockMode.html), which is UPGRADABLE_READ by default. It should be noted that the base API doesn't support the serializable isolation level.

| Lock mode        | Isolation level   | Read lock type | Write lock type |
|------------------|-------------------|----------------|-----------------|
| UPGRADABLE_READ  | Repeatable read   | upgradable     | exclusive       |
| REPEATABLE_READ  | Repeatable read   | shared         | exclusive       |
| READ_COMMITTED   | Read committed    | shared         | exclusive       |
| READ_UNCOMMITTED | Read uncommitted  | none           | exclusive       |
| UNSAFE           |                   | none           | none            |

For all modes except for UNSAFE, writing an entry acquires an exclusive lock, which is held until the transaction (or scope) finishes. If the transaction is null, then it behaves like an UPGRADABLE_READ transaction with auto-commit behavior.

When reading an entry with a repeatable read isolation level, the associated read lock is held until the transaction (or scope) finishes. When updating an entry using the REPEATABLE_READ lock mode, the associated lock might need to be upgraded from a shared lock to an exclusive lock. This is deadlock prone and is [illegal](https://tupl.cojen.org/javadoc/org.cojen.tupl/org/cojen/tupl/IllegalUpgradeException.html) by default, but the [rule](https://tupl.cojen.org/javadoc/org.cojen.tupl/org/cojen/tupl/LockUpgradeRule.html) can be changed to allow the upgrade to succeed under some circumstances.

When using nested transaction scopes, the held locks which were acquired within the scope are promoted to the parent scope only when the scope commits. If the scope is rolled back, all of the locks acquired within the scope are released after undoing any changes. A scope which commits behaves as if the scope wasn't nested, and a scope which rolls back behaves as if it never existed at all.