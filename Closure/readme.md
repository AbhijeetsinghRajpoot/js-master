
 # UnderStandings... Lexical scoping
 init() creates a local variable called name and a function called displayName() is and inner function that is defiend inside init()
 and is available only within the body of the init() function. Note that the displayName() function have access to the variables of outer functions, displayName() can access the variable name declared in the parent function init(). -> MDN 

 1. The parents can't access the variables decleared inside the child functions.
 2. The siblings also can't access the variables decleared in side the function.
 3. Inner functions have the access of outer Functions

 # Closure in javascript 
 In Closure when we return a function reference it will carry the outer function also if exists 
 so that the variables can be access to the inner functions it comes under Lexical scoping 
 
 