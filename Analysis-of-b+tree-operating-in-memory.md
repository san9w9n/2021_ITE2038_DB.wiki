# Project2 Milestone2 - file index manager

# Analysis of b+tree operating in memory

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
- `insert_into_leaf_after_splitting`: This is the case where overflow occurs when a key value is inserted in the leaf node. Split the node, create a new leaf node, and move it from the split part to the old leaf. Thereafter, the first key of the new leaf is inserted into the parent node.
- `insert_into_person`: It is a function that puts a new key split and uploaded in the parent node.
- `insert_into_new_root`: split and try to insert a key into the parent node, but when the parent node does not exist, it is a function of creating a new root node.
- `insert_into_node_after_splitting`: If a key value is overflowed when a key is inserted to the parent node, split the node and add a new key value to the parent node of this node.

### Insert process

---

- Check the duplicates.

`insert → find → find_leaf → find → insert`

1. Determine whether a key value exists through the find function ⇒ find_leaf is called inside the find function. In this case, inside the find_leaf, an appropriate leaf node containing a key is returned to c of the find function. In this case, if c is NULL, it means that the tree is empty, so it returns NULL even in the find function. If c is not NULL, search for a key to insert in c (leaf node). If the key user want to insert already exists in c, return the record address corresponding to that key. If c is searched from beginning to end and the corresponding key does not exist, return NULL.
2. After the find call, inside insert ⇒ If the return value of the find function is not NULL, it means that the key to be inserted already exists in the leaf node, so return the address of the root without inserting it. Otherwise, implements insert operation.
- Create a value record.

`insert → make_record → insert`

1. Create a new record through the make_record function ⇒ Create a new record containing the value value through the make_record function and place the address of the record in the record* pointer inside the insert function.
- Start insert
    - **Case 1**: Empty tree
    
    `insert → start_new_tree → make_leaf → make_node → make_leaf → start_new_tree → insert`
    
    1.  Call make_leaf in start_new_tree ⇒ In make_leaf, invoke make_node to create a non-leaf node, replace it with a non-leaf node, and return the address of that node. After storing it in the root of start_new_tree, put the key and record that you want to insert into the pointer of the first key and record. Since the next leaf does not yet exist, the last pointer is NULL. After that, return the route. Automatically, in insert, the return value of start_new_tree is returned.
    
    - **Case 2**: Enough space for new key
    
    `insert → find_leaf → insert → insert_into_leaf → insert`
    
    1. Find the leaf node to which the key value will be entered. Through the find_leaf function, the leaf node in which the key value should be entered is stored in node*leaf.
    
    2. Insert the key value in the leaf node. Insert the key value in the leaf node through the insert_into_leaf function. After that, the insert ends.
    
    - **Case 3: No enough space for new key** **(split occur)**
    
    `insert → find_leaf → insert → insert_into_leaf_after_splitting → make_leaf → make_node → make_leaf → insert_into_leaf_after_splitting → cut → insert_into_leaf_after_splitting → insert_into_parent`
    
    1. Insert the key value in the leaf node. Since there is no space to put in the key, temp_keys and temp_pointers are temporarily created to contain the keys and pointers present in the corresponding leaf node. At this time, put the keys to be inserted according to the order of alignment.
    
    2. Create a new leaf node and split it. A new leaf node is created through the make_leaf function. After deciding where to split through the cut function, put the key and record before split point in temp_key in the original leaf node. After that, put the key and record from the split point in the newly created new_leaf.
    
    3. It delivers the new key value to the parent node. After split, the first key of new_leaf must be insert to the parent node. Therefore, insert_into parent is called.
    
    4. **After insert_into_parent call** over to computational process in internal node <br/>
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
  <br/>Inside the insert_into_node_after_splitting function, all keys and values, including the key to be temporarily inserted, such as split in the leaf node, are stored in temp_keys and temp_pointers. After designating the split point through cut, the value from split is transferred from the temp variable to the new_node newly created through split in the existing node and make_node. In this case, the parents of the child nodes from split should be changed to new_node. Thereafter, the first key of the new_node is inserted into the parent node through insert_into_parent.