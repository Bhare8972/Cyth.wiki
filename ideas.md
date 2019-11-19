need to talk about different types of objects:

class, enum, unique

concepts (like a base class, but doesn't literally need to inherit from it)
auto in function arguments, automatically generated concept
      auto in function arguments may not be much faster, as function calls still need to be generic.




break should be able to break out of multiple loops.
IE: break and break 1 are the same.  break 2 will break out of two loops (present and one outer, etc). If the number is larger then available loops in function, then compilor will error.



C tools;
setjmp and longjmp for simple exceptions, but they clober the stack. libunwind may be useful for stack crawling.
offsetof is macro for inspecting structs. Use to make a symbol table. 

Functions should have operators like python (start with @ symbol).
Constructors can be followed by @varname( stuff ) to choose constructor of members.


Need to define macros.




