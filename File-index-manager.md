# Analysis of in memory b+tree 

## Insert (with detail description of split)

### Description of function

---

- `insert` : receive the key and corresponding value as parameters, return the root if the corresponding key does not exist in the leaf node, or insert the key and value into the leaf node.
- `find` : If a key exists in the leaf node, the record pointer of the key is returned, and if the key does not exist, NULL is returned.
- `find_leaf`: Return the appropriate leaf node that may have the key user want to find in the tree. If the tree is empty, return NULL.
- `make_record`: value is received as a argument. Create a new record, put the value in the member variable, and return the address.
- `start_new_tree`: Invoked when there is no tree. After receiving the record as a argument, create a corresponding root node. At this time, the node is generated as a leaf node.
- `make_leaf`/`make_node`: Create a new leaf/internal node.
- `insert_into_leaf` : When a new key is put in the leaf node, if the number of keys does not overflow, then simply puts the key and the corresponding record.
- `insert_into_leaf_after_splitting`: This is the case where overflow occurs when a key value is inserted in the leaf node. Split the node, create a new leaf node, and put the key from the split point to the end in the new_leaf. Thereafter, the first key of the new leaf is inserted into the parent node.
- `insert_into_parent`: It is a function that puts a new key split and uploaded in the parent node.
- `insert_into_new_root`: split and try to insert a key into the parent node, but when the parent node does not exist, it is a function of creating a new root node.
- `insert_into_node_after_splitting`: If a key value is overflowed when a key is inserted to the parent node, split the node and add a new key value to the parent node of this node.

### Insert process

---

- Check the duplicates.
<br/> `insert → find → find_leaf → find → insert`
<br/> 1. Determine whether a key value exists through the find function ⇒ find_leaf is called inside the find function. In this case, inside the find_leaf, an appropriate leaf node containing a key is returned to c of the find function. In this case, if c is NULL, it means that the tree is empty, so it returns NULL even in the find function. If c is not NULL, search for a key to insert in c (leaf node). If the key user want to insert already exists in c, return the record address corresponding to that key. If c is searched from beginning to end and the corresponding key does not exist, return NULL.
<br/> 2. After the find call, inside insert ⇒ If the return value of the find function is not NULL, it means that the key to be inserted already exists in the leaf node, so return the address of the root without inserting it. Otherwise, implements insert operation.

- Create a value record.
<br/> `insert → make_record → insert`
<br/> 1. Create a new record through the make_record function ⇒ Create a new record containing the value through the make_record function and place the address of the record in the record* pointer inside the insert function.

- Start insert
    - **Case 1**: Empty tree
<br/> `insert → start_new_tree → make_leaf → make_node → make_leaf → start_new_tree → insert`
<br/> 1.  Call make_leaf in start_new_tree ⇒ In make_leaf, invoke make_node to create a non-leaf node, replace it with a non-leaf node, and return the address of that node. After storing it in the root of start_new_tree, put the key and record that it want to insert into the pointer of the first key and record. Since the next leaf does not yet exist, the last pointer is NULL. After that, return the root. Automatically, in insert, the return value of start_new_tree is returned.
    
    - **Case 2**: Enough space for new key
<br/> `insert → find_leaf → insert → insert_into_leaf → insert`
<br/> 1. Find the leaf node to which the key value will be entered. Through the find_leaf function, the leaf node in which the key value should be entered is stored in node* leaf.
<br/> 2. Insert the key in the leaf node. Insert the key in the leaf node through the insert_into_leaf function. After that, the insert ends.
    
    - **Case 3: No enough space for new key** **(split occur)**
<br/> `insert → find_leaf → insert → insert_into_leaf_after_splitting → make_leaf → make_node → make_leaf → insert_into_leaf_after_splitting → cut → insert_into_leaf_after_splitting → insert_into_parent`
<br/> 1. Insert the key value in the leaf node. Since there is no space to put in the key, temp_keys and temp_pointers are temporarily created to contain the keys and pointers present in the corresponding leaf node. At this time, put the keys to be inserted according to the order of alignment.
<br/> 2. Create a new leaf node and split the original leaf node. A new leaf node is created through the make_leaf function. After deciding where to split through the cut function, put the key and record before split point in temp_key in the original leaf node. After that, put the key and record from the split point in the newly created new_leaf.
<br/> 3. It delivers the new key to the parent node. After split, the first key of new_leaf must be insert to the parent node. Therefore, insert_into_parent is called.
<br/> 4. **After insert_into_parent call** (over to computational process in internal node) <br/>
       i. the parent node does not exist<br/> `insert_into_parent → insert_into_new_root → make_node → insert_into_new_root → insert`
