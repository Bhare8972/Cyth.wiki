Functions is where Cyth starts to get really interesting. In order to get the best mix of speed and flexibility, functions in Cyth can be treated both as data, and as traditional 'C' functions (with a few extra tools).

First we start with the definition of functions in Cyth, which looks a lot like python, except that we have to declare the parameter types:

    def add(int a, var b)
        return a+b

You will be able to drop the variable type declarations for var variables:

    def add(int a, b)
        return a+b

Note that you do not need to declare the return type of the function, Cyth will figure it out for you. There may be times where Cyth cannot deduce the return type, even it it is clear to a human reader, these cases will still produce an error.  For the function 'add', above, the return type will need to be 'var', since we do not know what the type b will be at compile time. For the two functions below, 'subtract' will return type 'int' and 'arg' will return type 'var' (which could hold a string or an int):

    def subtract(int a, int b)
        return a-b

    def arg( a)
        if a>6
            return 1
        else
            return 'hi'

If you wish, the type of the 'return' statement can be annotated. "convert", below, returns an int and will throw an error (at runtime) if its argument cannot be cast to int:

    def<int> convert( a )
        return a

Functions can be overloaded by number of parameters and parameter type, the code below is legal:

    def biggle( a )
        return 2*a

    def biggle( int a)
        return 3*a

    def biggle(a, b)
        return a*b

Note that if the argument passed to the function is a var, then a type check will be done, at runtime, to see if the var holds an int. If so, then the second function is called, if not, the first is called. 

Note: that in Cyth "parameter" refers to variables declared in the function when the function is defined (e.g.: in function 'biggle' above, a and b are parameters),  and "argument' refers to the actual values passed to function when the function is called. This convention is different than the normal convention (that the two names are synonymous),  and even I may have a hard time remembering the difference.

Calling a function looks like any other language:

    a:=1
    int b=2
    auto out=add(a, b)

Note that here, 'out' will be a var, since, above, we defined 'add' to return the dynamic type. Cyth will do the appropriate casting. In this case 'a' will be cast to an int (error thrown if 'var a' does not contain an int or a type can can be implicitly cast to an int), and b will be cast to a var. 

Dynamic typed variables will be cast by reference, static types by value.

    def increment( a )
        a++
    int a(1)
    increment(a)
    print(a)

will print 2. 
but:

    def increment(float b )
        b++
    int a(1)
    increment(a)
    print(a)

will print 1.

EDIT: This will likely be wrong, and that ALL variables will be passed by reference. This article needs to be updated to reflect this. Note this change makes the below conflict worse. (A FUTURE SELF THINKS THIS IS A BAD IDEA).

Note that there is a conflict in the language here. If the parameter is an annotated var, e.g. var<int>, and a different type can can implicitly cast to the parameter is passed as an argument, e.g. double, then we have a problem. By definition we expect the variable to pass by reference, but we also expect a cast from double to int, but one cannot have both. I am not sure how to resolve this, there are multiple possibilities:

1) A cast is not done. Instead var<int> parameter will act like an implicit concept (see below).

2) The variable is cast, and passed by value.

3) An error is throw. The user must cast the argument themselves.
       3b) there is a construct that tells the compiler that implicit casts (and passing by value) is allowed.

I like option 3b. However, the best such construct I can imagine is a sigil (perhaps ?), but I strongly dislike sigils. A note from a future self: option 3b  maybe is a problem if the function is wrapped to accept vars (need a name for this, type-erased?). In such a case the function will not know if such a construct is used or not. 


Also like python, we can have default variables:

    def blag( a, b=2)
        print a*b

But unlike python, the defaulted values are evaluated when the function is called, so the defaulted values can be expressions of previous parameters:

    def blag( a, b=2*a)
        print(a*b)
    blag(3)

will print 18.

Like in python, we will be able to haves lists and dictionaries of arguments:

    def print_arguments( params*, dict_params**)
        iter p over params
            print(p)
        iter name,p over dict_params
            print(name,p)

    print_arguments(1,2,a=3,b=4)

will print:
1
2
a 3
b 4

Like in python, this can be mixed with other parameters, but the order that the arguments are used to fill the parameters may not be the same in python (more on this later).

There will be two new kinds of parameter types.
First is the 'auto' parameter:

    def increment(auto X, int a)
        X+=a

Using 'auto' in a function parameter declaration is useful for functions that work on generic types, but var might be too heavy. What will happen in the background is that Cyth will declare a new variable type (that is  'purely virtual' in C++ terms) called a concept in Cyth. (in this case, the concept is implicit), and in 'increment', the parameter X will be a var that is annotated with the concept. This is useful, because the lookup time of an object member for an annotated var will be almost as fast as the original variable. In the case of increment, the concept will have a single method, which overloads the operator '+=(int)'.  Concepts will be discussed in more detail at a later point (after we introduce OOP).

I am considering whether or not functions can be annotated...(probably yes). Need to descibe such here. 

So far, all our function calls have been simple, and so the functions have not been treated like data. All the function calls so far would be just like in C, with no time consuming lookups.

However, functions can be stored in variable. e.g:

    auto func = add

Here, func is a variable that holds the function 'add'. Cyth will not have a named function type, so the 'auto' keyword will need to be used every time. In this case, func is a statically declared variable of a function that takes an int and var, and returns a var. var can also hold functions:

    func2 := subtract

This is where things get interesting. 'subtract' is a function that took two ints and returned an int, and func2 is a var that now holds subtract. However, we don't know the type of 'func2' at run time. So if we call func2:

    auto out = func2(1,2)

out will actually be a var, not an int.  And the parameters, 1 and 2, will be cast to a var (then back to an int later). Essentially, when we store 'subtract' in a var, all type info is lost.

Similarly, when functions are overloaded, cyth will automatically make a single wrapping function so that the overload to use will be determined at run time. 

We can also have lambda expressions, which capture variables.:

     auto new_func = lambda(int a, int b): a*b-b

Note that in this case, new_func takes two ints and returns an int. If the lambda was stored in a var, then this type info would have been lost. There will need to be a construct, and some rules, to determine which variables are captured by value or by reference. I suspect all variables should be captured by value, and there should be a way to change that behaviour.

We can also have a partial-application operator '@':

     def subtract(int a, int b)
        return a-b
     auto func3 = @subtract(b=4)
     print( func3(1) )

this prints -3.

Note: at the moment I am not happy with using a sigil here. I am against sigils. But I am hard-pressed to come up with an idea that is still concise.