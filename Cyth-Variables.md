
Cyth will be a statically typed language with a dynamic type. variable declarations look similar to C:

    int v=5
    float a
    a=6
ect...

Cyth built-in numeric types will be int, long, float, and double.  It is presently undecided how big int and long should be. These numeric types will support the standard mathematical operators:  +, - (unary and binary), *, /, %, ^ (power) . Numerics will be implemented in a manner analogous to C, none of Python's weird "there is only one 1" silliness. 

All variables will have a default initial value. For numerics this is 0. EG:

    long c  #c is guaranteed to be zero

Cyth will support standard update operators, all of which are statements, not expressions:
    v+=1
    v*=9
    a/=3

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

variable b can only contain integers. This annotation is to allow for speed-ups when the type is guaranteed. This simple kind of annotation, however, will probably be rarely used as static variables may work just as well in this case. The notation for annotations will be the same for C++ templates, as Cyth will need to seamlessly support C++ templates. Note that in the case above, the variable 'b' is initiated as 'none', NOT 0.

var types will be implemented as shared pointers. Cyth will not natively support separate pointer or referance types. The var type will support both of these roles. There will be a operator, unknown symbol, that will return references to statically typed variables.

Cyth will also have a bool type,  with the two literals: true, and false.  (note the fully lowercase). Cyth will fully support comparison operators: ==, <, >, <=, >=, and is. (is is an operator that compares pointers. returns true if the left hand side and right hand side are the same variable). Like in Python and Julia, these operators can be chained together in a mathematically correct manor.

Bool will, of course, have the normal operators  and, and or.  (but not && and || ).

Variables can be cast implicitly, depending on the variable. Most variable casting will follow same rules as in Python and C. 

Still trying to decide on how to handle (if at all) explicit variable casting.  One idea (that I like, if it works), is to create the 'var cast'.  For example, if I want to cast an int to a float, I can do:

    int a=10  #the int I want to cast
    var tmp=a  #place it in a var
    float b=tmp  #when removing the variable from var, a cast is made if possible. Error otherwise.

Cyth will have a builtin string type. The string literals will look like Python string literals. Strings will be implemented as linked lists of dynamic arrays of a charector type, where the charector type fully supports UTF 8.  The reason for the linked list of dynamic arrays (VS just a dynamic array), is so it is easy to add strings together).

Cyth will also have builtin arrays, lists, and dictionaries, all of which have literals. lists (implemented as linked lists) and dictionaries (as binary trees) will have the same literals as in Python.

arrays are implemented as dynamic arrays (like C++ vectors), and have literals like python tuples. There will be two kinds of arrays, normal arrays will be always be one dimensional and be optimized for any data type (e.g.: var), and the math library will have dedicated N-dimensional numeric arrays.

since vectorizing over containers is awesome, Cyth implements vectored operators. Any operator on a container, that is followed by a *, is a vectored operator and ought to act (dependent on operator overload container implementation) over each object in the container. EG:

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

Note that this is implemented as annotation, not C++ templeting. The difference is that the values are still being stored using a dynamic variable, but the compiler remembers that the var types are really just holding int, string, or whatever. This way we can do nice casts.

    list<int> A=[0,1,2]
    B := A   # B is a copy of A, but does not carry the type annotations
    list<int> C=B  #expensive operation. Cyth will have to check that every value in B is an int.

Cyth has an auto keyword, that will detect types when information is available (compiler error otherwise).

    auto a=5  # a is an int
    auto b  #compiler error

    auto c=["a", "b", "c"]  #c is a list<string>

    auto d=(1,2,3,"yo")  # d is an array. (of var is implied)

    var<auto> e={"D":2} #e is a var<dict<string,int>>

    auto f=[1,2,3,1.2]  #not sure if f will be a list of ints, floats, or var. (list<int> is probably wrong)
