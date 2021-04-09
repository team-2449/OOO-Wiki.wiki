# Classes
Classes are a core concept in Java.  Make sure you understand this section before moving on.  The first thing to understand is what a class is.  A class is a container, filled with functions and variables.  The syntax for creating a class is shown below:
```
public class MyClass //MyClass is the class name.  This class must be contained in the file MyClass.java
{
    
    int myNumber;  //class variable

    public MyClass(int myNumber)
    {
        this.myNumber = myNumber
    }

    public int getmyNumber()
    {
        return myNumber;
    }

}
```