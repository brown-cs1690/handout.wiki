# Files and Memory
This page is mostly to offer a big picture of the file and memory system of Weenix and help with tying all of the different pieces of the memory subsystem of Weenix together. 

## VFS 
**Vnodes and Files** 
- What is a vnode?
    - They are kernel memory objects that represent an object in the file system and they have a variety of operations that manipulate the data that they represent: reading, writing, linking, etc. 
    - They can represent files, directories, links, block devices, and character devices. 
- What is the difference between a `vnode_t` and `file_t`? 
    - A file is opened by a process by calling `open` (which will eventually call your `do_open` implementation in `vfs_syscall.c`). And whithin `do_open`, a `file_t` is set up in the process's file descriptor table when `do_open` is called. Each file will have a pointer to its corresponding vnode. 
    - A `file_t` is specific to the process and is referenced by a file descriptor. Vnodes, on the other hand, are shared among processes. 

**Maintenance of vnodes**
- Why is reference counting necessary for vnodes? 
    Reference counting is important for maintaining a count
    - When should the reference count of a vnode be incremented? It should be incremented when you are copying the vnode to a pointer that might outlive the original pointer. It also indicates the the vnode is in use. 
    - How is a vnodes reference count different from that of a `file_t`? 
- When should a vnode be locked?
    - You should be locking a vnode when invoking one of its operations. Note that when you lock a vnode, you aren't actually locking the vnode itself, rather you are locking the memory object that underlies a vnode. This is in the event that the operation blocks (when interacting with disk). 

## S5FS 
**Inodes and Vnodes**

- How do vnodes relate to inodes?
    - Inodes are the file system counterpart to the vnodes. They are specific to the file system and they are stored on disk (where as vnodes are stored in kernel memory). 
- What exactly are inodes?
    - They represent data that is stored on disk, and inodes themselves are stored on disk. However, the data that they represent are not stored with the inode on disk, instead the inode will use its direct block and indirect blocks to keep track of the data that it represents is stored.  
    - Do the direct blocks and indirect block actually store the data that the inode represents? 
        - No, these are just block numbers the refer to where the data is stored on disk. You will have to call `s5_get_disk_block` to get a page frame with the data. 
- What are `s5_node_t`s? How does it contain the vnode and the inode? 
    - See fs_vnode_allocator in s5fs_mount()
- When should inodes be marked as dirty? 
    - Marking an inode as dirty means that the changes that you made will be flushed to disk. Thus when you rerun weenix, you should be able to see the changes that were made to the file system. 

**Memory Objects**   

- What are `mobj_t`'s?
    - These are operating system abstractions for the memory cache.  
    - There are a couple different types of memory objects: 
        - vnode --> used for files 
        - anonymous --> used for memory regions such as the stack or the heap 
        - shadow --> used for copy on write when implementing fork. 
        - block devices --> used for representing the file system on disk. 
    - In S5FS, you will be working with the memory objects for vnodes and block devices. 

- What are page frames? And how do they relate to memory objects? 
    - Page frames are the same size as a block of data, which is 4096 bytes. A page frame is where the data of the memory object resides. A memory object maintains a linked list of page frames. The data of a pageframe is referred to by `pf_addr`. 
    - There is also a pagenum stored within a page frame, that 

- How do I translate a file block into a disk block? What is the difference between the two? 
    - A file block number indicates which block of the file you are referring to from the offset of the start of the file. For instance, if you were at an offset at 5000 bytes in the file, you would be at file block number 1. This number is not where the corresponding disk block number, to convert between the two, you will use the routine `s5_file_block_to_disk_block` and you will use the direct block and indirect block number to "convert" between the two. 

- What are sparse blocks? 
    -  Blocks of all zeros (i.e. does not contain any data). 

- How do memory objects relate to what is stored on disk?
    - The disk on Weenix is represented as a block device, which is a device that accesses data in terms of blocks (in comparision to character devices that transfer/receive a single character/byte)
    - The routines that you have written in sata.c (or that has been written for you) will eventually be called: `sata_read_block` and `sata_write_block` as these routines will read from and write data to disk, which will be called with calls to `blockdev_fill_pframe` and 
    - Anything that is on disk is cached in RAM will be in the block device's memory object. 

- Difference between the file system's memory object and the vnode's memory object? 
    - The file system memory object will store non-sparse cached data blocks from disk. The vnode's memory object will store sparse page frames. 

- When should a page frame be marked as dirty?
    - When you are trying to write to a pframe. 

- Sample call stack for getting a pframe:
 

## VM (169/267 only)
** VMAreas and Memory Objects ** 

- Difference between a vmarea and a memory object? Are both of these virtual memory addresses?

- How do vmareas translate into memory objects? What kind of memory objects are used? 

- What is the point of using vmareas? How does it relate to the pagetable? 

- Why exactly do you need an offset into a memory object?

- What are the different kinds of memory objects? 
    - Which mobj operations are implemented by which kinds?

- How are virtual page numbers related to page frames?

- Page frame numbers vs. virtual page numbers, what are their differences?
    - Page frame numbers refers to the disk block number 
    - Virtual page numbers are the virtual address shifted to the right be 12 bits. 

- What does it mean for a file to be mapped in the address space? 

- Why do we work on the page granularity rather than address granularity?

- When are the vmmap operations being called? When are vmmap_read and vmmap_write being called? 


#### Questions for Tom
- Why are sparse blocks cached in a file's vnode at all?
- Why do we lock vnodes and their memory object? Is it because that we are modifying the list of pframes? 
- When should reference counts be incremented? Is there ever a case in which we don't increment the reference count of a local variable and another process affects the reference count? 
    - https://piazza.com/class/kjx9q48qro14cf?cid=450
- Why are pframes locked in addition to memory objects? Isn't it enough that the memory objects are locked? 

#### Things for the stencil
- Increased documentation for the pagetables 
    - https://piazza.com/class/kjx9q48qro14cf?cid=738
- Increased documentation for the mobj operations 
- More documentation for sata.c -- why do blocks need to be converted into sectors? 
- More documentation for how things are being set up. For instance, when is s5fs_get_pframe set to be the get_pframe function 
- What gets mapped in initially in the pagetables? 