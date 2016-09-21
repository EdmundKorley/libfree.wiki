**A brief on what Moulinette is looking for.**

Optimize the order in which you are going to implement these functions. We have gotten a head start on that by grouping the functions that are to be written into buckets and further sort these buckets as we do research on their respective categories.

Obey the lovely Norminette.

Functions should not segfault, bus error, 'double free', etc. Any error will result in a 0 😱.

All heap allocated memory must be properly freed when necessary.

Submit a Makefile which will compile your source files to a static library file called `libft.a`. This Makefile should contain the following rules: `$(NAME)`, `all`, `clean`, `fclean`, `re`.

You are only allowed three functions: `malloc(3)`, `free(3)`, and `write(2)`. Thus you have to include `stdlib.h` and `unistd.h` for access to these. You are also allowed to include `string.h` for access to the `NULL` constant and type `size_t`, but anything else inside of it is forbidden.

Write unit tests!

No global variables. Forbidden.

If you need sub-functions to write a complex function, you must define these functions as `static` - http://codingfreak.blogspot.com/2010/06/static-functions-in-c.html

When dealing with `void *` types, avoid implicit casts:

```c
char *str;

str = malloc(42 * sizeof(*str)); /* Wrong ! Malloc returns a void * (implicit cast) */
str = (char *) malloc(42 * sizeof(*str)); /* Right ! (explicit cast) */
```

Some standard library functions require use of the `restrict` qualifier - a holdover from the c99 standard - don't use it or try to interpolate your `gcc` step with `-std=c99`!