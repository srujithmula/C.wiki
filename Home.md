
## # **Does printf call write or does write call printf?**
_**printf calls write.**_
printf includes an internal buffer so, to increase performance, printf may not call write everytime you call printf. printf is a C library function. write is a system call and as we know system calls are expensive. On the other hand, printf uses a buffer which suits our needs better at that point


## **Pointers vs Arrays**
_pointers * can point to any type of memory while C arrays [] can only point to memory on the stack._ _**In a more common case, pointers will point to heap memory in which case the memory referred to by the pointer CAN be modified**_.