
## # **Does printf call write or does write call printf?**
_**printf calls write.**_
printf includes an internal buffer so, to increase performance, printf may not call write everytime you call printf. printf is a C library function. write is a system call and as we know system calls are expensive. On the other hand, printf uses a buffer which suits our needs better at that point