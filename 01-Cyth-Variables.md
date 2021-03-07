
Cyth will be a statically typed language with a dynamic type. variable declarations look similar to C:

    int v=5
    float a
    a=6
ect...

Cyth built-in numeric types will be int, long, float, and double.  It is presently undecided how big int and long should be. These numeric types will support the standard mathematical operators:  +, - (unary and binary), *, /, %, ^ (power) . Numerics will be implemented in a manner analogous to C, none of Python's weird "there is only one 1" silliness. 

All variables will have a default initial value. For numerics this is 0. EG:

    long c  #c is guaranteed to be zero

Note that:
    int A( 6 )
Is also allowed, but is different from
    int A=6
The latter will first try constructors of the type of A (here int), and if none work, then well see if the RHS side can convert to the LHS type. The former only calls constructors of the LHS type.

Cyth will support standard update operators, all of which are statements, not expressions:
    v += 1
    v *= 9
    a /= 3

ect, for +,-,*,/,%, ^

Cyth will also have increment and decrement:

    a++
    v--

but these are PURELY statements, they do not return any values.

Cyth will also have a dynamic type, called 'var':

    var b=5  #b holds a float. 
    b="hi!"  #how holds a string
    var c    #c is empty, or holds 'none'

in Cyth, the dynamic type will be preferred over a static type, unless there is good reason to use the static type. To facilitate this, there will be a new declaration operator ' := '

    b := 5  # equivalent to var b=5

var types can be annotated to contain only one type. like:
    
    var<int> b   

variable b can only contain integers. This annotation is to allow for speed-ups when the type is guaranteed. This simple kind of annotation, however, will probably be rarely used as static variables may work just as well in this case. Note that in the case above, the variable 'b' is initiated as 'none', NOT 0. I am still deciding on the notation that should be used for annotation. If it should be < and >, or maybe { and }... 

var types will be implemented as shared pointers. Cyth will not natively support separate pointer or referance types. The var type will support both of these roles. In order to seamlessly integrate dynamic types, references, and whatnot, there will be three different assignment operators.

First is copy assignment, which acts like c/c++ assignment:

    int a
    var b
    var c
    a = 5
    b = 6
    c = b ## c will point to its own memory location. The data is copied.

Note that this is generally a shallow copy. Like in python, there will need to be a deep_copy operator.

The next is reference assignment, where the LHS will contain a reference to the RHS. If the reference is accessed after the memory is destructed, an error will be thrown (another option is that a reference is upgraded and copied to the heap if the variable on the stack is dealocated. This must happen at least sometimes).

    a <- 6 ## this will error, a is a static type and thus cannot hold a referance
    b <- 4*8 ## this will be legal. The result of the RHS expression will be stored in some way
    c <- b
    c++ ## b is now 4*8 + 1
    c = 2 ## b is still 4*8+1, copy assignment only copies into the immediate LHS

Finally, in order to support assignment through references we have reference copy assignment. 
 
    c <- b  ## c points to b. If c is accsesed when the data in b goes out of scope there will be an exception
    c <-= 6 ## b is now 6 as well

I am not crazy about having THREE assignment operators. However, this seems to be a natural consequence of mixing static and dynamic types, and wanting the operator to do the same predicable thing whether the LHS is a static or dynamic type. One possibility is to discard '<-=', and just roll it into '<-'. So, if the RHS is referancable (such as a variable), then '<-;' sets the LHS to point to the RHS. If the RHS is not referancable than the LHS points to a new memory location that the RHS is copied into.






Cyth will also have a bool type,  with the two literals: true, and false.  (note the fully lowercase). Cyth will fully support comparison operators: ==, <, >, <=, >=, and is. (is is an operator that compares pointers. returns true if the left hand side and right hand side are the same variable). Like in Python and Julia, these operators can be chained together in a mathematically correct manor.

Bool will, of course, have the normal operators  and, or, and not.  (but not &&, ||, !).

Variables can be cast implicitly, depending on the variable. Most variable casting will follow same rules as in Python and C. 

Still trying to decide on how to handle (if at all) explicit variable casting.

Cyth will have a builtin string type, which will have similar behavior as Python strings. They will be implemented in UTF8. This is obviously hard. My present idea is to have two arrays, one is a char array, and a parrallel array that will say where the code points start and stop. 

Cyth will also have builtin arrays, lists, and dictionaries, all of which have literals. lists (implemented as linked lists) and dictionaries (as binary trees) will have the same literals as in Python.

arrays are implemented as dynamic arrays (like C++ vectors), and have literals like python tuples. 

Not sure how to do arrays yet. One idea is to have two kinds of arrays, normal arrays will be always be one dimensional and be optimized for any data type (e.g.: var), and the math library will have dedicated N-dimensional numeric arrays. Another idea is to have one array type that does everything, and would act mostly like numpy arrays (currently my favorite). 

Since vectorizing over containers is awesome, Cyth implements vectored operators. Any operator on a container, that is followed by a *, is a vectored operator and ought to act (dependent on operator overload container implementation) over each object in the container. EG:

    l := [1,2,3]
    l *= 2  #l=[1,2,3,1,2,3], just like python
    l *=* 2 # a vectored operator, l=[2,4,6,2,4,6]
    l <* 3 #returns [true, false, false, true, false, false]
    l < 3  # throws exception. What does it mean for a linked list to be less than an integer?
    l="hi"
    l =* 6 # l=["hi", "hi", "hi", "hi", "hi", "hi"]
    l = 12.5  # l=12.5

Vectored operators is the reason why power operator is ^ and not **, as it is in Python.

containers can be annotated:
    list<int> A=[0,1,2]
    dict<string,int> B={"one":1, "two":2}
    var< array<double> > C = (1.0, 3.4)

Note that this is implemented as annotation, not C++ templeting. The difference is that the values are still being stored using a dynamic variable, but the compiler remembers that the var types are really just holding int, string, or whatever. This way we can do nice casts. Some types (e.g. arrays) could have internal optimizations for common types (like numeric types). 

    list<int> A=[0,1,2]
    B := A   # B is a copy of A, but does not carry the type annotations
    list<int> C=B  #expensive operation. Cyth will have to check that every value in B is an int.

Cyth has an auto keyword, that will detect types when information is available (compiler error otherwise).

    auto a = 5  # a is an int
    auto b  #compiler error

    auto c = ["a", "b", "c"]  #c is a list<string>

    auto d = (1,2,3,"yo")  # d is an array. (of var is implied)

    var<auto> e = {"D":2} #e is a var<dict<string,int>>

    auto f = [1, 2, 3, 1.2]  #not sure if f will be a list of ints, floats, or var. (list<int> is probably wrong)


Note that there are two different sytnaxes for initializing a variable:
    int A(5) 
    int A = 5

The first style ( int A(5) ) requires that the constructor of A is called. The second ( int A = 5 ) does not have this requirement, and thus is more flexible cast-wise. I.E. if the rhs can cast_to the LHS, but the LHS type cannot construct from the RHS type.

