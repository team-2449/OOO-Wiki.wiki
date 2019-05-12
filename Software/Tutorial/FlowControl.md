# Flow Control

Flow control is how computers react to data and make decisions, and is what this lesson will focus on.  I will not repeat any of the things you have learned in previous lessons, so if you have issues, you will need to go back and review previous tutorials.  I will first cover the "prerequisites" of flow control, then show some basic formats.

## Prerequisites
### Booleans
Booleans are a data type that are simply True or False.  For example, you could type: `int i = 10` to assign a value of 10 to integer `i`, or you could type `boolean b = false` to assign a boolean `b` the value of false.  Simple, right?

### Strings
You have already seen strings and didn't know it.  They are words, anything in quotes, like "this".  Strings are typed `String` in java.  Note the capital S, which is different from `int` or `double`.  There is a reason for this, but it is beyond the scope of this tutorial.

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
`true && false` is `false`, 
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

### Other Test Functions
- `a < b` - Used to see if number a is less than number b
- `a > b` - Used to see if number a is greater than number b
- `a <= b` - Used to see if number a is less than or equal to number b
- `a >= b` - Used to see if number a is greater than or equal to number b
- `a == b` - Used to see if two numbers, or two booleans are the same.  __Does not work on Strings__
- `a != b` - Used to see if two numbers, or two booleans are not the same.  __Does not work on Strings__


### Flow control structures
These flow control structures all make decisions based on a boolean.

if - else:
```
if(condition){
    //Statement to run if condition is true
} else {
    //statement to run if false
}
```

while and do while:
```
while(condition){
    //Statement to run repeatedly while condition is true
}
```

```
do{
    //statement to run once, then repeatedly while condition is true
} while(condition);
```

# Assignment

## Sample Code
Download the sample code [here](https://github.com/team-2449/OOO-Wiki/raw/master/samplecode/FlowControl/FlowControl.java).  It is some very basic code to quickly demonstrate flow control.  Try modifying the comparisons and playing with boolean expressons to see how they all work.  Especially try combining multiple comparisons together with boolean expressions.  Add more variables if you have to.