<br/>It creates a new root node through the insert_into_new_root function. After creating a new internal node through make_node, the two nodes split below are made to have children. The child also changes the parent to root node.
<br/>ii.  parent node exist <br/>
  `insert_into_parent → get_left_index → insert_into_parent` 
<br/> The index in the parent node of the left node of the split node is stored in the left_index through get_left_index. Then, if the number of keys in the parent node is less than order-1, simply insert the key, otherwise split the parent node. 
        - When the number of keys in the parent node is less than order-1, <br/>
  `insert_into_parent → insert_into_node → insert`
  <br/>After adding a new key value to the parent node through insert_into_node, insert is terminated. At this time, insert the keys according to the order in which they are aligned. In this case, the right index of the left_index indicates the right node of the split node below.
        - When the number of keys in the parent node is greater than or equal to order-1, <br/>
  `insert_into_parent → insert_into_node_after_splitting→ (proceed recursively until overflow occurs in parent node and split does not occur) → insert`
  <br/>Inside the insert_into_node_after_splitting function, all keys and values, including the key to be inserted are stored in temp_keys and temp_pointers temporarily. After designating the split point through cut, the value before the split point is transferred from the temp variable to the existing node. In addition, the value after the split point is transferred from the temp variable to the new_node. In this case, the parents of the child nodes after the split point should be changed to new_node. Thereafter, the first key of the new_node is inserted into the parent node through insert_into_parent.

## Delete (with detail description of merge)

### Function Description

---

- delete: Check if the key is in the tree, and if it exists in the tree, delete the key. If the key you want to find does not exist, return NULL.
- delete_entry : If the key value exists in the tree, delete the key value in the tree. Insert is not inserted in advance, but inserted differently depending on the condition, but delete is deleted in advance and processed according to the condition.
- move_entry_from_node : Remove the key value from the node containing the key value.
- adjust_root: It is a place where when a deletion occurs, and when a deletion occurs in the root, it is processed. Since root is a special case, occupied invariant is not considered.
- get_neighbor_index : returns the index in the parent node of the left sibling node of node. If the current node is the leftmost node, return -1.
- coalesce_node: combine the node where the delete occurred and the neighbor node, but if overflow does not occur, combine the two nodes.
- redistribute_nodes: If overflow occurs when delete occurs and its neighbor node is merged, transfer one key value of neighbor node to the node where delete occurs.

### Delete process

---

- Check if the key value exists in the tree.
<br/>`delete → find → delete → find_leaf → delete`
  <br/>Check whether the key_record value is NULL through the find function to terminate the delete if the key value does not exist, and proceed with the delete if the key value exists. If the key does not exist, return the NULL immediately.
    
- Key exists
<br/>`delete → delete_entry → remove_entry_from_node → delete_entry`
  <br/> The move_entry_from_node function removes the key value from the node containing the key value.
    
- The node is the root node
<br/> `delete_entry → adjust_root`
  <br/> If the node in which the delete occurs is the root node, if the number of key values after the delete is more than one, return the root and terminate the delete. If none of the keys remain in the root after the deletion, make the root NULL. At this time, if the root is not a leaf node, the leftmost child is made into a new root.
    
- The number of keys < minimum number of keys,
<br/> `delete_entry → get_neighbor_index → delete_entry`
  <br/> If the key of the node where the delete occurred is more than the minimum key, simply return the root and end it. However, if it is less than the minimum number of keys, the two nodes must be combined or a key must be taken from the sibling node. Therefore, we obtain the index in the parent node of the neighbor node located to the left of the node n and n where the deletion occurred, and the key value and its index indicated by both pointers in the parent node. At this time, the key in the parent node becomes k_prime. If n is the leftmost node, then the right node of n is the neighbor node.
    
    - **Case 1**: When overflow does not occur even if the node where neighbor node and delete occurred are combined **(merge occurs)**
      <br/>`delete_entry → coalesce_node → (repeat recursively until underflow does not occur or only redistribution occurs)`
      <br/> If n is the leftmost node and neighbor node is the rightmost node of n, neighbor node becomes n and n becomes neighbor node. If the two nodes are not the leaf node, all key values and pointer, including the parent's k_prime, are added to the neighbor node, and if the leaf node is, only the key values and pointer of the two nodes are added to the neighbor node. After that, k_prime must be deleted from the parent node, so the key value of the parent node is deleted again through the delete_entry function. This process must be repeated recursively until underflow does not occur or redistribution occurs.
        
    - **Case 2**: "neighbor node" and "delete" are combined, and when overflow occurs,
      <br/> `delete_entry → redistribute_nodes`
      <br/> First, when n is not the leftmost node, move the key value and pointer to the rightmost node of the leftmost node. If these two nodes are leaf nodes, put the rightmost key value of the neighbor node into the leftmost key value of the node and change the prime key value of the parent node to the leftmost key value of the node. If these two nodes are not leaf nodes, put the rightmost key value of the neighbor node in the prime key value and the original prime key value in the leftmost side of the node. 
      <br/> If node is the leftmost node and neighbor node is the rightmost node of node, the work of putting the leftmost key value of the neighbor node to the rightmost node is performed in the same way as above. Finish delete after the work is finished.

