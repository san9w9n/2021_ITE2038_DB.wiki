# Google unit test code of project2

## Part of disk space manager
  There are a total of six APIs called from the layer just above the disk space manager. `file_open_database_file`, `file_alloc_page`, `file_free_page`, `file_read_page`, `file_write_page` and `file_close_database_file`. Five test functions were used to check whether these six operate correctly.

### Description of test functions 
 
---  

- `TEST(FileInitTest, HandlesInitialization)`  
    - This test is to check whether the file is initialized to size 10 MiB when it is first opened. <br/>
    1. Open the file through `file_open_database_file`. At this time, a file descriptor is entered in *fd*. Therefore, *fd* should not be less than zero.

    2. Put the size of the file in *fsize* through lseek.

    3. If 10MiB is converted into bytes, it is 10485760 bytes, which is 2560 pages in terms of the number of pages, so check if *fsize*/4096 is equal to 2560.

    4. After that, close the file through `file_close_database_file`. And check if the file is closed well through close.

    5. Erase the file afterwards.

- `TEST(FileCloseTest, HandlesCloseFiles)`
    - In the future, several files will open and close, so you need to check if all open files close well at once through file_close_database_file. This test is a test to make sure it works well.

    1. Create an array *fd* containing 5 file descriptors. Thereafter, five file names are put in the string array *path*.

    2. It generates all the file names in the path through `file_open_database_file`. At this time, *fd* array should not have a value less than zero.

    3. Call `file_close_database_file`.

    4. Put the file descriptor contained in the *fd* array as an argument in *close* one by one, and if the result is less than zero, the file is closed well.

    5. Erase all files.
