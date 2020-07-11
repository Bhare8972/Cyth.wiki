Cyth will have three forms of metaprogramming. 

First are function decorators. These are very similar to decorators in Python. They are expressions before a function (prefixed by the '@' sigil), that return another function  that operates on the one in question. I.E:

    @EXPR
    def func()
        ** DO STUFF**

Where EXPR is an expression that returns a function, this equates to:

    func = EXPR( func )

There will be a few built-in decorators. Many of these many be implemented directly in the Cyth compiler, and not technically function in the way described, but this should be invisible to the end user. 

Constructors will have "construction decorators", which are similar to function decorators, but come AFTER the constructor definition. This will be discussed in classes.

The next form of metaprogramming 