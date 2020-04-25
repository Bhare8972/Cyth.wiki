need to talk about different types of objects:

class, enum, unique

concepts (like a base class, but doesn't literally need to inherit from it)
auto in function arguments, automatically generated concept
      auto in function arguments may not be much faster, as function calls still need to be generic.




break should be able to break out of multiple loops.
IE: break and break 1 are the same.  break 2 will break out of two loops (present and one outer, etc). If the number is larger then available loops in function, then compilor will error.


Functions should have operators like python (start with @ symbol).



Need to define macros.


discuss generic containers, and how they will be designed/optimized. 

    array will contain generic pointers, but will copy the data
    array< type > will be a C-like sequential container
    array< var > will contain generic pointers, but will NOT copy data, just references
    array< var<type> > will contain points and NOT copy data, just uses/stores references to particular type

multi-threading


