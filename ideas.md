need to talk about different types of objects:

class, enum, unique

concepts (like a base class, but doesn't literally need to inherit from it)
auto in function arguments, automatically generated concept
      auto in function arguments may not be much faster, as function calls still need to be generic.




break should be able to break out of multiple loops.
IE: break and break 1 are the same.  break 2 will break out of two loops (present and one outer, etc). If the number is larger then available loops in function, then compilor will error.




Different types of assignment? Necisary for control and consistance (especially since functions are always pass by reference).

a = b ## this is like C. the state of b is copied to a. If a is a var, and same type as b, then state is copied (a does not point to b). If a and b are different types, error is thrown (also check compatible operators?). If a is a var of type None, new memory is allocated and b is copied in, a still does not point to b.

a <- b ## similar to python. If a and b are both var, then a will point to b. If a is not var, there is compiler error. If b is not var, then acts like a = b will a is empty var (a will not point to b in this case).

we also have a referance opperator: refOf( b ). If b is var, just returns b. If b is not var, returns a var that referances b. If that var is accsessed after b is deconstructed, then an error is thrown.

C tools;
setjmp and longjmp for simple exceptions, but they clober the stack. libunwind may be useful for stack crawling.
offsetof is macro for inspecting structs. Use to make a symbol table. 

Functions should have operators like python (start with @ symbol).
Constructors can be followed by @varname( stuff ) to choose constructor of members.

We may need macros. (technically refOf is a macro)




