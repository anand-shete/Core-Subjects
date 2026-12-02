# Isolation

Isolation ensures that concurrent transactions run independently without interfering with one another. Intermediate changes stay hidden until committed.

### Three Anomalies

#### 1. Dirty Read

Dirty reads happen when data is changed by another transaction that is **uncommitted**.

- Transaction 1 updates a row but has not committed yet.
- Transaction 2 reads the uncommitted data.
- Transaction 1 crashes and rolls back.
- Transaction 2 just read data that never existed.

#### 2. Non-Repeatable Read

Non-repeatable reads occur when transaction reads same data twice and gets different results each time because another transaction **comitted**.

- Transaction 1 reads a row.
- Transaction 2 updates that exact same row and commits.
- Transaction 1 reads the row again in the same session, and the data has changed.

#### 3. Phantom Read

Transactions re-runs a query and gets different results each time because another transaction **inserts or deletes rows** that matched search criteria.

- Transaction 1 queries a range of rows matching a condition.
- Transaction 2 inserts a brand new row that fits that condition and commits.
- Transaction 1 runs the same query again, and a new phantom row suddenly appears.

### Prevent Anomalies

#### 1. Locking (The Overprotective Security Guard)

The traditional way to prevent anomalies is to make transactions lock the data they are using so nobody else can mess with it. There are two main types of locks:

1. **Shared Locks (Read Locks)**: Many transactions can read the same row at the same time, but nobody can change it until they are all done.
2. **Exclusive Locks (Write Locks)**: Only one transaction can touch the row. No one else can read it, and no one else can write to it. They must wait in line.

> Locks massively slows down your app. If 1,000 users are trying to update things at once, they all queue up, leading to timeouts and lag.

#### 2. Multi Version Concurrency Control

Instead of locking rows and making readers wait for writers, the database creates a new version (snapshot) of the row every time it is modified.

1. **Prevents Dirty Reads**: When Transaction A edits a row, it creates a Draft Version V2. Transaction B comes along to read. The database looks at V2, sees it isn't committed yet, and automatically routes Transaction B to read the old, safe V1 version from the past.
2. **Prevents Non-Repeatable Reads (Repeatable Read Level)**: The moment your transaction starts, the database takes a mental snapshot of the entire database state at that exact millisecond. Even if 100 other users edit and commit changes to those rows, your transaction continues to read from its personal snapshot. Time stands still for you.

> MVCC consumes more storage space (disk and RAM) because the database has to hold onto old versions of rows until old transactions finish. (PostgreSQL has a background process called `VACUUM` that constantly cleans up these dead old versions!).

### Four Isolation Levels

Stricter isolation means fewer errors but slower performance. Below table shows consistency from highest to lowest.

| Isolation Level      | Description                                                       | Possible Anomalies (Yes)                      | Locking Strategy                                                                                                                              |
| -------------------- | ----------------------------------------------------------------- | --------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **Read Uncommitted** | You can read data currently being edited by someone else.         | Dirty Read, Non-repeatable read, Phantom read | **Read**: No lock aqquired; **Write**: No lock aqquired                                                                                       |
| **Read Committed**   | You can only read data after it is saved. (Default for most DBs). | Non-Repeatable Read, Phantom read             | **Read**: Shared Lock aqquired and released after Read is complete; **Write**: Exclusive Lock aqquired and keep till end of transaction       |
| **Repeatable Read**  | Once you read a row, it stays locked/same for your whole session. | Phantom Read                                  | **Read**: Shared lock aqquired and released at end of transaction; **Write**: Exclusive lock aqquired and released only at end of transaction |
| **Serializable**     | Transactions run one after another, as if in a single line.       | No anomalies, but slow performance            | Same as repeatable read locking strategy + apply range lock and lock is released only at end of the transaction                               |

> PostgreSQL uses Multi-Version Concurrency Control (MVCC) along with row-level locking and a default isolation level Read Committed to manage simultaneous edits safely.
