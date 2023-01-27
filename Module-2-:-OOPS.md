## Encapsulation

Encapsulation is defined as the wrapping up of data under a single unit. It is the mechanism that binds together code and the data it manipulates. Another way to think about encapsulation is, that it is a protective shield that prevents the data from being accessed by the code outside this shield. 

     // fields to calculate area
     class Area {

     int length;
     int breadth;

     // constructor to initialize values
     Area(int length, int breadth) {
	     this.length = length;
	     this.breadth = breadth;
     }

     // method to calculate area
     public void getArea() {
	     int area = length * breadth;
	     System.out.println("Area: " + area);
     }   
     }

     class Main {
     public static void main(String[] args) {
	     Area rectangle = new Area(2, 16);
	     rectangle.getArea();
     }
     }


## Inheritance

Inheritance in Java is a mechanism in which one object acquires all the properties and behaviors of a parent object. The idea behind inheritance in Java is that you can create new [classes](https://www.javatpoint.com/object-and-class-in-java) that are built upon existing classes. When you inherit from an existing class, you can reuse methods and fields of the parent class. Moreover, you can add new methods and fields in your current class also.

Terms used in Inheritance:

**Class:** A class is a group of objects which have common properties. It is a template or blueprint from which objects are created.

**Sub Class/Child Class:** Subclass is a class which inherits the other class. It is also called a derived class, extended class, or child class.

**Super Class/Parent Class:** Superclass is the class from where a subclass inherits the features. It is also called a base class or a parent class.

**Reusability:** As the name specifies, reusability is a mechanism which facilitates you to reuse the fields and methods of the existing class when you create a new class. You can use the same fields and methods already defined in the previous class.

     class Employee{  
           float salary=40000;  
     }  
     class Programmer extends Employee{  
           int bonus=10000;  
      public static void main(String args[]){  
             Programmer p=new Programmer();  
             System.out.println("Programmer salary is:"+p.salary);  
             System.out.println("Bonus of Programmer is:"+p.bonus);  
     }  
     }  

Types of inheritance in java:

**Single-level inheritance**
**Multi-level Inheritance**
**Hierarchical Inheritance**
**Multiple Inheritance**(only achievable by interface)
**Hybrid Inheritance**

## Polymorphism

The word polymorphism means having many forms. In simple words, we can define polymorphism as the ability of a message to be displayed in more than one form. 

In Java polymorphism is mainly divided into two types: 

**Compile-time Polymorphism**
It is also known as static polymorphism. This type of polymorphism is achieved by function overloading or operator overloading. 


 // Java Program for Method overloading
 // By using Different Types of Arguments  
 // Class 1
 // Helper class
 class Helper {
  
     // Method with 2 integer parameters
     static int Multiply(int a, int b)
    {
  
         // Returns product of integer numbers
         return a * b;
     }
  
     // Method 2
    // With same name but with 2 double parameters
     static double Multiply(double a, double b)
     {
  
         // Returns product of double numbers
         return a * b;
    }
 }
  
 // Class 2
 // Main class
 class GFG {
  
     // Main driver method
     public static void main(String[] args)
     {
  
         // Calling method by passing
         // input as in arguments
         System.out.println(Helper.Multiply(2, 4));
         System.out.println(Helper.Multiply(5.5, 6.3));
     }
 }

*Runtime Polymorphism**
It is also known as Dynamic Method Dispatch. It is a process in which a function call to the overridden method is resolved at Runtime. This type of polymorphism is achieved by Method Overriding. Overriding, on the other hand, occurs when a derived class has a definition for one of the member functions of the base class. That base function is said to be overridden.



## Overriding/Overloading

Overloading occurs when two or more methods in one class have the same method name but different parameters.

Overriding occurs when two methods have the same method name and parameters. One of the methods is in the parent class, and the other is in the child class. Overriding allows a child class to provide the specific implementation of a method that is already present in its parent class.​
