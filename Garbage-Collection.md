# Garbage Collection
FastCode's garbage collection practices are meant to be simple and consistent. 

## Variable Types
There are two main variable types that determine when it get's freed.

### Static Variables
Any static variable, defined using the ```static``` keyword preceding the identifier, doesn't get freed until the program exits. It can be accessed anywhere in the program, regardless of the current call frame's context.

For example,
```
static my_var = 7
```
defines a static variable. Keep in mind that ```my_var``` is accessible all through the program.  

### Standard Variables
A standard variable, defined by setting any identifier to a value, get's deleted the moment it _falls out of context_.

For example, 
```
proc my_function() {
    my_var = 7
}
my_function()
```
```my_function``` is called, and a context is defined at the very beginning. When ```my_var``` is declared, it's being declared in ```my_function```'s context. When ```my_function``` exits, it's context deletes all the variables defined in ```my_function```, with a few exceptions.