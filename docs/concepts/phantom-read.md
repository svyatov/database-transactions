---
description: A phantom read is running the same range query twice and getting new rows. Definition, interleaving diagram, why it differs from a non-repeatable read, and how PostgreSQL and MySQL handle phantoms at each isolation level.
---

# Phantom read

A _phantom read_ is running the same _range query_ twice inside one transaction and getting
a changed matching set because another transaction committed an insert, deletion, or predicate-changing update. A changed value in a row already read is the related [non-repeatable read](/concepts/non-repeatable-read). The existing illustration below uses an insert.

```timeline
Session A: BEGIN
Session A: SELECT count(*) WHERE amount > 100 → 2
Session B: INSERT INTO orders (amount) VALUES (150)
Session B: COMMIT
Session A: SELECT count(*) WHERE amount > 100 → 3 ← a phantom row appeared
Session A: COMMIT
```

This is an illustrative timeline. The linked Scenario contains the executed setup and assertions.

The distinction matters because phantoms are about _predicates_, not rows: you can lock
every row you read and still get phantoms, because the new row didn't exist to be locked.
That's why the SQL standard treats them as a separate, harder anomaly (Adya's _PMP_,
predicate-many-preceders), and why the standard's REPEATABLE READ is allowed to permit them.

## Who prevents it

| Level           | SQL standard | PostgreSQL                                                                                                                | MySQL (InnoDB)                                                                                                                                                                                                   |
| --------------- | ------------ | ------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| READ COMMITTED  | permitted    | **happens** ([proof](/postgres/02-isolation/read-committed#phantoms))                                                     | **happens** ([proof](/mysql/02-isolation/read-committed#phantoms))                                                                                                                                               |
| REPEATABLE READ | _permitted_  | prevented, stronger than the standard requires ([proof](/postgres/02-isolation/repeatable-read#one-snapshot-no-phantoms)) | prevented for plain SELECTs ([proof](/mysql/02-isolation/repeatable-read#one-snapshot-no-phantoms)); [current reads see phantoms](/mysql/02-isolation/repeatable-read#current-reads-punch-holes-in-the-snapshot) |
| SERIALIZABLE    | prevented    | prevented                                                                                                                 | prevented                                                                                                                                                                                                        |

Both engines exclude later concurrent commits from REPEATABLE READ consistent SELECTs in one transaction, plus their own writes. This is not a frozen view for every operation. InnoDB current DML can reach post-snapshot rows; [gap locks](/mysql/03-locking/gap-locks) depend on the query, index, and level. PostgreSQL changing/locking commands have a [changed-target conflict rule](/postgres/02-isolation/repeatable-read#the-write-conflict-sqlstate-40001). The SERIALIZABLE table exclusions use [contracts and marked derivations](/concepts/anomalies-by-engine), not new executions here.

## Related anomalies

- [Non-repeatable read](/concepts/non-repeatable-read), the row-level version: same row,
  different data.
- [Write skew](/concepts/write-skew), the predicate problem's evil twin on the _write_ side:
  two transactions each check a predicate, then jointly falsify it.

## See it happen

- [PostgreSQL: Repeatable Read](/postgres/02-isolation/repeatable-read), one snapshot, no
  phantoms, and the `40001` price tag
- [MySQL: Repeatable Read](/mysql/02-isolation/repeatable-read), the snapshot, the current
  reads that punch holes in it, and the predicate variant of read skew
