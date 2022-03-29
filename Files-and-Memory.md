# Files and Memory
This page is mostly to offer a big picture of the file and memory system of Weenix and hopefully help with tying all of the different pieces of Weenix together. 

## VFS 
**Vnodes and Files** 
- difference vetween a vnode and file? 
    - file that is open by a process. This is specific to the process and is referenced by a fd. The `file_t` is set up in the process's file descriptor table when `do_open` is called. 
- vnodes are shared among processes 
    - They are kernel memory objects that represent an open file and they have a variety of operations that manipulate the data that they represent. 
    - They can represent files, directories, block devices, and character devices. 

**Maintainence of vnodes**

- What is the point of reference counting?
    - When should the reference count of a vnode be incremented? 
    - How is a vnodes reference count different from that of a file? 
- When should a vnode be locked?
    - When you call an underlying vnode operation. When you lock a vnode, you aren't actually locking the vnode itself, rather you are locking the memroy object that underlies a vnode. 

## S5FS 
**How do vnodes relate to inodes?**
    - inodes are the counterpart to the vnodes. They are specific to the file system.  

**What are mobj's?**
These are operating system abstractions for the memory cache 
 There are a couple different types of memory objects.  

**What are page frames?**
- How do they relate to memory objects 

**How do memory objects relate to the code for the disk?**
- Anything that is on disk is cached in the block device's memory object 
 

## VM (169/267 only)
**How do virtual page numbers related to page frames?**
- page frame numbers vs. virtual page numbers, what are their differences? 

- how do vmareas translate into memory objects 
- which are actually virtual addresses and which are real addresses 

