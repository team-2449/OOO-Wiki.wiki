# Flow Control

Flow control is how computers react to data and make decisions, and is what this lesson will focus on.  I will not repeat any of the things you have learned in previous lessons, so if you have issues, you will need to go back and review previous tutorials.  I will first cover the "prerequisites" of flow control, then show some basic formats.

## Prerequisites
### Booleans
Booleans are a data type that are simply True or False.  For example, you could type: `int i = 10` to assign a value of 10 to integer `i`, or you could type `boolean b = false` to assign a boolean `b` the value of false.  Simple, right?

### Boolean operators and truth tables
Booleans have their own special set of operators.  Operators are things like +, -, * and /.  The boolean operators can be described using things called "truth tables".  A truth table shows all inputs and the output of a function.  Inputs are labeled a, b, c, d, ... etc.  The output is labeled y.

Truth table for 'and' function.
a|b|y|
---|---|---
true|true|true
true|false|false
false|true|false
false|false|false

All this is saying that for y to be true, a and b have to be true.  In Java, 'and' is written as `&&`.  So,
`true && false` is `false`
`true && true` is `true`

Truth table for 'or' function, typed `||` in java.  If you don't know which key that is, it is the backslash key, \, but with shift pressed.

a|b|y|
---|---|---
true|true|true
true|false|true
false|true|true
false|false|false

Truth table for 'not' function, also called inversion.  Typed `!` in Java.  Only has one input.
a|y
---|---
true|false
false|true

###Flow control structures
These flow control structures all make decisions based on a boolean.

if - else:
`
if(condition){
    //Statement to run if condition is true
} else {
    statement to run if false
}
`

while and do while:

`
while(condition){
    //Statement to run repeatedly while condition is true
}
`

`
do{
    statement to run once, then repeatedly while condition is true
} while(condition);
`