## Designs or required changes for building on-disk b+ tree

- `node → page_t`
<br/> In memory b+tree, the internal node and the leaf node were in the same format, and in the case of record, the pointer was pointed to the address in the leaf node. However, in the on-disk b+tree we make, the internal page can point to the children as the page number as in the existing node, but in the case of the leaf page, the two pages have a different structure because they will store the value directly inside the page. However, since it will be used together through the page_t structure, the unit must be used, and a variable called isLeaf will be required because it must be able to distinguish whether this page is a leaf page or an internal page.

- `leaf node → leaf page`
<br/> The biggest change to be made is the leaf page part. In the existing memory b+tree, the value was an integer value and only the address was taken through the record structure, so there was no need to consider the size of the record or the space available for storage. However, in the on-disk b+tree, the remaining space inside the page became an important factor because the value is a variable size. Therefore, each time you insert or delete a member variable named free space, you should be able to check how much space is left. And the value must be managed through the slot, and the offset inside the record of the value corresponding to the key must be stored in the slot. The value is inserted from the bottom. In addition, split or merge was determined through the number of keys in the leaf node in memory b+tree, but if there is no more space to put the value in the leaf page, split should proceed, and if the remaining space is larger than threshold when deleted, merge or redistribution should proceed. At this time, whenever a split occurs on the leaf page or a value is deleted, fragments will occur between values, so these fragments should be kept compact. This is because the remaining space is sufficient, but values may not be inserted due to fragments.

- `in-memory → on-disk`
<br/> And whenever the content of the page changes, the changed content should be reflected in the file, so after insert or delete, it should be reflected in the file through the API of the disk space manager. Every time it is reflected in the file, a definite synchronization must be made through fsync. In addition, when the root page changes, the content of the header page should be changed, and the getter and setter functions should be used to prevent other contents of the header page from changing.

# The implementation of files and index manager

## Introduction

Files and index managers are located in the upper layer of the buffer manager of the layered architecture of the database management system. Buffer manager is not essential for DBMS to operate, but this files and index manager is essential. The reason is that DBMS should be able to effectively insert, delete, change, and search records. It is this files and index manager that helps with this operation. In my DBMS, the files and index manager is based on b+tree.

## Project 2-2: File index manager (On-disk b+tree)

- There are various file organizations, but b+trees perform effective operations on pages that dynamically grow or decrease. It is similar to ISAM structure, but ISAM structure operates effectively in static databases because if overflow occurs when insertion occurs or value is modified, the page must be moved back and forth at scan time. But we have to continue to insert and delete new data. Therefore, we selected a b+tree that can dynamically manage split and merge.
- Before starting the description, my b+tree directly puts the variable size record in the leaf page. And since the leaf page is a slotted page, the record consists of slot and value. The slot contains key, the size of the value, and the offset of value. The slot is from the top of the body of the leaf page, and the value is from the bottom.

## API & Function description

### Newly added function

---

