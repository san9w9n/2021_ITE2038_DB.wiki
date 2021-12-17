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

### `init_db()`

---

- When the `init_db()` API is first called, the header_log is first read. The header_log used the first 12 bytes of the log file to store last_trx_id, which was last used by DBMS, and record the last offset of the log file.
- If the log file was first created, create a new header_log and save it to the file.
- If the flushed_LSN of the header_log is 12, recovery is omitted because recovery does not currently need to be performed. last_trx_id is recorded to use the trx_id after the last used trx_id.
- If recovery is over, flush all log buffers, and flush all dirty frames. Therefore, when recovery ends normally, all logs except the header log are eliminated by using ftruncate() because the current logs is no longer needed.

### Analysis pass

---

1. Read in order from the next log of the header log.
   - If the type of log is BEGIN, put the corresponding trx_id in the loser set and the corresponding transaction in the loser_trx.
   - If the type of log is COMMIT or ROLLBACK, this transaction is a winner because it is a transaction that has successfully completed its work. Therefore, erase it from the loser set and loser_trx and put it in the winner set.
   - If the type of log is UPDATE or COMPENSATE, it modifies the last_LSN of the loser_trx. This last_LSN is a member variable that is later required for undo operations.
2. If the LSN is less than the flushed LSN, it returns to 1. Otherwise, Analysis pass ends.

### Redo pass

---

1. Read in order from the next log of the header log.
2. When the type of log is UPDATE or COMPENSATE.
   - The page of the corresponding table is read from buffer.
   - If the page→LSN is less than the LSN of the log, redo is performed, otherwise consider-redo is performed.
3. If the LSN that should be read now is less than the flushed LSN, it returns to 1. Otherwise, redo pass ends.

### Undo pass

---

1. Put the last_LSN of the transactions in the loser_trx_map into the priority queue.
2. If the priority queue is empty, move to 9.
3. Pop the largest LSN in the priority queue.
4. Read the log corresponding to the LSN from the file.
5. If the type of log is BEGIN, a rollback log is issued.
6. If the type of log is COMPENSATE, It does not need to undo, so follow the prev_LSN to find the UPDATE log or BEGIN log and put the LSN of the log into the priority queue.
7. When the type of log is UPDATE.
   - If the previous log of this log is an update log, then next_undo_LSN is set to the corresponding LSN, otherwise set to 0.
   - If the page→LSN is less than the LSN of the log, move to 8.
   - After issuing the compensate log, proceed undo.
   - If the next_undo_LSN is 0, issue a rollback log, otherwise put the next_undo_LSN into the priority queue.
8. Move to 2.
9. Undo pass ends.

## Changes from the existing project

### Buffer manager

---

In the existing `buffer_read_page()`, the page latch could only be caught when the page latch was unlocked, so we had to wait for another transaction to release the page latch. However, there was a problem that occurred here. In this state, the buffer pool latch is held, so the buffer pool latch is held continuously while waiting for another transaction. Therefore, no one can access the buffer pool. Therefore, the logic of the buffer_read_page API was changed.

1. Hold the buffer pool latch.

2. If the latch of the page is held, release the buffer pool latch and return to 1. Otherwise, go to number 3.

3. Hold the page latch, and make the state of the page LOCKED.

4. After that, return the address of the page.

### `db_find()` and `db_update()`

---

When it was confirmed that the record existed, the page latch was released and `lock_acquire()` was called without holding the page latch. However, this can lead to a problem in which the record found disappears. For this reason, the page latch must be held continuously until the two APIs are terminated. However, among the problems that may occur at this time, if a conflict occurs inside `lock_acquire()` and the transaction has to wait, wait while holding the page latch should not be performed. Therefore, it was changed to the following order.

1. Call the `lock_acquire()` API while holding the page latch.

2. Hold the lock table latch.

3. Find the conflict. If there is no conflict, move to 7.

4. Since a conflict has occurred, release the page latch and wait.

5. When transaction wake up, release the lock table latch, then hold the page latch.

6. Hold the lock table latch again and return to number 3.

7. Return the buffer frame index.

## Execution screen

### Normal recovery

---
   - [Normal recovery](https://hconnect.hanyang.ac.kr/2021_ite2038_13182/2021_ite2038_2018008877/-/blob/master/project6/recovery_screen/normal_recovery.JPG)

In the middle of transaction, an error occurred due to an unexpected situation. After that, recovery was carried out without a crash. Consider-redo did not occur because the frames in the buffer pool have not been flushed. In addition, it can be seen that the update that the last trx 4 did was not reflected because it remained only in the log buffer and has not been flushed.

### Redo crash → Undo crash → Normal recovery

---

   - [Redo crash](https://hconnect.hanyang.ac.kr/2021_ite2038_13182/2021_ite2038_2018008877/-/blob/master/project6/recovery_screen/REDO_crash1.JPG)
   - [Undo crash](https://hconnect.hanyang.ac.kr/2021_ite2038_13182/2021_ite2038_2018008877/-/blob/master/project6/recovery_screen/UNDO_crash1.JPG)
   - [Normal recovery](https://hconnect.hanyang.ac.kr/2021_ite2038_13182/2021_ite2038_2018008877/-/blob/master/project6/recovery_screen/Recovery_after_crash1.JPG)

It doesn't matter if a crash occurs in the middle of redoing. This is because logs are stored well in the stable logfile anyway. However, when an undo-crash occurs, all but the transaction in which the rollback log was issued (and was flushed well) must become losers again. In the case of the execution example, it can be seen that a crash occurred during undoing of trx 1 proceeded, and undoing was performed again in Normal recovery.