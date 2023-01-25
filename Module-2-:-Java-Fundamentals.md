## Declarations and Access Controls

In Java, access control tells the program how much access a variable, class, or method is given. Access control is important because it affects visibility based on different access control types.

## Declare Classes

    class className {
 
    //Body of the class
 
    }

## Declare Interfaces

    interface <interface_name>{  
    // declare constant fields  
    // declare methods that abstract   
    // by default.  
    }  

## Declare Class Members

Sometimes, you want to have variables that are common to all objects. This is accomplished with the static modifier. Fields that have the static modifier in their declaration are called static fields or class variables. They are associated with the class, rather than with any object. Every instance of the class shares a class variable, which is in one fixed location in memory. Any object can change the value of a class variable, but class variables can also be manipulated without creating an instance of the class.

## Constructors, Deconstructors

A constructor is used to initialize a variable that means it allocates memory for the same A constructor is nothing but automatic initialization of the object. 

There are two types of constructors; depending upon the type, we can add and remove variables.

Default Constructor
Parameterized Constructor

Destructor is used to free that memory allocated during initialization. Generally, in java, we don’t need to call the destructor explicitly. Java has a feature of automatic garbage collection.

     class Employee {
     Employee() { //This is constructor. It has same name as class name.
     System.out.println("This is the default constructor");
     }
     } 

     protected void finalize()  
     {  
     System.out.println("Object is destroyed by the Garbage Collector");  
     }  

## Access Modifiers (Public, Private, Protected)

The access modifiers in Java specifies the accessibility or scope of a field, method, constructor, or class. We can change the access level of fields, constructors, methods, and class by applying the access modifier on it.

There are four types of Java access modifiers:

Private: The access level of a private modifier is only within the class. It cannot be accessed from outside the class.

Default: The access level of a default modifier is only within the package. It cannot be accessed from outside the package. If you do not specify any access level, it will be the default.

Protected: The access level of a protected modifier is within the package and outside the package through child class. If you do not make the child class, it cannot be accessed from outside the package.

Public: The access level of a public modifier is everywhere. It can be accessed from within the class, outside the class, within the package and outside the package.

## Initialization Blocks

In simpler language whenever we use a [static keyword](https://www.geeksforgeeks.org/static-keyword-java/) and associate it to a block then that block is referred to as a static block. Unlike C++, Java supports a special block, called a static block (also called static clause) that can be used for static initialization of a class. This code inside the static block is executed only once: the first time the class is loaded into memory.

In order to perform any operations while assigning values to an instance data member, an initializer block is used. In simpler terms, the initializer block is used to declare/initialize the common part of various constructors of a class. It runs every time whenever the object is created. 

The initializer block contains the code that is always executed whenever an instance is created and it runs each time when an object of the class is created. There are 3 areas where we can use the initializer blocks:

Constructors

Methods

Blocks 

Java constructors or constructors in Java is a terminology used to construct something in our programs. A constructor in Java is a special method that is used to initialize objects. The constructor is called when an object of a class is created. It can be used to set initial values for object attributes. 

## Arrays, Enums

Java array is an object which contains elements of a similar data type. Additionally, The elements of an array are stored in a contiguous memory location. It is a data structure where we store similar elements. We can store only a fixed set of elements in a Java array.

There are two types of array.

1. Single Dimensional Array

     class Testarray{  
     public static void main(String args[]){  
     int a[]=new int[3];//declaration and instantiation 
     a[0]=10;//initialization 
     a[1]=20;  
     a[2]=70;    
     //traversing array  
     for(int i=0;i<a.length;i++)//length is the property of array  
     System.out.println(a[i]);  
     }}  

2. Multidimensional Array

     int[][] myNumbers = { {1, 2, 3, 4}, {5, 6, 7} };

Java supports the feature of an anonymous array, so you don't need to declare the array while passing an array to the method.

     //Java Program to demonstrate the way of passing an anonymous array  
     //to method.  
     public class TestAnonymousArray{  
     //creating a method which receives an array as a parameter  
     static void printArray(int arr[]){  
     for(int i=0;i<arr.length;i++)  
     System.out.println(arr[i]);  
     }  
       
     public static void main(String args[]){  
     printArray(new int[]{10,22,44,66});//passing anonymous array to method  
     }}  



## Naming Conventions

<html>
<body>
<!--StartFragment-->

Identifiers Type | Naming Rules | Examples
-- | -- | --
Class | It should start with the uppercase letter.It should be a noun such as Color, Button, System, Thread, etc.Use appropriate words, instead of acronyms. | public class Employee{//code snippet}
Interface | It should start with the uppercase letter.It should be an adjective such as Runnable, Remote, ActionListener.Use appropriate words, instead of acronyms. | interface Printable{//code snippet}
Method | It should start with lowercase letter.It should be a verb such as main(), print(), println().If the name contains multiple words, start it with a lowercase letter followed by an uppercase letter such as actionPerformed(). | class Employee{// methodvoid draw(){//code snippet}}
Variable | It should start with a lowercase letter such as id, name.It should not start with the special characters like & (ampersand), $ (dollar), _ (underscore).If the name contains multiple words, start it with the lowercase letter followed by an uppercase letter such as firstName, lastName.Avoid using one-character variables such as x, y, z. | class Employee{// variableint id;//code snippet}
Package | It should be a lowercase letter such as java, lang.If the name contains multiple words, it should be separated by dots (.) such as java.util, java.lang. | //packagepackage com.javatpoint;class Employee{//code snippet}
Constant | It should be in uppercase letters such as RED, YELLOW.If the name contains multiple words, it should be separated by an underscore(_) such as MAX_PRIORITY.It may contain digits but not as the first letter. | class Employee{//constantstatic final int MIN_AGE = 18;//code snippet}

<!--EndFragment-->
</body>
</html>