- `valueCopy`: It is a function that contains the size of the char* format src to be inserted in the corresponding offset of the rest of the leaf page. At this time, the offset should be set carefully so as not to invade other value values.
- `compact_value`: It is a function called to make the fragments that occur when deleting the slot and the corresponding value in the leaf page compact. The value is stored one by one from the bottom.
- `delete_leaf`: It is a function called to erase the slot with the key to be deleted and the corresponding value from the leaf page. In this case, a comp_value is called to erase fragments between internal values.
- `delete_internal`: It is a function that deletes the key to be deleted from the internal page.
- `coalesce_leaf`: When the free space of the leaf page becomes larger than the threshold after deleting the slot of the leaf, the free space of the sibling page is larger than the size of the current contents of the leaf, which is a function that fits the original leaf page to the sibling page. The transferred values are stored directly in front of the last inserted value. Afterwards, delete_entry is called to delete the key of the parent page corresponding to get_my_index.
- `redistribution_leaf`: When the free space of the leaf page becomes larger than the threshold after deleting the slot of the leaf page, if the free space of the leaf page cannot be combined, it is a function that comes with the slot and value of the brother page until the free space of the leaf page becomes smaller than the threshold. After that, the key corresponding to the index in the parent page obtained through get_my_index must be changed. Again, the values must be kept compact after the operation is completed.

### Modified function

---

- `insert_into_leaf_after_splitting`: You want to insert a new slot and corresponding value into the leaf page, which is a function of splitting the page when the free space of the leaf page is not sufficient. At this time, fragments occur between values in the process of moving the value of the origin page to new_leaf, which is kept compact through old_leaf.
- `insert_into_leaf`: When inserting a new slot and corresponding value into the leaf page, simply insert if there is sufficient free space in the leaf page. The value is inserted just before the last inserted value (the reason why it is described as before is that the value is stored from the end).
- `get_my_index`: It is a function changed from get_neighbor_index to find a key that should be deleted or changed during the main page when a merge occurs or a redistribution occurs.
- `delete_entry`: deletion of internal and leaf pages is a function that actually occurs. If it is a root page, whether it is a leaf page or an internal page, call adjust_root. Since then, the deletion operation of the leaf page and the internal page is divided because, unlike the in-memory b+tree, the on-disk b+tree not only has different structures of the leaf page and internal page, but also has different conditions for merge or redistribution, and only one internal page has increased. Therefore, we divide the case of the leaf page and the case of the internal page.
- `adjust_root`: whether it is a leaf page or an internal page, when deletion occurs in the root, just erase it. However, what is newly added is that it makes the value of the leaf page compact.

### Similarly working function

---

- `find_leaf`: returns the page number of the appropriate leaf page where the key you want to find exists.
- `insert_into_internal_after_splitting`: This is a function of splitting this page if overflow occurs when inserting a key into the internal page.
- `insert_into_internal`: When a key is inserted into an internal page, overflow does not occur.
- `insert_into_person`: A function called when inserting a new key into the parent page. At this time, the page where the insertion operation takes place is an internal page, so the insert_into_internal function is called from the inside.
- `start_new_tree`: When a key is tried to insert but there is no tree, it creates a new root page. At this time, this root page is a leaf page. The parent page of the root page is 0, and whenever the root page changes, the header page must be modified, so the set_rootnum of the disk space manager is called.
- `coalesce_internal`: similar to the operation in-memory b+tree. However, the characteristic of on-disk appears in that after reading the children of the page that merge and disappear, the parent number must be changed and write again.
- `redistribution_internal`: similar to the operation in-memory b+tree. It is a function called when the key of the internal page is deleted, less than the minimum number of keys, and cannot be combined with the brother page.

### API

---

- `open_table`: Inside, file_open_table_file of the disk space manager is called. If the correct file open is not performed, return -1. If the file is successfully opened, the file descriptor and the mapped table ID are returned.
- `db_find`:  Find the key on the leaf page of the table. At this time, if the key to be found does not exist, the non-zero value is returned. Find the appropriate leaf page through the find_leaf function, and if there is a key found in the leaf page, ret_val contains the value corresponding to the key, and val_size contains the size of the value. If search operation works successfully, return 0.
- `db_insert`: It is an API that provides an insert operation. The root page number of the current table is received from the header page through get_rootnum. If root_num is 0, call start_new_tree, otherwise proceed with insertion through insert_into_leaf or insert_into_leaf_after_splitting. If the insertion is successful, return 0. Otherwise, return non-zero value.
- `db_delete`: It is an API that provides deletion operations. After getting the root num from the header page through get_rootnum, return the non-zero value if the root does not exist. After that, find the appropriate leaf page and call delete_entry to proceed with the deletion operation. If the deletion is successful, return 0. Otherwise, return non-zero value.
- `init_db`: It is an API that initializes DBMS. Mapping the table_id and file descriptor is performed by the disk space manager, and the header page is also managed by the disk space manager, so there is nothing to do yet.
- `shutdown_db`: It is an API that shuts down DBMS. Call file_close_table_files from the inside. This closes all open files.