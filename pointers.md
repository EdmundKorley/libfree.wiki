# an important video about pointer arithmetic and associated gotchas

https://www.youtube.com/watch?v=SKa6d9bUlO0&index=2&list=PL9IEJIKnBJjFJll5-WYYvTYspFtGUTB-_

takeaways:
- when you are doing pointer arithmetic, you traversing by **x** bytes where **x** is the `sizeof` data type that the pointer is pointing to. so `int *` would be 4 bytes, `char *` 1 byte, etc.
