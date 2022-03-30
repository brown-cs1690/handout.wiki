# Files and Memory
This page is mostly to offer a big picture of the file and memory system of Weenix and help with tying all of the different pieces of the memory subsystem of Weenix together. 

## VFS 
**Vnodes and Files** 
- What is the difference between a `vnode_t` and `file_t`? 
    - A file is opened by a process by calling `open` (which will eventually call your `do_open` implementation in `vfs_syscall.c`). And whithin `do_open`, a `file_t` is set up in the process's file descriptor table when `do_open` is called. In other words, a `file_t` is specific to the process and is referenced by a file descriptor. On the other hand, vnodes are shared among processes. 
- What is a vnode?
    - They are kernel memory objects that represent an open file and they have a variety of operations that manipulate the data that they represent. 
    - They can represent files, directories, block devices, and character devices. 
- What exactly are vnodes? 

**Maintenance of vnodes**
- Why do we need reference counting for vnodes?
    - When should the reference count of a vnode be incremented? 
    - How is a vnodes reference count different from that of a `file_t`? 
- When should a vnode be locked?
    - When you call an underlying vnode operation. When you lock a vnode, you aren't actually locking the vnode itself, rather you are locking the memory object that underlies a vnode. 

## S5FS 
**Inodes and Vnodes**

- How do vnodes relate to inodes?
    - inodes are the counterpart to the vnodes. They are specific to the file system.
- What exactly are inodes?
    - Where is the data for an inode stored? 
    - Is the data that the inode represents stored with the inode? 
    - Do the direct blocks and indirect block actually store the data that the inode represents? 
- What are `s5_node_t`s? How does it contain the vnode and the inode? 
    - See fs_vnode_allocator in s5fs_mount()
- When should inodes be marked as dirty? 

**Memory Objects**   

- What are `mobj_t`'s?
    - These are operating system abstractions for the memory cache 
    - There are a couple different types of memory objects. 
    - In S5FS, you will be working with the memory objects for vnodes and block devices.

- What are page frames? And how do they relate to memory objects? 
    - Page frames are the same size as file and data blocks, which is 4096 bytes. A page frame is where the data of the memory object resides. A memory object is essentially a collection of page frames. 

- How do I translate a file block into a disk block? What is the difference between the two? 

- What are sparse blocks? 

- How do memory objects relate to what is stored on disk?
    - The disk on Weenix is represented as a block device, which is a device that accesses data in terms of blocks (in comparision to character devices that transfer/receive a single character/byte)
    - The code that you have written in sata.c will eventually be called: `sata_read_block` and `sata_write_block` as these routines will read from and write data to disk. 
    - Anything that is on disk is cached in the block device's memory object 

- Difference between the file system's memory object and the vnode's memory object? 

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