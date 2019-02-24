Cyth should have a special symbol for functions that are guaranteed to not have side effects
operators should be required to make sence with respect to side effects.

functions/methods can be defined with this symbol, in which case the compiler throws an error if there are side effects
function/methods can be called with this symbol, in which case the complior throws an error if there are side effects. 

function arguments should have a const qualify that guarantees that that argument will not be changed
sometimes arguments should gain the const qualifier automatically, if they are not changed. 

there should be a const( ) operator, that returns a constant version of a variable, such that the compilor will throw an error if that variable is changed. 

and so on...