# The implementation of Recovery

## Introduction

  In the last project, we implemented a lock table for concurrent control. Through this, Consistency and Isolation among ACID properties were strengthened. Now, the remaining Atomicity and Durability must be strengthened. Atomicity is simply 'All or Nothing'. If an unexpected situation occurs in the middle and the DBMS is terminated, the modifications of uncommitted transaction  should not remain in the database. Durability means that if the transaction is normally committed, the modifications made by the transaction must be preserved in the database. To strengthen these two properties, we have to leave a log. In this project, three-pass recovery was implemented through logging.

## Project6 - Log Manager

### No force & Steal policy and Write Ahead Logging (WAL)

---

The reason why we need logging in this project is because we use No force and Steal policy. No force and steal policy are as follows.

- No force: force is to flush all the modifications made by the transaction before the transaction is committed to the database disk. Using this, durability can be provided without REDO logging, but performance deteriorates. No force is only flushed when the buffer page is eviction, which may not be reflected in the database even if the transaction is normally committed. Therefore, REDO logging is required for this.
- Steal: No steal means not to evict the buffer page modified by the transaction that has not yet been committed. This does not require UNDO logging because modifications of uncommitted transaciton will not be reflected in the database when a crash occurs. This also has poor performance. In contrast, Steal allows eviction, UNDO logging is required.

And before the buffer page is flushed to the disk, we will use Write Ahead Logging (WAL), which flushes everything in the log buffer to the disk.

### Three-pass recovery based on ARIES

---

- Analysis : Open the log file and analyze it, and in this step, find Winner or Loser transaction. Winner is normally abort or committed transaction, and loser is a transaction that has not ended normally.
- Redo : According to the ARIES algorithm, redo is performed for both winner and loser. This is to return to the database state when a crash occurs. If Redo is required, the record should be changed to the member variable new_img in update_log_t.
- Undo : After Redo is over, it is a step of rolling back the elements modified by the loser. In this case, a compensation log entry must be created. The reason for making the compensation log entry is to make aborted transaction a winner. In the next recovery, the redo for the rollback of this transaction can proceed through the compensation log entry.

## Detail Recovery process