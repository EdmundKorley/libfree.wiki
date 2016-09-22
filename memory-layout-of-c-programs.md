**Memory layout of C programs**

Each process in a multi-tasking OS runs in its own memory sandbox - know as its **virtual address space**. If your computer is 32-bit, this is always 4GB block of memory addresses, mapped to physical memory by **page tables** (consulted by CPU and maintained by OS kernel).

![User/Kernel Memory Split](http://static.duartes.org/img/blogPosts/kernelUserMemorySplit.png)

When different programs run, the process switching means that different distribution of memory are occupied at different times:

![Process switching](http://static.duartes.org/img/blogPosts/virtualMemoryInProcessSwitch.png)

The memory representation of a C program can be delineated into the following parts:

![Std segment layout of a Linux process](http://static.duartes.org/img/blogPosts/linuxFlexibleAddressSpaceLayout.png)
![GeekForGeeks](http://cs-fundamentals.com/assets/images/code-data-segments.png)

Memory can be just thought of a *really* long line of labelled bytes, each bytes being 8 bits. This long row can be visually partitioned into the above parts.

The **stack frame** refers to the amount of memory allocated for execution of function call. Calculated when program is compiling.

The **heap** is a large free pool of memory available to the programmer to repeatedly request.

For: 

```c
int main() {
    int a; // goes on stack
    int *p;
    p = (int *)malloc(sizeof(int));
    // pointer p goes on stack, as part of stack frame for main
    // but actual allocated strip of bytes it points lives in heap
}
```

I. **Text segment**

This is the machine code that the CPU executes. This segment is usually shareable so only a single copy needs to be in memory and it is often read-only.

II. **Initialized data segment** (aka data segment)

Contains variable that are specifically initialized in the program. For example:

```c
int maxcount = 99;
```

Think of a data segment as a piece of virtual address space for a program, containing global and `static` variables that have been initialized by the programmer. It is not read-only as values of variables can be altered at run-time. You can separate this section into **read-only** and **read-write**, a statement like `const char s[] = "hello"` going in the former, and `char s[] = "bye"` going in the latter.

II. **Uninitialized data segment** (aka bss - block started by symbol - segment)

For global and `static` uninitialized variables. Data here is initialized by the kernel to arithmetic 0 or `NULL` pointers before program starts executing.

III. **Stack** 

This is where automatic variables are stored. Each time a function is called, the address of where to return to and certain info about the caller's environment (i.e. machine registers) are saved on the stack.
The newly called function then allocates room on the stack for its automatic and temporary variables. This is how recursive calls in C work - each time a recursive function calls itself - a new stack frame is used - so that one set of variables don't mess with variables from another instance of the function.




