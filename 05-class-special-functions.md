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

# to implement soon

    LHS.__lAdd__(RHS)
overloads LHS + RHS. Is preferred over _rAdd__(LHS) below

    RHS.__rAdd__(LHS)
overloads LHS + RHS.

    LHS.__lSub__(RHS)
overloads LHS - RHS.

    RHS.__rSub__(LHS)
overloads LHS - RHS.

    LHS.__lMul__(RHS)
overloads LHS * RHS.

    RHS.__rMul__(LHS)
overloads LHS * RHS.

    LHS.__lDiv__(RHS)
overloads LHS / RHS.

    RHS.__rDiv__(LHS)
overloads LHS / RHS.

    LHS.__lPow__(RHS)
overloads LHS ** RHS.

    RHS.__rPow__(LHS)
overloads LHS ** RHS.

    LHS.__lMod__(RHS)
overloads LHS % RHS.

    RHS.__rMod__(LHS)
overloads LHS % RHS.


    LHS.__neg__()
overloads -LHS

   


# planned eventually

       