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
     
Classes in Cyth will support multiple inheritance, with similar syntax to python:

    class A( B, C )
        ...etc...

The diamond problem is not allowed. That is, each class can only inherit from a base class once over it's entire inheritance tree. Otherwise, we'd need some complex mechanism like virtual inheritance, which I do not like for a variety of reasons. (it would be different if ALL inheritance was virtual, but I don't like this either).

Class members are allowed to 'override' other class members. IE, if class A, above, defines a member with the same name as a member in classes B, or C, than A.member will refer to the instance in A. Similarly, if class C defines (or inherits!) a member (say, mem2), then A.mem2 will refer to the instance in C, even if B also has a similarly named member. In order to allow access to all members, all inherited classes will also act like members. I.E. the instance of mem2 in B can be accessed like:  A.B.mem2. This also allows for non-default construction of base-classes by simply using the appropriate code in a construct block. However, it means that the class A cannot have any members named B or C. 

All methods are virtual by default. Eventually there will be a descriptor "@nonOverride" which makes a method non-virtual and final. You cannot override a non-virtual method in Cyth. If, like above, class A inherits from B and C, and both B and C have a virtual method of same method, then the vtable of B will be set to the method of C (as that is the one that takes precedence). Note that if the method is non-virtual in B then cyth will raise an error. It is not clear is A.B.method should call the original method in B or the overriding method defined in C. At the moment the second happens. I.E. if a virtual method in a class is overridden than the original can never be called. 

Slicing is not allowed in Cyth. I.E. the following code will error unless appropriate casting was provided:

    B arg = A

Of course, a reference type can implicitly point to the base class:

    var{B} arg <- A  ## note that arg may take charge of the memory of A. This is done silently and safely....mostly...

I have found that the inheritance and polymorphic features in C++ are extremely powerful, but extremely error prone. One must REALLY know how C++ works to use inheritance in order to avoid issues like slicing, the diamond problem, overriding non-virtual methods, etc... Python, on the other hand, has none of these issues, but has such powerful type-erasure (that is not optional!), that I have rarely used, nevertheless needed, polymorphism in Python. I don't think I am alone, note the lack of a "override" decorator in Python (which should be in cyth eventually).  

The inheritance and polymorphic features in Cyth are slightly less powerful than C++ (default virtual methods, no virtural inheritance, etc...), but this allows inheritance to be more automatic and much safer and easier to use, thus I think it is a good trade-off. Furthermore, Cyth allows you to choose whether you want to rely on polymorphism or type-erasure. Type-erasure is easier, thus should be the default choice, but polymorphism is faster, and so is available when you need it.
 






