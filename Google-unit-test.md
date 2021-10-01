# Google unit test code of project2

## Part of disk space manager
  There are a total of six APIs called from the layer just above the disk space manager, `file_open_database_file`, `file_alloc_page`, `file_free_page`, `file_read_page`, `file_write_page` and `file_close_database_file`. Five test functions were used to check whether these six operate correctly.

### Description of general test functions 
 
---  

- `TEST(FileInitTest, HandlesInitialization)`  
    - This test is to check whether the file is initialized to size 10 MiB when it is first opened. <br/>
    1. Open the file through `file_open_database_file`. At this time, a file descriptor is entered in *fd*. Therefore, *fd* should not be less than zero.

    2. Put the size of the file in *fsize* through lseek.

    3. If 10MiB is converted into bytes, it is 10485760 bytes, which is 2560 pages in terms of the number of pages, so check if *fsize*/4096 is equal to 2560.

    4. After that, close the file through `file_close_database_file`. And check if the file is closed well through close.

    5. Erase the file afterwards.

- `TEST(FileCloseTest, HandlesCloseFiles)`
    - In the future, several files will open and close, so you need to check if all open files close well at once through `file_close_database_file`. This test is a test to make sure it works well.

    1. Create an array *fd* containing 3 file descriptors. Thereafter, three file names are put in the string array *path*.

    2. It generates all the file names in the path through `file_open_database_file`. At this time, *fd* array should not have a value less than zero.

    3. Call `file_close_database_file`.

    4. Put the file descriptor contained in the *fd* array as an argument in *close* one by one, and if the result is less than zero, the file is closed well.

    5. Erase all files.

### Description of test functions by using class
 
---  
The `FileTest class` calls the constructor when a test in the name of `FileTest` starts, and calls the destructor after that test. At this time, the constructor calls `file_open_database_file`, and the destructor calls `file_close_database_file` and deletes the file.

- `TEST_F(FileTest, HandlesPageAllocation)`
    - This test is to ensure that the free page list is made correctly when calling `file_free_page`.

    1. Create a *freepage_list* arrangement to make 100 *pagenum*s to be put as arguments in `file_free_page`.

    2. Put the *pagenum* imported through `file_alloc_page` in the *allocated_page*. At this time, the *pagenum* should not be zero.

    3. `file_free_page` is given for all values in the *freepage_list* array.

    4. Since it is last in first out (LIFO), check if it is the same as the *pagenum* taken from `file_alloc_page` as it moves forward from the end of the *freepage_list* array.



- `TEST_F(FileTest, CheckReadWriteOperation)`
    - This test is to verify that the operation of `file_read_page` and `file_write_page` is correct.

    1. After creating the *src* of the `page_t` structure, 4096 bytes of data are stored in Reserved.

    2. *src_num* is a *pagenum* granted through `file_alloc_page`. It should always be greater than zero.

    3. Afterwards, src is stored in a file location corresponding to *src_num* through `file_write_page`.

    4. After creating the *dest* of the `page_t` structure, data is read through `file_read_page` from the file location corresponding to *src_num*.

    5. Afterwards, check one by one to see if the same data is contained in *src->Reserved* and *dest->Reserved*.


- `TEST_F(FileTest, SizeBecomeTwice)`
    - This test verifies that `file_alloc_page` correctly doubles the size of a file if there is no longer a free page in the file.

    1. After calculating the size of the file through *lseek*, divide it by 4096. When the file is first opened, the number of pages in the file should be 2560. Therefore, the number of pages cannot be less than 2560. Then, put how many pages there are in the current file in the *firstsize*.

    2. After that, `file_alloc_page` as much as the *firstsize*, use *lseek* again to calculate the size of the file, and find the number of pages and put them in *twicesize*.

    3. If *twicesize* is twice the *firstsize*, it is correct.