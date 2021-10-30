# The implementation of buffer manager

## Introduction

  The buffer layer is located between the index layer and the disk space management layer. Although this layer is not an essential layer for DBMS, the presence of buffer layers will speed up operations in existing file index managers. The reason is that in the past, pages were written directly on the disk or read directly from the disk through the disk space manager, which slows down a lot because of the large access time to the disk. To this end, a buffer is assigned to the memory so that the page can be processed on the memory. What we want to get through buffer manager is this computational speed improvement.

## Project3 - buffer manager

- The most worrisome thing before starting the project was the handling of the header page. This is because free_num and num_pages in the header page are managed by the disk space manager, which is a special case unlike other pages. Therefore, there was trial and error in implementation.
- The most important thing in Buffer manager is the page replacement policy. This is because if the buffer pool is currently full and index layer need to read a new page, buffer layer have to choose a victim according to this policy. In this project, LRU policy was used.
- By putting buffer.cc between bpt.cc and file.cc, the API of file manager used in bpt.cc was replaced with that of buffer manager. In addition, although the previous file manager's file_read_page and file_write_page have made it impossible to read or write the header page, buffer manager has to change the header page, and if the header page is dirty, it should be reflected on the disk.

### Handling of the header page

---

Three methods were devised for handling the header page. Among them, I used the third method.

1.   Only the root_num of the fields of the header page is managed by buffer. First, an array is made to record the root_num of each table. When the table is first opened, read the root_num from the header page of each table and write it down in this array. The index layer can refer to this array whenever it needs a root_num. However, the problem with this implementation is that it cannot minimize disk access because buffer_alloc_page or buffer_free_page unconditionally calls file_alloc_page and file_free_page. However, a more critical problem than this is that if a fatal problem occurs in the process of reading or writing data, it should be recovered later, but only some pages (here, header page) are recorded on the disk, which complicates the recovery process.
2.   Make a separate buffer that only manages the header page. This design excludes the header page from the LRU policy. In other words, whenever the index layer need a header page, it can just access this buffer. Since there is one header page for each table_id, the buffer layer can store the header page in this buffer when the table is first opened. However, as mentioned above, this violates the LRU policy. Even If the header page was the last to be referred, and there is no pin, the header page is not a victim.
3.   **This is the method I applied to this project.** The header page is managed in the same buffer pool as other pages. And even in situations where the header page changes, if the header page does not exist, the buffer manager have to select a new victim and read the header page to the frame. buffer_alloc_page and buffer_free_page were implemented by changing the header in buffer and checking is_dirty if changed. Detailed API implementation will be described later.


### Detail logic of the `buffer_alloc_page`

--- 
- **Case 1:** There is a header page in buffer
    - Subcase 1: The free page no longer exists in the file
        1. If the header page is dirty, flush the header page.
        2. Through file_alloc_page, the size of the file is doubled and a new pagenum is assigned. At this time, numerous free pages can be created.
        3. Find the frame index which the newly assigned pagenum will enter.
        4. Renew the header page from the disk.   
    - Subcase 2: There is a free page in the file        
        1. Make the nextfree_num of the header page existing in buffer a new allocation pagenum.        
        2. Read the page corresponding to the newly assigned page to buffer.        
        3. The nextfree_num of the header page existing in buffer is replaced with the nextfree_num of the newly assigned page.
        4. Mark the header page as dirty.
       <br/>        
- **Case 2:** There is no header page in buffer
    1. A new page num is assigned by calling file_alloc_page immediately.
    2. After that, the header page is newly read in buffer.
    3. The newly assigned page is also read in buffer.

### Detail logic of the `buffer_free_page`

---

- **Case 1:** There is a header page in buffer
    1. Set the nextfree_num of the page to be free to the nextfree_num of the header page.
    2. Put the page to be free in the free page list through file_write_page.
    3. change the nextfree_num of the header page existing in the buffer to the pagenum of the page to be free.
    4. The header page existing in the buffer is denoted by dirty. 
    <br/>
- **Case 2:** There is no header page in buffer
    1. Call file_free_page immediately.
    2. After that, find the frame in which the header page will be entered.
    3. Read the header page as buffer.

### Page replacement policy (LRU policy)

---

  If the page that file index manager look for at buffer_read_page does not exist in buffer, buffer manager must read the page from the disk. However, if the buffer pool is full at this time, it have to select a victim. At this time, my project used the LRU policy. It was supposed to be implemented as a double-linked list in the assignment specification, and I developed a little further from it to utilize the deque (double-ended queue). The most recently referenced frame is located at the front of the deque. That is, the lastLRU stores the index of the most recently referenced frame, and the firstLRU stores the index of the oldest frame referenced. In this way, when referring to a frame as buffer_read_page or buffer_alloc_page, the index of this frame is made to be the lastLRU after the deque. In addition, when selecting a victim, it is determined whether or not to select the frame as a victim, starting with the oldest frame referenced, that is, the firstLRU.

### Use of hash function

---

