## Using Try-Catch and Try-with-Resource

The try statement allows you to define a block of code to be tested for errors while it is being executed.

The catch statement allows you to define a block of code to be executed, if an error occurs in the try block.

The try and catch keywords come in pairs:


     try {
       //  Block of code to try
     }
     catch(Exception e) {
       //  Block of code to handle errors
     }

In Java, the Try-with-resources statement is a try statement that declares one or more resources in it. A resource is an object that must be closed once your program is done using it. For example, a File resource or a Socket connection resource.  The try-with-resources statement ensures that each resource is closed at the end of the statement execution. If we don’t close the resources, it may constitute a resource leak and also the program could exhaust the resources available to it.

You can pass any object as a resource that implements java.lang.AutoCloseable, which includes all objects which implement java.io.Closeable.

By this, now we don’t need to add an extra [finally block](https://www.geeksforgeeks.org/g-fact-24-finalfinally-and-finalize-in-java/) for just passing the closing statements of the resources. The resources will be closed as soon as the try-catch block is executed.

     try(declare resources here) {
        // use resources
     }
     catch(FileNotFoundException e) {
         // exception handling
     }

## Finally

Java finally block is a block used to execute important code such as closing the connection, etc.

Java finally block is always executed whether an exception is handled or not. Therefore, it contains all the necessary statements that need to be printed regardless of the exception occurs or not.

The finally block follows the try-catch block.

![image](https://user-images.githubusercontent.com/78845422/216973204-1d9962f5-2243-4662-8bb8-7161835ebee3.png)

    try{    
     //below code do not throw any exception  
     int data=25/5;    
     System.out.println(data);    
    }    
    //catch won't be executed  
    catch(NullPointerException e){  
    System.out.println(e);  
    }    
    //executed regardless of exception occurred or not  
    finally {  
    System.out.println("finally block is always executed");  
    }    

## Exception Hierarchy

The java.lang.Throwable class is the root class of Java Exception hierarchy inherited by two subclasses: Exception and Error. The hierarchy of Java Exception classes is given below:

![image](https://user-images.githubusercontent.com/78845422/216973977-4dcbca21-082d-42aa-8503-574ca4e1152c.png)


There are mainly two types of exceptions: checked and unchecked. An error is considered as the unchecked exception. However, according to Oracle, there are three types of exceptions namely:

1. Checked Exception

2. Unchecked Exception

3. Error

**1) Checked Exception**
The classes that directly inherit the Throwable class except RuntimeException and Error are known as checked exceptions. For example, IOException, SQLException, etc. Checked exceptions are checked at compile-time.

**2) Unchecked Exception**
The classes that inherit the RuntimeException are known as unchecked exceptions. For example, ArithmeticException, NullPointerException, ArrayIndexOutOfBoundsException, etc. Unchecked exceptions are not checked at compile-time, but they are checked at runtime.

**3) Error**
Error is irrecoverable. Some example of errors are OutOfMemoryError, VirtualMachineError, AssertionError etc.



Keyword | Description
-- | --
try | The "try" keyword is used to specify a block where we should place an exception code. It means we can't use try block alone. The try block must be followed by either catch or finally.
catch | The "catch" block is used to handle the exception. It must be preceded by try block which means we can't use catch block alone. It can be followed by finally block later.
finally | The "finally" block is used to execute the necessary code of the program. It is executed whether an exception is handled or not.
throw | The "throw" keyword is used to throw an exception.
throws | The "throws" keyword is used to declare exceptions. It specifies that there may occur an exception in the method. It doesn't throw an exception. It is always used with method signature.



## Creating a custom Exception

In Java, we can create our own exceptions that are derived classes of the Exception class. Creating our own Exception is known as custom exception or user-defined exception. Basically, Java custom exceptions are used to customize the exception according to user need.


     public class WrongFileNameException extends Exception {  
         public WrongFileNameException(String errorMessage) {  
         super(errorMessage);  
         }  
     }  


