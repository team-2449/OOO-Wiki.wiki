#Functions

You might have learned about functions in math, but the concept in programming is very simple: a function is a block of code that does a thing.  It can take inputs, and can have an output, but doesn't have to have either.  Let's start with an example:

`
void myFunction(){
    //Do some stuff here
}
`

The breakdown of this is simple:
- The word `void` means that this function has no outputs (quick note: a function with no outputs is usually called a _method_).
- The name `myFunction` is the name of this function so that we can run it later.  Notice the capitalization, called _camelCase_.
- The empty parentheses, `()` mean that this function has no inputs.
- Inside the brackets, we can put whatever we want, run a motor, drive a robot, score mad pointz, whatever.

Functions can be run from inside other functions.  This is referred to as _calling_ a function.  If we wanted to call my function from inside another function, we would type `myFunction();`.  This would run whatever code is inside myFunction.

## Functions with Inputs
 Sometimes we might want to run a function with an input that it can react to.  For example:
```
void printNumbers(double a, int b){
    System.out.println("a is equal to " + a);
    System.out.println("b is equal to " + b);
}
```

Inside the parentheses we tell the program that when calling the function `printNumbers`, we need to supply an integer, a, and a double, b.  This function is called like this:

`printNumbers(3.5, 10);`

which will print out
```
a is equal to 3.5
b is equal to 10
```

## Functions with an Output
We might also want to receive an output back from a function, called a return value.  A function with a return value looks like this:
```
boolean greaterThan(int a, int b){
    return a > b;
}
```
Putting the word boolean at the front of this function tells the computer that this function will return a boolean.  This function runs the comparison `a > b`, which simplifies to a boolean, which is returned.  After the return statement, a function will stop running, regardless of anything else written past the return statement.  In Java, there can only be one returned object.  This is how you would use the function greaterThan:

`boolean c = greaterThan(3,2);`

The phrase `greaterThan(3,2)` will simplify down to its return value.  Since 3 is greater than 2, this will be true, so `c` would end up being true.

## The `main` Function
In Java, the function named `public static void main (String[] args)`, from here on called the `main` function (the meaning of the rest of those words will be learned later) serves a special purpose.  It will run automatically when a program is started.  This is called the _entry point_ of a program, and in Java, every program has a `main` function.

#Assignment: Riemann Sums
Riemann sums are a mathematical concept that are very important to robotics.  This assignment will use functions to calculate them.  First, watch [this video](https://www.khanacademy.org/math/ap-calculus-ab/ab-integration-new/ab-6-2/v/simple-riemann-approximation-using-rectangles) on Riemann sums.  If you don't quite understand what is going on, look a little bit more online.  I would recommend _not_ using Wikipedia, not because it doesn't have good information, but because it is sometimes too much advanced information, not an introduction.  Once you are comfortable with the mathematical side of it, download [the assignment](https://raw.githubusercontent.com/team-2449/OOO-Wiki/master/assignments/Functions.java) and follow the instructions in it.  This assignment might be difficult.  This assignment is very math-heavy.  Keep at it, and don't be afraid to ask for help.