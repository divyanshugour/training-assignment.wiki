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

![image](https://user-images.githubusercontent.com/78845422/214530895-229f4472-9d34-4a98-b706-6447249f31c9.png)

## Access Modifiers (Public, Private, Protected)

The access modifiers in Java specifies the accessibility or scope of a field, method, constructor, or class. We can change the access level of fields, constructors, methods, and class by applying the access modifier on it.

There are four types of Java access modifiers:

Private: The access level of a private modifier is only within the class. It cannot be accessed from outside the class.

Default: The access level of a default modifier is only within the package. It cannot be accessed from outside the package. If you do not specify any access level, it will be the default.

Protected: The access level of a protected modifier is within the package and outside the package through child class. If you do not make the child class, it cannot be accessed from outside the package.

Public: The access level of a public modifier is everywhere. It can be accessed from within the class, outside the class, within the package and outside the package.

## Initialization Blocks



## Arrays, Enums



## Naming Conventions


