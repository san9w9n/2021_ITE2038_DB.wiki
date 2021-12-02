# The implementation of Concurrency control

## Introduction

Projects implemented so far have been made to work only on single threads. However, in actual DBMS, many people often insert, modify, and delete data at the same time. If we don't manage this, the user can get a different result from the result he or she wants. We should be able to guarantee Isolation and Consistency as much as possible in this project. For example, in bank DBMS, the total amount of money transferred and deposited accounts must be constant even if the user transfers money. In other words, it is consistency that a value must be maintained consistently before and after the transaction is over. Isolation is that users should make them feel that they are using this DB alone. We need to create a lock manager to ensure these two things as much as possible.

## Milestone 1 - Lock Manager

### Strict 2-Phase Locking protocol

---

- We used a strict 2-phase locking protocol (strict 2PL) to ensure serializability. First, the 2-phase locking protocol is divided into two phases. It is a growing phase and a shrinking phase. The growing phase is a step in which a transaction may only perform a lock operation, and unlock may not be performed. Shrinking phase is a step in which a transaction may perform only an unlock operation and a lock operation may not be performed. However, this cannot prevent cascading rollback. Therefore, we use strict 2PL.
- strict 2PL prevents cascading rollback by giving stronger rules not to perform Unlock until a transaction with Lock-X commits or aborts.

### Record-level locking with Shared(S) / Exclusive(X) mode

---

We create db_find and db_update APIs in this project. The target of db_find and db_update is a record. In addition, since there is not an operation that could change the file organization, locking of the record-level was required.

- Exclusive lock : When user want to change data in a transaction, DBMS make a transaction with an Exclusive lock to prevent the record from being read or written in another transaction until the transaction is completed.
- Shared lock : When trying to read data in a transaction, other shared locks are allowed, but exclusive locks are not possible. Shared lock allows other users to read records at the same time, but it cannot be changed.

### Deadlock

---

  Deadlock means that when A transaction is waiting for B transaction, and when B transaction is waiting for A transaction as a result, a situation in which one waits for oneself is created. If this is expressed in a wait-for graph, the vertex becomes each transaction, and the direction of the edge becomes the transaction are waiting for. Cycle occurs in the wait-for graph where deadlock occurs. In this case, one transaction must be abort. A method of detecting deadlock and a process of abort and rollback transaction will be described later.

## Milestone 2 - Two optimization techniques

### Why do we need optimization?

---

Lock objects have no choice but to consume memory. However, in actual DBMS, numerous transactions require numerous operations at once, and in the process, enormous space overhead occurs. Space overhead not only causes memory problems but also lowers DBMS performance. Therefore, we applied two optimization techniques to minimize space consumption.

### Lock Compression for shared lock

---

Lock compression is a method that can be used when the following three conditions are satisfied. Here, "I" means one transaction.

**1) I want to get a shared lock on a record.**

**2) Shared lock can be acquired at once without conflict. (The implicit lock does not exist.)**

**3) There is a S lock I acquired for different records on the same page.**

In this situation, the transaction must turn on the bitmap of the shared lock that it has, corresponding to the index of the record it wants. To this end, a new unsigned long type bitmap was created in the lock structure. The reason for using the 64-bit data type is that the slot and value of the record can enter a total of 3968 bytes per page, with the size of the slot 16 bytes and the minimum size of the value 46 bytes, so up to 64 records can enter one page. The next time other transactions want to get a lock, It should check the bitmap inside the shared lock.

### Implicit Locking for exclusive lock

---

Implicit locking is a method that can be used when the following two conditions are satisfied. Here, too, "I" means a transaction.

**1) I want an exclusive lock for a record.**

**2) Exclusive lock can be acquired at once without conflict. (The implicit lock does not exist.)**

In this case, in the existing method, exclusive lock could be inserted into the tail of the lock table entry. When transaction uses the implicit locking, it can write its id on the trx_id of the corresponding record. In this case, the next time another transaction inspects the conflict, it is necessary to check whether there is an implicit lock. The way to check the implicit is to check whether the transaction corresponding to the current record of trx_id is still alive. If the transaction does not exist, implicit locking can be applied.

## Important functions

### Flow of `lock_acquire()`

---

Before starting, I used index bit for the bitmap of X lock. The reason for this is that it is convenient to check the compression with other locks (especially with compressed S locks).

1. What if the conflict did not occur?
   - In the case of S lock, if there is already a S lock of another transaction, it is acquired. Alternatively, if another record lock is acquired by me (transaction), compress the lock.
   - In the case of X lock, if I has already put a S lock on this record, just attach it to the entry at the end and ask for it. (Currently, I am the only one which has S lock on this record.)
   - If not apply to all of the above cases, the entry does not currently have any lock on the record I am looking for, so I need to find out if there is an implicit lock.
        - If the implicit lock does not exist. In the case of S lock, attach it after the entry and acquire it immediately. In the case of X lock, make my lock implicit lock.
        - If the implicit lock exists, change the implicit lock to an explicit lock and attach it to the back with my lock. After that, move to number 2.

2. What if there's a conflict?
   1. Attach my lock object to the end of entry.
   2. `pthread_cond_wait` is performed as a conditional variable of the lock in which the conflict has occurred. (When it released later, conflict_lock performs a `pthread_cond_broadcast` on its conditional variable.) Before waiting, the most important thing is to perform a deadlock detection.
   3. When the conflict lock is released later and wakes me up, the conflict is checked again from the beginning of the entry.
         - If a conflict exists, it moves back to 2-2.
         - If conflict does not exist, move to 2-4.
   4. Acquire the lock.

### Deadlock detection

---

Before `pthread_cond_wait()` with a conditional variable of conflict_lock in `lock_acquire()`, the wait_trx_id of my transaction becomes the owner_trx_id of conflict_lock. By the way, if the object that this conflict transaction waits for is eventually my transaction, it becomes a form of self-waiting. In the `deadlock_detect()`, check whether there is a cycle. Check the transaction it visited, and if it visit the transaction it have already visited again, the cycle has occurred. However, at this time, the transaction at the point of deadlock must be abort, so if the point of deadlock is not currently trx, it is not abort. Later, when trx corresponding to the `deadlock_detect()` function is called, that trx (which is the point of deadlock) becomes abort.

### Abort and rollback

---

If the transaction of the deadlocked point is abort, it have to return what it have modified in `db_update()`. At this time, the method I came up with was to return it to the state before the first `db_update()` was made in the record, so I used unordered_map to not leave a log if the log already exists in the key in the table. In other words, if I leave a log only when I first did `db_update()` on a specific record, I don't have to rollback several times. In the function `trx_abort()` the record is returned to its original state while traversing the log_table with the iterator.