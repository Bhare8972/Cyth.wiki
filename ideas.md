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

somehow dimensionality of containers will need to be handled. So that if [] operator is called, compiler can have an idea if anouther container is returened or not? .. This can PROBABLY be handled with overloading and normal return types. Note that there will be a built-in span type that has litterals that look like START:END:SKIP

multi-threading

## side-effects

It may be nice to be able to require certain functions (like addition) to not have side effects. One way to do this is to label each function if it does no does-not have side-effects. Built-in functions have built-in labels. Written functions only have no-side effects if they do not call any function that has a side-effect. 

It will then be possible to REQUIRE a function has no side-effects with a decorator (like @no-side-effects). Certain overloaded operators will ALWAYS require no side effects (addition, etc...)

Debugging will be a pain here. SO maybe there will need to be a debug-block, and code inside it is exempt from the side-effect rule, and is not included if compiler is not in debug state.

Another issue is in-place operators (like +=). So maybe a second level of slightly-less-strict no-side-effects  (maybe few-side-effects)? which allows effects to the owning object but nothing else. 




