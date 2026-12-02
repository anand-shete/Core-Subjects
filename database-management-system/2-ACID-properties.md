# ACID

[ACID properties](https://www.youtube.com/watch?v=GAe5oB742dw) are the non-negotiable safety rules that Relational Databases (like SQL) use to guarantee that data remains accurate, even when things go wrong (like a power outage or a crash)

## Atomicity

A transaction involves multiple steps. Atomicity guarantees that **either every single step succeeds, or none of them do.**

- **The Mechanism**: Databases use a Transaction Log (or Undo Log). If the transaction completes → It writes a `COMMIT` flag. If it crashes halfway → On restart, the database checks the log, sees no `COMMIT`, and reverses (rolls back) any changes made. Example

1. You transfer `$100` to a friend.
2. Debit `$100` from your account.
3. Credit `$100` to their account.

- If the power goes out after step 1 but before step 2, Atomicity ensures the `$100` reappears in your account. The money doesn't just vanish.

## Consistency

The database must strictly follow all defined rules (constraints, cascades, triggers). If a transaction tries to break a rule, the database blocks it. This ensures the **database transitions from one valid state to another valid state**. Example

1. The database has a rule: `Account_Balance >= 0`.
2. You have `$50` but try to transfer `$100`. The database calculates the result would be `-$50`, sees this violates the rule, and aborts the transaction immediately.

> Consistency is the only ACID property that is also the responsibility of the application developer (you must write the rules), whereas the others are handled automatically by the database engine.

## Isolation

Isolation ensures that concurrent transactions run independently without interfering with one another. Intermediate changes stay hidden until committed.

## Durability

Once the database says Success(commit), that data is saved forever. Even if the server creates a fire or the power plug is pulled 1 millisecond later, the data must survive. Commit in this context is after the database wrote operation to hard disk.

- **Write-Ahead Logging (WAL) Mechanism**: Writing to the hard disk is slow. So, databases first quickly append the change to a log file which is very fast.
- Only after the log is safe on disk, the database confirm Success to the user.
- The actual heavy data tables are updated later in the background. If the power fails, the database reads the WAL on reboot to replay and restore the data. Example:

1. You buy a flight ticket. The screen says Confirmed.
2. The server crashes immediately.
3. When it restarts, your seat is still booked because the transaction log captured it before the crash occurred.

> All these ACID properties applies to a single database instance only.
