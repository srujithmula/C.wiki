
 ## **Does printf call write or does write call printf?**
_**printf calls write.**_
printf includes an internal buffer so, to increase performance, printf may not call write everytime you call printf. printf is a C library function. write is a system call and as we know system calls are expensive. On the other hand, printf uses a buffer which suits our needs better at that point


## **Pointers vs Arrays**
_pointers * can point to any type of memory while C arrays [] can only point to memory on the stack._ _**In a more common case, pointers will point to heap memory in which case the memory referred to by the pointer CAN be modified**_.

## sizeof
_**sizeof**_ is a special operator. Really it's something the _compiler substitutes in before compiling the program_ because the size of all types is known at compile time. When you have sizeof(char*) that takes the size of a pointer on your machine (8 bytes for a 64-bit machine and 4 for a 32 bit and so on). When you try sizeof(char[]), the compiler looks at that and substitutes the number of bytes that the entire array contains because the total size of the array is known at compile time.

