All these functions, sans our custom implementation, exist in the `string.h` standard header.

```c
void *memset(void *s, int c, size_t n);
/* 
** Fills first n bytes if memory pointed to by s, with the value c.
** Returns original pointer s essentially? 
*/
```

`memset` is a foundational kind of a routine, so it makes sense to implement this first. We get a `void *` pointer to some strip of memory, `| 0x0 | 0x1 | 0x2 | 0x3 | ... |` with each bucket being **one byte**. 

In order to effectively read and write to these individual buckets, we should cast the pointer to this memory as a `char *` type otherwise we won't be able to effectively manipulate this memory. Since each char is **one byte**, it nicely correlates to each bucket of memory being **one byte**. This is in line with the function's interface calls often look like `memset(buffer, '\0', 10)`.

`memset` takes an int mainly for legacy reasons, it should be an `unsigned char` - the max value of which is 255 (also the upper bound of the extended ASCII table). Our internal implementation should cast it as such.

```c
void bzero(char *s, int n); 
/*
** Copies n bytes, each with a value of zero, into string s.
*/
```

This relatively straightforward, as it will be essentially an overlay on `memset` where our value to be filled is `0` aliased as `\0`.

```c
void *memcpy(void *dest, const void *src, size_t n); 
/* 
** Copies n bytes from memory area src to memory area dest.
** The memory areas must not overlap.
** Use memmove(3) if the memory areas do overlap.
*/

void *memccpy(void *dest, const void *src, int c, size_t n);
/* 
** Copies no more than n bytes from memory area src to memory area dest, 
** stopping when the character c is found. If the memory areas overlap, 
** the results are undefined.
** Returns a pointer to the next character in dest after c, 
** or NULL if c was not found in the first n characters of src.
*/

// memcpy really shines when you are trying to copy some generic, usually less structured, memory from one location to another:
node_t n = {.isvalid = 1, .size = 367, .next = NULL};
node_t *n2;
char buffer[4096];

memcpy(buffer+10, &n, sizeof(node_t));
n2 = (node_t*)(buffer+10);

printf("n2 = %d, %d, %p\n", n2->isvalid, n2->size, n2->next);
```

`memcpy` seems distinct enough for it and its related functions to be implemented next. We probably need to check if memory between `dest` and `src` overlaps, in which case we return `NULL`? Nope, its up to the programmer to know that these two buffers don't overlap.

We essentially iterate through both buffers, copying over each byte over until we have copied `n` bytes. What if one of the buffers is less than `n` bytes? I suppose it's the responsibility of the programmer to make sure `n` is less than number of allocated bytes for both `src` and `dest`.

We cast the memory pointers to `char *` so we can manipulate individual bytes, and essentially copy over byte by byte from the `src` into the `dest`. For `memccpy`, if we hit that a given byte is equal to `c` (as an unsigned char), then we terminate the process.

```c
void *memmove(void *dest, const void *src, size_t n);
/* 
** Copies n bytes from memory area `src` to memory area `dest`.
** The memory areas may overlap: copying takes place as 
** though the bytes in `src` are first copied into a temporary array 
** that does not overlap `src` or `dest`, and the bytes are then copied 
** from the temporary array to `dest`.
** Returns a pointer to `dest`.
*/
```

`memmove` deals with overlapping buffers by using an intermediary buffer we can implement this by first using `memcopy` to an intermediary buffer (remember to `free` this!) then another `memcopy` routine for the `dest` buffer.

```c
void *memchr(const void *s, int c, size_t n);
/* 
** scans the initial n bytes of the memory area pointed to by s for the first instance of c.
** Both c and the bytes of the memory area pointed to by s are interpreted as unsigned char.
*/
void *memrchr(const void *s, int c, size_t n);
/* 
** like the memchr() function, except that it searches backward from
** the end of the n bytes pointed to by s instead of forward from the beginning.
** both memchr() and memrchr() functions return a pointer 
** to the matching byte or NULL if the character does not 
** occur in the given memory area.
*/

void *rawmemchr(const void *s, int c);
/* 
** similar to memchr(): but it assumes (i.e.,
**       the programmer knows for certain) that an instance of c lies
**       somewhere in the memory area starting at the location pointed to by
**       s, and so performs an optimized search for c (i.e., no use of a count
**       argument to limit the range of the search).  If an instance of c is
**       not found, the results are unpredictable.  The following call is a
**       fast means of locating a string's terminating null byte:
**
**           char *p = rawmemchr(s, '\0');
**
**       The rawmemchr() function returns a pointer to the matching byte, if
**       one is found.  If no matching byte is found, the result is
**       unspecified.
*/
```

Here we implement a search for a given byte in the memory, returning address for the first occurrence of that byte. `memchr` starts from beginning address, while `memrchr` starts from terminus address. Use `rawmemchr` if you know byte exists as is in the memory strip, we can use an optimized search algorithm here. It looks like the standard implement is a highly-optimized low-level search but we will use binary search just for kicks 😄 

```c
int memcmp(const void *s1, const void *s2, size_t n);
/*
** Compares the first n bytes (each interpreted as
**       unsigned char) of the memory areas s1 and s2.
**
**       returns an integer less than, equal to, or
**       greater than zero if the first n bytes of s1 is found, respectively,
**       to be less than, to match, or be greater than the first n bytes of
**       s2.
**
**       For a nonzero return value, the sign is determined by the sign of the
**       difference between the first pair of bytes (interpreted as unsigned
**       char) that differ in s1 and s2.
**
**       If n is zero, the return value is zero.
*/
```

Like `strcmp`, but at the byte level. `s1 - s2` is the direction we want our difference in.

Our custom implementations 🌟:

```c
void *ft_memalloc(size_t size);
/* 
** Allocates (with malloc(3)) and returns a “fresh” memory area.
** The memory allocated is initialized to 0. If the allocation fails, the function returns NULL.
** Takes in size of memory to be allocated. Returns a pointer to the allocated memory.
** can use malloc(3)
*/
```

We can back this with a `malloc` call followed by a `bzero`.

```c
void ft_memdel(void **ap);
/* 
** Takes as a parameter the address of a memory area that needs to be freed with free(3), 
** then puts the pointer to NULL.
*/
```

We can `free` this memory in a pretty straight-forward fashion. [How does `free` know when to stop?](http://stackoverflow.com/a/1518718). Apparently, when you allocate memory there is slightly more not-really-accessible memory (the header) that is allocated to store information about how big the block is. This is information is used in the `free` call.

```
 ____ The allocated block ____
/                             \
+--------+--------------------+
| Header | Your data area ... |
+--------+--------------------+
          ^
          |
          +-- The address you are given
```