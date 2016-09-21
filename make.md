>Makefile defines a graph of rules for creating a target (or targets) - it is to do the minimum amount of work needed to update a target to the most recent version of the source.

https://learnxinyminutes.com/docs/make/

**Automating builds with Makefiles**

https://www.youtube.com/watch?v=GExnnTaBELk

Learned a bit about a 'reverse' logical flow specifying dependencies for make files: 

```make
%.o: %.c
   gcc -c -o $@ $<
```


