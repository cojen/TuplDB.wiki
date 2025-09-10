TuplDB's built-in replication subsystem is a single-master, [Raft-based](https://raft.github.io/) design, with a few key differences explained [later](#differences-from-raft). To create a database with replication support, a [`ReplicatorConfig`](https://tupl.cojen.org/javadoc/org.cojen.tupl/org/cojen/tupl/repl/ReplicatorConfig.html) object must be filled in:

```java
// Semi-unique identifier for the replication group, to
// guard against accidental cross-group pollution.
long groupToken = ...

// Local socket port to listen on.
int localPort = 4501;

// Replication configuration for the primordial group member.
var replConfig = new ReplicatorConfig()
    .groupToken(groupToken)
    .localPort(localPort);
```

Then pass the replication config to the usual [`DatabaseConfig`](https://tupl.cojen.org/javadoc/org.cojen.tupl/org/cojen/tupl/DatabaseConfig.html) object, and open the database:

```java
DatabaseConfig dbConfig = ...

// Enable replication.
dbConfig.replicate(replConfig);

// Enable message logging, through java.util.logging.
dbConfig.eventListener(EventListener.logTo(Logger.getLogger("MyApp")));

// Open the database.
Database db = Database.open(dbConfig);
```
This creates the first group member, which logs messages like so:

```
INFO: REPLICATION: Local member added: NORMAL
INFO: CACHE_INIT: Initializing 239694 cached nodes
INFO: CACHE_INIT: Cache initialization completed in 0.218 seconds
INFO: RECOVERY: Database recovery begin
INFO: RECOVERY: Recovery completed in 0.024 seconds
INFO: REPLICATION: Local member is the leader: term=1, position=0
```

Instead of the usual "redo" log files, "repl" files are created in the base directory:

* /var/lib/tupl/myapp.repl.1.0.0 - first replication log file: term 1, position 0, prev term 0.
* /var/lib/tupl/myapp.repl.group - text file containing group membership
* /var/lib/tupl/myapp.repl - binary replication metadata file

Additional members must be configured with one or more "seeds". Once joined, the seeds aren't necessary anymore.

```java
// Add the known primordial member as a seed.
replConfig.addSeed("firsthost", port);
```

```
INFO: REPLICATION: Remote member added: firsthost:4501, NORMAL
INFO: REPLICATION: Local member added: OBSERVER
INFO: REPLICATION: Receiving snapshot: 3,371,008 bytes from firsthost:4501
INFO: REPLICATION: Remote member is the leader: firsthost:4501, term=1
INFO: CACHE_INIT: Initializing 239694 cached nodes
INFO: CACHE_INIT: Cache initialization completed in 0.268 seconds
INFO: RECOVERY: Database recovery begin
INFO: RECOVERY: Loading undo logs
INFO: RECOVERY: Recovery completed in 0.052 seconds
INFO: REPLICATION: Local member role changed: OBSERVER to NORMAL
```

Only the leader can succeed in writing to the database. Writing to a replica causes an [`UnmodifableReplicaException`](https://tupl.cojen.org/javadoc/org.cojen.tupl/org/cojen/tupl/UnmodifiableReplicaException.html) to be thrown, rolling back the transaction.

# Removing group members

First deactivate the group member, and then run the [`RemoveMember`](https://tupl.cojen.org/javadoc/org.cojen.tupl/org/cojen/tupl/repl/RemoveMember.html) tool.

# Reconfiguration

If a database was initially configured without replication, it can be converted by cleanly shutting down, and then reopening it with replication enabled. If no shutdown is performed, and exception is thrown when opening the database:

```
org.cojen.tupl.DatabaseException: Database is currently configured without a replicator.
  Conversion isn't possible when redo log files exist. A clean shutdown is required.
```

Strictly speaking, a clean shutdown isn't required. All of the `redo` log files can be simply deleted instead. Unfortunately, this rolls back any transactions recorded in the log. The log file can be inspected by running the `org.cojen.tupl.core.RedoEventPrinter` tool, passing in the base file name and the redo log number. Here's what it prints for an effectively empty log, which can be safely deleted:

```
Redo timestamp: 2025-09-07T03:44:24.724Z
Redo reset
Redo shutdown: 2025-09-07T03:44:26.025Z
```

Disabling replication requires a different procedure, and a clean shutdown is still recommended. If only the configuration is changed, an exception is thrown when opening the database:

```
org.cojen.tupl.DatabaseException: Database must be configured with a replicator, identified by...
```

All of the `repl` files must be deleted, and then a signaling `redo` log file must be created:

```
rm mydb.repl.*
touch mydb.redo.0
```

This signals the intent to open without replication. When the database is opened, the signaling `redo` log file is replaced with the correct one.


# Differences from Raft

* Not strictly durable except during elections and membership changes.
* Native data processing is stream-oriented, not message-oriented.
* Data replication burden is shared by all group members.

Raft requires that all changes must be durable before they are replicated. This ensures that when consensus is reached, a majority of hosts would need to completely fail for a change to potentially roll back. TuplDB's replication system by default only requires that a majority have reached consensus in volatile-memory only. If a majority of hosts are restarted within a short period of time (a few seconds), some committed changes might roll back. The trade-off is an increase in performance, by an order of magnitude. Changes become truly durable following a checkpoint or a [`sync`](https://tupl.cojen.org/javadoc/org.cojen.tupl/org/cojen/tupl/Database.html#sync()), and checkpoints run automatically once a second by default.

During elections and membership changes, TuplDB's replication system follows strict durability rules as per the Raft specification. Term and membership changes are infrequent but critical, and so relaxing durability of these events offers no benefit.

Raft describes a replication log consisting of indexed variable-length messages. TuplDB replicates messages in a stream-oriented fashion, which in way means that all messages are only one byte in length. Replication is performed in batches of bytes, typical of stream-oriented designs. This design merely simplifies how the log is encoded, and it also improves performance. Applications which use the replication system directly without a database do have a [message-oriented](https://tupl.cojen.org/javadoc/org.cojen.tupl/org/cojen/tupl/repl/MessageReplicator.html) option available, which is layered over the [stream-oriented](https://tupl.cojen.org/javadoc/org.cojen.tupl/org/cojen/tupl/repl/StreamReplicator.html) system.

In Raft, all changes must flow from the leader, and in a strict sequential order. If a replica is missing any data, Raft requires that the leader backtrack one message at a time until the replica can get caught up. This approach is simple, although not terribly efficient. In TuplDB, replicas discover that they're missing data, and then they request it from any available peers. In the meantime, any new messages arriving from the leader are accepted (out of order), but they aren't applied until after the gaps in the log are filled in.

