Welcome to the Cyth wiki!

This wiki will describe aspects of the Cyth language and compiler



I believe (at least at the time of writing this, my beliefs have a tendency to change, so, no commitments here), that language is about philosophy, computer languages doubly so. Every computer language is influenced and directed by itś philosophy. As such, for a language to be good, it must have a strong philosophy, weak or poorly-realized philosophy leads to a poor language. 

1)
I believe that a language should be as consistent, concise and expressive, as possible. This is contradiction with some other language designs, such as C++ I believe, which argue that powerful language constructs should be ugly or hard to write. I think that programmers, like scientists, should work to put themselves out of business. If someday a language is invented that makes professional programmers obsolete, then this would be a good thing (not that it will ever happen). 

2)
Next, I believe that the operation of a language should never be surprising. I don´t just mean the principle of least surprise, that is obvious anymore. I mean that someone reading the language, with minor experience, should be able to tell what it does. There should be few (to none) "magic symbols", that is, sigils and the like. "or", and "and" and "not" should be spelled "or" and "and" and "not", NOT "|", "&" and "!&*(!%)F$$$". There should be a logical connection between a language element and what it does. One bad example is matlab, which prints the value of an expression to the screen if it is NOT followed by a semicolon. I mean, WTH? What is the connection between "followed by a semicolon" and "printing to screen"?

3)
There is more then one way to skin a cat.
Most processing tasks can be accomplished via different methods. Generally the "best" method depends on the context, generally involving the amount of information, and amount and type of computer resources that are available. This is the opposite of Python, which, for example, only has dynamic arrays for its basic container. This means it is slower then necessary for operations that need to remove and add a large number of elements. I think a good language should have both linked-lists and dynamic arrays as common elements. Obviously this idea is at odds with the idea of conciseness, so where the exact line should be drawn is up to debate and taste.

4)
Compilers are powerful, and should be maximally utilized.
This day and age we have powerful computers with plenty of memory, and we have good compiler theory. Thus, the compiler should be as sophisticated as needed in order to best combine these potentially conflicting principles. This could include extensive use of type-inference (C++11 style auto), and even implicitly defining new types.

5)
Code units should be fairly independent.
Exactly what a piece of code does should be reasonable independent of context. At least, each complete unit should compile separately. No templates. 

6)
Safety is important, but overrated.
Type safety (either compile-time or run-time) should be guaranteed. Variables need to be declared (looking at you Python). But I REALLY doubt we need private members or const-qualifiers. Python doesn't have these ideas, and it doesn't seem to lead to any problems (am I wrong?).


I believe that Python is close to the perfect language. Its popularity is a piece of evidence for this hypothesis. However, I obviously think one can do better. Cython is an improvement, but it is rather ugly and not concise. Therefore, my goal is to make a language similar to Python, but with optional static types, linked lists, and variable declarations (among other things). A language like Python, but with a dash a C. Cyth. 



