# Making your first Java Program
This tutorial will introduce Java programming language basics, as well as the workflow of writing, compiling, reading, and executing a Java program.  You will be given a sample program to demonstrate the appropriate topics, then you will modify the sample to understand what it is doing.  After that you will be given a project to do on your own from scratch.

These tutorials will contain a lot of math, since that is a lot of what programming, and really robotics as a whole, is about.  If you have trouble with any of the math that you are asked to do, please ask one of your mentors.  

Formatting is a very important part of programming.  Java is a case-sensitive language (meaning that "number" is not the same as "Number"), and particular guidelines for what should be capitalized and what shouldn't are pretty standard for everyone who programs Java.  While there is an formatting convention guide, it requires a bit more programming knowledge to even understand, so I am not going to put it here.  That being said, pay attention to how the examples are styled; they will be written with correct styling.  I will give the explicit guide later, but for now, just try to copy the example styling.  When it comes to FRC Code, Mentor Alex is __*SUPER*__ picky about styling, so it is best to learn good practices now.

## Preparing the Sample Code

The first part of this is opening the sample code in VSCode.  VSCode a piece of software called an IDE (Integrated Development Environment).  What that means is that it is a text editor with additional features and tools that make it easier to write code.  You will start to notice these features as you go through these tutorials.  

1. Open VSCode
2. Open up a folder where you want to keep your project
3. Download [the sample code](https://github.com/team-2449/OOO-Wiki/raw/master/samplecode/FirstProgram/FirstProgram.java), by right-clicking the link and pressing `save link as` and save it into the folder that you opened.
4. Open the folder containing `FirstProgram.java` in VSCode. 
5. Open `FirstProgram.java` and look through it.  Notes about it will be included in its comments.

## Compiling and Executing the Sample Code

This will teach you to first __compile__ the code, which takes the code, written in english, and converts it into something that the computer can read, which is called Java Bytecode.  You will the __execute__ the code, which will take the compiled code and run it.

1. Press ctrl+shift+p in VSCode to open the command palette.
2. Type `Toggle Integrated Terminal` to open up the integrated terminal.  You should now see a terminal window.
3. Type `javac FirstProgram.java` and press enter. This will use the Java Compiler (javac) to turn the human-readable file into a computer-readable file.
4. Type `java FirstProgram` and press enter.  This tells the computer to look for the "main" section of FirstProgram and run it.
5. If everything went correctly, you should see the output of FirstProgram in your terminal.  If not, you should have seen an error message somewhere.  Copy and paste it into google and see what comes up.  Programming isn't easy, and often doesn't work the first time.  Keep trying, ask Mentor Alex or your friends, and don't give up.

## Modifying FirstProgram

Now that you have successfully run FirstProgram, try to make some changes and see how they affect program output.  Every time you make a change, you will need to recompile and rerun the program to see what the changes did.  Especially pay attention to any changes that cause errors, and try to figure out what makes them cause errors, and how to fix it.  Play around, but in particular, try:
- Changing the input numbers
- Changing number types from int to double, or double to int
- Dividing two ints that divide equally (for example, 24 / 6 = 4 remainder 0)
- Dividing two ints that _don't_ divide equally (for example, 8/5 = 1 remainder 3, or 1.6)
- [This](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html) is the javadoc for the Math library.  Javadoc stands for Java Documentation.  It contains a list of everything the Math library can do, and how to use it.  Look through the list, find 3 mathematical functions that you don't recognize (there should be a lot more than that, I don't even know what all of them are), learn what they mean and what they do, then put them in the program and display their output.  Look at the pow and PI sections for examples.