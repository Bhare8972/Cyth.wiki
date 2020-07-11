cyth has classes with a syntax that is a bit python and C++

a typical class can be defined like:

    class new_class
        int A
        def method()
            return self.A

Which defines a class named new_class that has a data member named A and a method named A. Note that, like python, class members are ascced with the "self" keyword, but unlike python self doesn't need to be declared in the function arguments.

Classes can, of course, have constructors, which are methods with the name \__init__. Constructors can have contruct blocks to construct members of the class. Any members not initialize in a construct block will have their default constructor called.

    class two_ints
        int A
        int B
        def __init__(int _A)
             construct
                 self.A( _A )

Here, there is a class two_ints, which has a constructor that takes one int, _A. This class than uses that value to initialize it's data member "A". Its data member "B" has its default constructor called. If a class (such as two_ints in this case) doesn't have a default constructor, one is provided.

For symmetry, construct blocks can be placed any normal expression can. The elements in a construct can take any form of expression( function_arguments ). This makes the construct blocks very flexible. Perhaps more than they need to be.... I just realized that construct blocks will not call destructors, so if they are used outside of a contsructor they could cause major bugs.

Classes also have destructors, called \__del__ (like python), with no arguments.

Cyth also has copy constructors. These are any constructors with only one argument. Note that the single argument for copy constructors will be "upgraded" to a C++ like reference, but this is not reflected in the syntax.

Copy constructors can be used to convert parameters to pass to functions, and to convert return values from functions. If a copy constructor should not be used for this purpose, it should be called \__exInit__ (explict init). An implicit self-copy operator is automatically provided if it is not defined.

Simularly cyth has conversion operators called \__convert__ and \__exConvert__, which act similarly to the copy construtors. The difference is that the argument (again, automatically "upgraded" to a reference), is non-initialized, and the job of \__convert__ and \__exConvert__ is to initialize the argument (construct blocks are useful in this regard). Similar to \__init__, \__convert__ and \__exConvert__ will automatically initialize any variable not initialized in a construct block.

Implicit constructors and convert operators are used over explicit options when both are equally available.

Assignment operators are called \__assign__, and have one argument. Like convert and constructors, this one argument is upgraded to a reference. If a \__assign__ from the same type is not defined, one is defined automatically. <br/>
     NOTE: currently only using \__init__ for assignment, and I am debating to keep it this way.

Like Python, Cyth will have a large number of special methods: <br/>
    \__cmp__(any_type RHS) ## returns -1 if LHS<RHS, 0 if LHS==RHS, 1 if LHS>RHS <br/>
    \__new__() ## returns pointer to a new version of the class. use to implement special allocators <br/>
    \__str__( var<list<string>> out) ## append a string representation to out <br/>
     








