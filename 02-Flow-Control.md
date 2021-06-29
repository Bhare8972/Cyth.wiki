Cyth will support flow control similar to Python

if, elif, and else:

    if a==5
        a++
    else if a==7
        a--
    else
        a=6

Blocks will be like Python, distinguished by indenting. Something may be done about tabs, so that they are not as easily confused with spaces. Either they will not be allowed, or will be treated as four spaces, or as one space. 

Unlike Python, blocks in Cyth will not start with a semi-colon ':'. These are unnecessary and repetitive. Cyth will use "else if" like C and C++, and not "elif". In addition, each block is its own namespace. Any variable defined inside a conditional or loop will NOT be accessible outside that block.

Cyth will implement normal boolean operators: and, or, not. As well as comparison operators: <, >, <=, >=, ==, !=, and is. (Where is compares pointers, the others call overloaded methods). Note that the operators and,not SHOULD be short-circuiting, but this is not guaranteed at the moment. 

There will be three kinds of loops.
all of these will print:
0
1
2
3

    
    a=0
    while a<4
        print(a)
        a++

    auto l=range(4) #returns an iterator, like in python
    iter a over l
        print(a)

    for a:=0 over a++ while a<4
        print(a)

note that the order of the last two statements of the for loop wont matter:

    for a:=0 while a<4 over a++
        print(a)

Also, "for" and "iter" loops can be chained together (however many times as desired), and followed by an if statement:

    for int a=0 while a<4 over a++ iter b over range(a) if a!=b
       print(a,b)

will print:
    1 0
    2 0
    2 1
    3 0
    3 1
    3 2

Note that the "if" is actually superflouous, as the range function will produce an iterable that does not include the last element (just like python).

The colon CAN be included after any loop control statement (or function) to make it only one line

    for a:=0 while a<4 over a++: print(a)

Also, similar to python, simple iterators can be created:

    b:= [2*a for a:=0 while a<4 over a++]
or
    b:= [2*a iter a over range(4)]

in both cases the variable 'b' is now a var containing an iterator that can be iterated over once. If one wants a list or array from this iterator, just call the appropriate constructor:

    c:=list(b)
or

    array c(b)

note that only one of these statements can be done, since the iterator can only be used once.

The iterators can, of course, return multiple elements. Which can be used in dictionary construction.

    dict D = dict( [i,i+5 iter i over range(5)] )        