When the number of frames currently in use is less than the total number of buffers, the index in the frame array of buffers must be determined. I tried to find an empty frame simply by touring from beginning to end. And when looking for a page in buffer, I tried to find it while traveling forward from the lastLRU. However, it was judged that this method was not good because most of the work ends at linear time. However, I thought that using hash function could finish the work a little faster than linear time.

### Pinning and Unpinning

---

  The pin count is used to check whether the frame of the buffer pool is currently being referenced. If is_pinned is greater than 0, this frame should not be selected as victim because the frame is currently being referenced. Initially, I thought of a way to increase is_pinned by 1 when calling buffer_read_page or buffer_alloc_page and then decrease when calling buffer_write_page. However, in the case of db_find, since buffer_write_page is not required, this method does not make is_pinned zero, so it is designed to reduce the pin_count when used in the top layer by creating a manage_pin API. In addition, if all frames are pinned, an error occurs and the program is terminated.

**Special case: When all frames are pinned**

This is a problem because we cannot determine the victim frame if all frames are currently in use in the upper layer. At first, when all the pages were pinned, I tried to save them directly to the file using the API of the file manager in the buffer layer. However, the problem that arises here is that if an unexpected error occurs, only some pages are stored on the disk. If this happens, I thought I had to do something complicated in the next recovery process. Therefore, during init buffer, the number of buffers was unconditionally made to be 5 or more. The reason why the minimum number is 5 is that when a merge or distribution occurs during a deletion operation, a total of five frames are pinned at the same time. (Parents, brothers, current page, two children). This can be done because it is not a multi-thread now, but when it changes to a multi-thread later, it should be handled differently.

## The description of API and some functions and structures

### Structures

---

- `frame_t` : There are several frames inside the buffer pool, and frame_t is one frame. is_buf is a purpose of checking whether a corresponding frame is in a page allocated state. If is_buf is 0, then this frame means an empty frame. In addition, in the case of is_dirty and is_buf, only values of 0 and 1 will be used, so int8_t data type was used to lower the size of the frame_t structure. Moreover, in the task specification, the location of is_dirty was after pagenum, but is_buf and is_dirty were sent to the last because they could benefit from alignment if sent to the last.
- `buffer_pool_t` : It is a structure that can contain several frames. num_frames are the number of non-empty frames, and num_bufs are the number of allocated buffers.

### Functions

---
- `buf_hashFunction` : This is a hash function using table_id and pagenum as keys. 
- `append_LRU` : It is to add a new index at the end of the LRU deque.
- `delete_LRU` : It is to delete the index existing in LRU deque.
- `delete_append_LRU` : Call delete_LRU and append_LRU in order and put the index to the last.
- `hit_idx` : It is to check if there is a page in the buffer pool that the file index manager want to find. If yes, call delete_append_LRU of the frame, return the index. return -1 if not.
- `find_empty_frame` : When hit_idx fails, if the current buffer pool's num_frames are less than num_bufs, return the index of the empty frame. At this time, the append_LRU is called from the inside.
- `give_idx` : When hit_idx fails, if the num_frames of the current buffer pool are greater than num_bufs, a victim is selected through LRU policy. At this time, if the frame currently pointed to by "i" is pinned, move on, and if not, check is_dirty. At this time, if is_dirty is 1, write the corresponding page to the disk. Otherwise, empty the corresponding page and return the index.

### API

---

- `isValid` : Call isValid_table_id of the file manager to check whether it is a valid table_id. It also checks whether buffer pools are allocated to memory. If valid, return 0.
- `manage_pin` : It is a purpose of increasing or decreasing pin when referring to frame or no longer referring to the upper layer.
- `init_buffer` : Allocate buffer as much as num_buf. It initializes everything that needs to be initialized. If successful, return 0.
- `file_open_via_buffer` : Call file_open_table_file directly from the inside. If the file does not open normally, return -1.
- `buffer_alloc_page` : Modify the header in buffer. If the header page exists in buffer, the header's nextfree_num becomes the newly assigned page num until the header's nextfree_num reaches zero. However, if nextfree_num is 0, the size of the file must be twice the current size, so call file_alloc_page. If the header page does not exist in buffer, the header page is newly read after being assigned a new page num through file_alloc_page.
- `buffer_free_page` : Modify the header in buffer. If the header page exists in buffer, change the header's nextfree_num to the page that is currently freed, and empty the frame. However, if the header page does not exist in buffer, call file_free_page to create a free page for the page and read a new header page.
- `buffer_get_idx` : It is an API that finds the index of frame corresponding to pagenum. If a page corresponding to buffer already exists, the index is returned. If the corresponding page does not exist in buffer, find_empty_frame or give_idx is called according to the conditions. Thereafter, the page is read through file_read_page to the frame of the index. And return the index.
- `buffer_read_page` : Return the address of the page in the frame of the index.
- `buffer_write_page` : The frame of the index is denoted as dirty.
- `shutdown_buffer` : All frames and buffers are released from memory and file_close_table_files are called. If successful, return 0.