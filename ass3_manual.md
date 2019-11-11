### Quick guide to assignment 3

1. The first step you need to do is that you should initialize data structure for memory blocks by using  `memoryList` under  `/* TODO: Initialize memory management structur*/`. Here is how to create the first node for double linked list and to assign it to the head: 

```c
head = (struct memoryList*) malloc(sizeof (struct memoryList));
head->last = NULL; 
head->next = NULL;
head->size = sz; // initialy the first block size is equals to the memory pool size. 
head->alloc = 0;  // not allocated
head->ptr = myMemory;  // points to the same memory adress as the memory pool
```

2. Now you can begin implementing `mymalloc`, where a new block (a node in double linked list) should be created, when the function is called. Here's how the double linked list should look after calling `mymalloc(100)` and `mymalloc(50)`: 

```
Initialy one node (block) which size is equal to the whole memory pool
null <- 500 -> null

Efter mymalloc(100) two nodes 
null <- 100 <-> 400 -> null

Efter mymalloc(50) three nodes
null <- 100 <-> 50 <-> 350 -> null

and so on.
```

3. In order to debug your implementation you can run:

- `make`
- `./mem -try first` (if you implementing first-fit)

- Note : it is required that you have implemented at least `print_memory()`, where you should basically loop the double linked list and print the size of each node and if they are allocated or not

