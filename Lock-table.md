# The implementation of lock table

## Introduction

The lock table is necessary when the program operates in multi-thread. If multiple threads approach the critical state at the same time, unexpected results can come out. Therefore, only the first thread approached can enter the state, and the next thread can only access the critical state when the first thread's action is over. The lock table allows threads to access the critical state in order.

## Project4 - lock table

- The lock table used hash to speed up the search. For hash, unordered_map in the stl of C++ was used. In case of collision, the chaining technique is used.

## The description of functions and structures

### Structures

---

- `pair_hash` : Because unordered_map allows only a single key, it utilizes the pair_hash structure to make it possible to have table_id and record_id as a key.
- `sent_point_t` : When the thread is finished, the corresponding lock must be released. In this case, it should be possible to find the corresponding entry in the lock_table at once by using the sent_point in the lock. However, if collision has occurred before, it takes time to tour the link.
- `lock_t` : lock_t is created in the entry of the corresponding lock_table when trying to access the certain record in the thread. If the lock was generated in the head of the entry, the thread does not need to wait and performs the task immediately. If there are already locks in front of the entry, the thread must wait until the work of the previous threads is finished.
- `entry_t` : It is a structure that connects locks. There are locks in the head of entry where the work is currently being performed, and then there are locks waiting for the work.
- `link_t` : When collision occurs in the lock table, connect entries.

### Functions

---

- `init_lock_table` : The mutex is initialized using PTHREAD_MUTEX_INITIALIZER.
- `lock_acquire` : It is a function that is executed when a thread requests access to a specific record. Use the iterator to check whether there is an link of the lock_table corresponding to the pair_hash key. If link does not exist, create a new link. If an link exists, use chaining to find an entry that matches the corresponding record. If corresponding entry is exists and a lock already exists in the entry, **connecting the current lock to entry's tail, and put it to sleep using pthread_cond_wait**. if the entry does not exist, new entry is created.
- `lock_release` : Find the corresponding entry through the sent_point of lock_obj. Remove the lock indicated by entry's head from entry. If there was only one lock in the entry, remove the entry and reconnect the link. If there were more locks in the entry, **make the next lock head and wake it up using pthread_cond_signal**.