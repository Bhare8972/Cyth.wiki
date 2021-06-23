special functions for classes



    __init__( ... )
Implicit constructor. If only one parameter than is implicit copy constructor.
An implicit constructor with no parameters, and one of same type, is generated automatically.



    __exInit__(....)
Explicit copy constructor



    __assign__ ( RHS )
Assign to this var, from RHS. A default is generated based upon all implicit copy constructors.



    __assignTo__( LHS )
Assign to LHS



    __del__()
Destructor. A default is generated.



    __convert__( LHS )
Implicit conversion to (construct) LHS



    __exConvert__( LHS )
Explicit conversion



    __moved__()
Inform memory location of this object has moved.


    __call__
call operator

       