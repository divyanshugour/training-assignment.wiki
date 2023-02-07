## Regular Inner Classes

It can access any private instance variable of the outer class. Like any other instance variable, we can have access modifier private, protected, public, and default modifier. Like class, an interface can also be nested and can have access specifiers. 

    class OuterClass {
       int x = 10;

       class InnerClass {
          public int myInnerMethod() {
            return x;
          }
       }
     }

     public class Main {
         public static void main(String[] args) {
           OuterClass myOuter = new OuterClass();
           OuterClass.InnerClass myInner = myOuter.new InnerClass();
           System.out.println(myInner.myInnerMethod());
         }
      } 

## Method-Local Inner Class

Inner class can be declared within a method of an outer class

// Java program to illustrate
// working of local inner classes

     public class Outer
     {
	private void getValue()
	{
		// Note that local variable(sum) must be final till JDK 7
		// hence this code will work only in JDK 8
		int sum = 20;
		
		// Local inner Class inside method
		class Inner
		{
			public int divisor;
			public int remainder;
			
			public Inner()
			{
				divisor = 4;
				remainder = sum%divisor;
			}
			private int getDivisor()
			{
				return divisor;
			}
			private int getRemainder()
			{
				return sum%divisor;
			}
			private int getQuotient()
			{
				System.out.println("Inside inner class");
				return sum / divisor;
			}
		}
		
		Inner inner = new Inner();
		System.out.println("Divisor = "+ inner.getDivisor());
		System.out.println("Remainder = " + inner.getRemainder());
		System.out.println("Quotient = " + inner.getQuotient());
	}
	
	public static void main(String[] args)
	{
		Outer outer = new Outer();
		outer.getValue();
	}
     }


## Anonymous Inner Class

Anonymous inner classes are declared without any name at all. They are created in two ways. 

1. As a subclass of the specified type
2. As an implementer of the specified interface

Based on declaration and behavior, there are 3 types of anonymous Inner classes: 

* Anonymous Inner class that extends a class

        // Using Anonymous Inner class that extends a class
        // Here a Thread class
        Thread t = new Thread() {
           
            // run() method for the thread
            public void run()
            {
                // Print statement for child thread
                // execution
                System.out.println("Child Thread");
            }
        };

* Anonymous Inner class that implements an interface

        // Here we are using Anonymous Inner class
        // that implements a interface i.e. Here Runnable
        // interface
        Runnable r = new Runnable() {
           
            // run() method for the thread
            public void run()
            {
                // Print statement when run() is invoked
                System.out.println("Child Thread");
            }
        };

* Anonymous Inner class that defines inside method/constructor argument

        // Using Anonymous Inner class that define inside
        // argument
        // Here constructor argument
        Thread t = new Thread(new Runnable() {
           
            public void run()
            {
                System.out.println("Child Thread");
            }
        });


## Static Inner Class

Static nested classes are not technically inner classes. They are like a static member of outer class.

     class OuterClass {
       int x = 10;

       static class InnerClass {
         int y = 5;
       }
     }

     public class Main {
       public static void main(String[] args) {
         OuterClass.InnerClass myInner = new OuterClass.InnerClass();
         System.out.println(myInner.y);
       }
     } 