# Files and Memory
This page is mostly to offer a big picture of the file and memory system of Weenix and help with tying all of the different pieces of the memory subsystem of Weenix together. 

## VFS 
**Vnodes and Files** 
- What is a vnode?
    - They are kernel memory objects that represent an object in the file system and they have a variety of operations that manipulate the data that they represent: reading, writing, linking, etc. 
    - They can represent files, directories, links, block devices, and character devices. 
- What is the difference between a `vnode_t` and `file_t`? 
    - A file is opened by a process by calling `open` (which will eventually call your `do_open` implementation in `vfs_syscall.c`). Within `do_open`, a `file_t` is set up in the process's file descriptor table. Each file will have a pointer to its corresponding vnode. 
    - A `file_t` is specific to the process and is referenced by a file descriptor. Vnodes, on the other hand, are shared among processes. 

**Maintenance of vnodes**
- Why is reference counting necessary for vnodes? 
    - Reference counting is important for maintaining a count of all the places where a vnode is currently being used, since they are shared by many processes. Once the reference count of a vnode drops to 0, it can be cleaned up and its memory reused.
- When should the reference count of a vnode be incremented? 
    - One place that it should be incremented when you are copying the vnode to a pointer that might outlive the original pointer. It also indicates that the vnode is in use. 
- How is a vnodes reference count different from that of a `file_t`? 
    - A `file_t`'s reference count indicates how many times a `file_t` has been referenced—in other words, the number of file descriptor entries that refer to it. The reference count of it's corresponding vnode will increase when the file is created and it will decrement when the file's reference count drops to zero. 
- When should a vnode be locked?
    - You should be locking a vnode when invoking one of its operations. Note that when you lock a vnode, you aren't actually locking the vnode itself, rather you are locking the memory object that underlies a vnode. This is so that access to the memory object's list of page frames will be protected in the event that an operation blocks (when interacting with disk). TODO: Are there other reasons?

## S5FS 
**Inodes and Vnodes**

- How do vnodes relate to inodes?
    - Inodes are the file system counterpart to the vnodes. They are specific to the file system and they are stored on disk (where as vnodes are stored in kernel memory). 
- What exactly are inodes?
    - They represent data that is stored on disk, and inodes themselves are stored on disk. The inode keeps track of the data blocks associated with it using a list of block numbers (some stored in the inode itself (direct blocks) and some stored in a separate "indirect" block) that can point to blocks scattered throughout the disk. 
    - Do the direct blocks and indirect block actually store the data that the inode represents? 
        - No, these are just block numbers that refer to where the data is stored on disk. You will have to call `s5_get_disk_block` to get a page frame with the data. 
- What are `s5_node_t`s? How does it contain the vnode and the inode? 
    - `s5_node_t`s contain both an inode and an vnode (and whether the inode is dirty) that correspond to the same filesystem object.
    - See `fs_vnode_allocator` in `s5fs_mount`—it's initialized to allocate objects the size of an `s5_node_t`, which means when a vnode is created in `__vget`, it will be the correct size. 
    - The inode and vnode of the `s5_node_t` are initialized within `s5_read_vnode`. 
- When should inodes be marked as dirty? 
    - Marking an inode as dirty means that any changes you have made to it will be flushed to disk. Thus when you rerun Weenix (after halting), you should be able to see the changes that were made to the file system. 
    - TODO: Should an inode be marked dirty when the *data* of the file it represents has been modified? Should mention here

**Memory Objects**   

- What are `mobj_t`'s?
    - These are operating system abstractions for the memory cache.  
    - There are a couple different types of memory objects (see `mobj_type_t` in `mobj.h`): 
        - Vnode (`MOBJ_VNODE`) --> Used to cache the sparse blocks of files. TODO: Is this understanding correct?
        - Anonymous (`MOBJ_ANON`) --> Used for memory regions such as the stack or the heap which do not have a file on disk backing them 
        - Shadow (`MOBJ_SHADOW`) --> Used for copy-on-write when implementing `fork`. 
        - Block devices (`MOBJ_BLOCKDEV`) --> Used for caching blocks from the disk in memory. TODO: Check this
    - In S5FS, you will be working with the memory objects for vnodes and block devices. 

- What are page frames? And how do they relate to memory objects? 
    - Page frames are the same size as a block of data, which is 4096 bytes. Page frames are where the data of the memory object resides. A memory object maintains a linked list of page frames. The data of a pageframe is referred to by its `pf_addr` field. 
    - The `pagenum` field within a page frame indicates the corresponding disk block number for the data stored within the page frame.
    TODO: This is not always the case in VM (I think). 

- How is a file block number translated into a disk block number? What is the difference between the two? 
    - A file block number indicates which block of the file you are referring to from the offset of the start of the file. For instance, if you were at an offset of 5000 bytes into the file, you would be within file block number 1 (5000 / 4096 is equal to 1). Because file blocks are not necessarily stored contiguously (one next to the other) on disk, the file block number needs to be translated into a disk block number before it can be accessed. To convert between the two, you will use the routine `s5_file_block_to_disk_block` (which itself makes use of the direct block numbers stored in the inode as well as its indirect block to lookup the corresponding disk block, its behavior is also different depending on whether you are writing or reading to the block). 

- What are sparse blocks? 
    -  Blocks of all zeros (i.e. that do not contain any data) are considered "sparse." In an inode or indirect block, they are denoted with a disk block number of 0. 

- How do memory objects relate to what is stored on disk?
    - The disk on Weenix is represented as a block device, which is a device that accesses data in terms of blocks (in comparision to character devices that transfer/receive a single character/byte at a time)
    - The routines that you have written in `sata.c` (or that have been written for you) will eventually be called any time the disk is accessed. `sata_read_block` and `sata_write_block` will read from and write data to disk, which will be called with calls to `blockdev_fill_pframe`. 
    - Anything from the disk that is cached in RAM will be in the block device's memory object. In other words, any disk block that is not sparse will be cached in the block device's memory object. 

- Difference between the file system's memory object and the vnode's memory object? 
    - The file system memory object will store non-sparse cached data blocks from disk. The vnode's memory object will store sparse page frames. 

- When should a page frame be marked as dirty?
    - When you are writing to it.

## VM (169/267 only)
**Vmareas and Memory Objects** 

- What is the difference between a vmarea and a memory object? Are both of these virtual memory addresses?
    - A vmarea, as the name suggests, represents an area of virtual memory. And instead of keeping track of addresses in terms of address granularity, we do so at the page granularity. This is because it's difficult to maintain permissions at the level of address granularity. 
    - It keeps track of the starting and ending page, permissions of that particular area, and its corresponding memory object. 
    - The memory object of the vmarea contains a pointer to its memory object (actual backing for this region of addresses: file, device, region such as the stack etc.)
    - The memory objects that you'll be working with include shadow objects (used to facilitate copy-on-write with fork) and anonymous objects (used to back regions of memory such as the stack and heap). 

- What is the point of using vmareas? How do they relate to page tables? 
    - We use vmareas to get the memory object 

- Why exactly do you need an offset into a memory object?
    - When you map in a file into the address space, you don't necessarily need to start at location 0, thus when you map in a file starting at an offset you need some way of accounting for that when trying to access a certain virtual address from that vmarea. 

- What are the different kinds of memory objects? 
    - Which mobj operations are implemented by which kinds?

- How are virtual page numbers related to page frames?

- Page frame numbers vs. virtual page numbers, what are their differences?
    - Page frame numbers 
    - Virtual page numbers are the virtual address shifted to the right be 12 bits. 

- What does it mean for a file to be mapped in the address space? 
    - This happens when a user uses the mmap the system call. 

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