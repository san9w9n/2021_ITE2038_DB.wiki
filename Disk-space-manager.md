# The implementation of Disk space manager


## Introduction

  The disk space manager located at the bottom of the layered architecture of the database management system. It stores data on a disk, a physical storage. In the layer right above disk space manager, multiple APIs of the disk space manager are called using the logical identifier, page id. In addition, inside the disk space manager, the logical address is mapped to the physical address while maintaining the physical independent with other layers. Since the physical independent is maintained, the upper layers do not know the physical address in which the data is stored.

  There are two ways to implement disk space manager. The first is to store it directly on the disk, and the second is to store it on the file and the operating system stores it on the disk. The first method is fast process, but it is complicated because the size of the code becomes vast and the role of the operating system must be implemented by programmer. However, the second method simplifies the code compared to the first method. Of course, speed is faster in the first way.

## Project 2-1-1 : File Manager (disk space manager)


  The disk space manager I implemented is the second way to store it in a file. This is because the first method has difficult in maintaining, while this method is not complicated. The file manager consists of two files, file.h and file.cc. In file.h, there is a 4096 bytes structure to be stored in units of 4096 bytes in the file, and there are several API declarations in which the upper layer puts logical address as a parameter. In file.cc, there is a definition of API .

### Structure defined in file.h
---
- `Page_t`
    - It is a page structure operating in memory. When reading or writing *page_t* by calling the API of the file manager in the upper layer, it must be read and written immediately without interpretation of any contents.
- `headerPg_t`
    - It is used to give detail information about the file. There are *free_num*, which refers to the ID of the first free page, and *num_pages*, which is the number of pages present in the current file. *char reserved[4080]* was used to match with the page size of 4096 bytes. If there is no current free page in the file, *free_num* should be zero.
    - The *headerPg_t* can only be read and written inside the file manager.
- `freePg_t`
    - It is free page structure. Like the format of the linked list, there is a *nextfree_num* indicating the ID of the next free page. Therefore, the *pagenum* of the page, which was most recently free page through API, becomes *free_num* of *headerPg_t*.
    - The *nextfree_num* of the last free page should be zero.

###  API, some functions, and a structure defined in file.cc

---
- `Stack* stack`
    - I thought about whether to implement an array or a linked list so that I can save the file descriptor of all currently opened files and close them at once later. Eventually, I decided to use Stack. The reason for not selecting array is that if i declare as a global variable as *int array[100]* and place the file descriptor in an array every time user open a file, there will be a memory waste if only two files are opened, and if there are more than 100 files, a runtime error will occur. Therefore, it was implemented as a stack that dynamically increases in size by the number of files.

- `int64_t open_database_file(char* path)`
    1. It opens the file by using open() function. when there is no such file, then because of *O_CREAT*, new files will be generated. *O_SYNC* is used to synchronize all file inputs and outputs. However, to ensure synchronization, *fsync()* was called when pwrite operated normally.
    2. If `fd` is valid, push it to the `stack`. 
    3. In addition, after allocating memory to the *headerPg*, the function `header_page_rdwr`  is called in READ mode. If it has successfully read the *headerPg*, but the file is first created, or if none of the pages exist in the current file, call the `make_free_pages` to increase the size of the file by 10MIB.
    4. Then, by the function `ssize_t header_page_rdwr` with WRITE mode, changed *headerPg stored on file.*
    5. Finally, to distinguish the opened file, file descriptor's value will be returned.

- `ssize_t header_page_rdwr(int fd, int write_else_read, headerPg_t* headerPg)`
    1. If *write_else_read* is 1, then implement pwrite() to store *headerPg* on disk. On the contrary, If *write_else_read* is 0, then implement pread() to read *headerPg* from the disk.
    2. The return value is used to make sure that reading or writing is well executed.

- `void make_free_pages(int fd, pagenum_t next, uint64_t lp, headerPg* headerPg)`
    1. A free page may be generated *lp(loop)* times using *next(nextfree)* as a link. Whenever the next free of the free page changes, the size of the file can be increased while continuously using the function `free_page_rdwr` with WRITE mode.
    2. The free page continues to be connected to the *nextfree_num*, so the next free is written in the file as it continues to increase by 1.
    3. Last free page's *nextfree_num* should be 0. It will notice that the free page is last free page.

- `ssize_t free_page_rdwr(int fd, freePg_t* freePg, pagenum_t pagenum, int write_else_read)`
    1. If *write_else_read* is 1, then implement pwrite() to store *freePg* on disk. On the contrary, If *write_else_read* is 0, then implement pread() to read *freePg* from the disk.
    2. The return value is used to make sure that reading or writing is well executed.

- `void file_close_database_file()`
    - Run close by taking out the *fd* on the `stack` one by one.
    
- `pagenum_t file_alloc_page(int fd)`
    1. There are two cases : There are more free pages or not.
    2. If *headerPg→free_num* is zero, it means there is no free page. then disk manager have to do 'doubling' the current file size. Therefore, by using the function `make_free_pages`, then the free page generated while the file size equals to twice of current file size.
    3. On the contrary, If there is free page, then the existing *headerPg→free_num* becomes the *freePg→nextfree_num*. And the existing *headerPg→free_num* becomes the return value.
    4. The *headerPg which changed* is also stored on file by using the function `header_page_rdwr` with WRITE mode.
    
- `void file_free_page(int fd, pagenum_t pagenum)`
    1. First, The physical address corresponding to the pagenum entered as a parameter should be made free page.
    2. The *nextfree_num* of the *freePg* is current *free_num* of the *headerPg*, and the *free_num* of the *headerPg* is changed to the parameter *pagenum*.
    3. After that, *freePg* is stored on the file indicated by the parameter *pagenum* by using the function `free_page_rdwr` with WRITE mode.
    4. Finally, the *headerPg which changed* is also stored on file by using the function `header_page_rdwr` with WRITE mode.
    
- `void file_read_page(int fd, pagenum_t pagenum, page_t* dest)`
    1. When 4096 bytes is read through the pread() starting with the offset indicated by *pagenum* in the file, the contents of the file must enter the *dest* without any interpretation.
    2. However, if the *pagenum* is zero, it can approach the header page. Therefore, this API only works when the pagenum is not 0.
- `void file_write_page(int fd, pagenum_t pagenum, const page_t* src)`
    1. When page_t is written in a file, the upper layer is expected to be stored in the file as it is without any change in value. Therefore, page_t is stored in the file as it is.
    2. However, if the *pagenum* is zero, it can approach the header page. Therefore, this API only works when the pagenum is not 0.

### Error Handling

---

  When an error occurs, an error message is output through error(), and then the program is forcibly terminated with an exit function.

- Null pointer access or failure of memory allocating.
- When the *headerPg* is read from an API other than `open_database_file`, an error occurs because there is no *headerPg* if the *headerPg* is zero.
- File descriptor : When reading or writing a file via pread() and pwrite(), if the return value is not 4096 bytes, which is the page size, or if the negative value is returned, it is an incorrect file I/O, thus error occured.
- File descriptor in API parameter : When an API is called and *fd* which input as parameter is negative, an error occurs because the API should not be executed .
