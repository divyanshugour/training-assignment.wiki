## HashCode and Equals methods.

In java equals() method is used to compare equality of two Objects.

Some principles of equals() method of Object class : If some other object is equal to a given object, then it follows these rules:

**Reflexive :** for any reference value a, a.equals(a) should return true.

**Symmetric :** for any reference values a and b, if a.equals(b) should return true then b.equals(a) must return true.

**Transitive :** for any reference values a, b, and c, if a.equals(b) returns true and b.equals(c) returns true, then a.equals(c) should return true.

**Consistent :** for any reference values a and b, multiple invocations of a.equals(b) consistently return true or consistently return false, provided no information used in equals comparisons on the object is modified.

     public boolean equals  (Object obj)

     // This method checks if some other Object
     // passed to it as an argument is equal to 
     // the Object on which it is invoked.

**hashCode() method** returns the hashcode value as an Integer. Hashcode value is mostly used in hashing based collections like HashMap, HashSet, HashTable….etc. This method must be overridden in every class which overrides equals() method.

**The general contract of hashCode is:**

* During the execution of the application, if hashCode() is invoked more than once on the same Object then it must consistently return the same Integer value, provided no information used in equals(Object) comparison on the Object is modified. It is not necessary that this Integer value to be remained same from one execution of the application to another execution of the same application.
* If two Objects are equal, according to the equals(Object) method, then hashCode() method must produce the same Integer on each of the two Objects.
* If two Objects are unequal, according to the equals(Object) method, It is not necessary the Integer value produced by hashCode() method on each of the two Objects will be distinct. It can be same but producing the distinct Integer on each of the two Objects is better for improving the performance of hashing based Collections like HashMap, HashTable…etc.

       public int hashCode()
       // This method returns the hash code value 
       // for the object on which this method is invoked.

## Collections classes.

![image](https://user-images.githubusercontent.com/78845422/216257796-cba4e18f-9321-48e4-b646-88c56fc109d0.png)
![image](https://user-images.githubusercontent.com/78845422/216258007-4e59ba46-3401-4f7c-8057-08ad628c9f32.png)

<p style="box-sizing: border-box; font-weight: 400; font-style: normal; font-family: Roboto, sans-serif; margin-top: 0px; margin-bottom: 26px; color: rgb(81, 86, 94); font-size: 16px; line-height: 26px !important; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: left; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">The table below describes the methods available to use against Java Collections for data Manipulation Jobs.</p>

Method | Description
-- | --
add() | Add objects to collection.
isEmpty() | Returns true if collection is empty
clear() | Removes all elements from the collection
remove() | Remove a selected object
size() | Find the number of elements
stream() | Return Sequential elements
toArray() | Returns elements in array format
hashCode() | Returns Hashcode of the elements
equals(obj X) | Compare an element with the collection
iterator() | Return an iterator over collection
max() | Return max value in the collection
contains() | Returns true is a particular value is present
spliterator() | Creates splietarator over the elements in the collection
retainAll() | Retains elements in the collection


## Comparator and Comparable interfaces.

A comparator interface is used to order the objects of user-defined classes. A comparator object is capable of comparing two objects of the same class. Internally the Sort method does call Compare method of the classes it is sorting. To compare two elements, it asks “Which is greater?” Compare method returns -1, 0, or 1 to say if it is less than, equal, or greater to the other. It uses this result to then determine if they should be swapped for their sort.

 
     class Sortbyroll implements Comparator<Student> {
 
         // Method
         // Sorting in ascending order of roll number
         public int compare(Student a, Student b)
         {
 
             return a.rollno - b.rollno;
         }
     }

***

The Comparable interface is used to compare an object of the same class with an instance of that class, it provides ordering of data for objects of the user-defined class. The class has to implement the java.lang.Comparable interface to compare its instance, it provides the compareTo method that takes a parameter of the object of that class. In this article, we will see how we can sort an array of pairs of different data types on the different parameters of comparison.

     import java.io.*;
     import java.util.*;

     class Pair implements Comparable<Pair> {
	    String firstName;
	     String lastName;

	     public Pair(String x, String y)
	     {
		     this.firstName = x;
		     this.lastName = y;
	     } 

	     public String toString()
	     {
              		return "( " + firstName + " , " + lastName + " )";
	     }

	     @Override public int compareTo(Pair a)
	     {
		     // if the string are not equal
	 	     if (this.firstName.compareTo(a.firstName) != 0) {
			     return this.firstName.compareTo(a.firstName);
		     }
		     else {
			     // we compare lastName if firstNames are equal
			     return this.lastName.compareTo(a.lastName);
		     }
	     }
     }

     public class GFG {
	     public static void main(String[] args)
	     {

		     int n = 4;
		     Pair arr[] = new Pair[n];
		     arr[0] = new Pair("raj", "kashup");
		     arr[1] = new Pair("rahul", "singh");
		     arr[2] = new Pair("reshmi", "dubey");
		     arr[3] = new Pair("rahul", "jetli");

		     // Sorting the array
		     Arrays.sort(arr);

		     // printing the
		     // Pair array
		     print(arr);
	     }

	     public static void print(Pair[] arr)
	     {
		     for (int i = 0; i < arr.length; i++) {
			     System.out.println(arr[i]);
		     }
	      }
     }


## Collections Sorting

java.util.Collections.sort() method is present in java.util.Collections class. It is used to sort the elements present in the specified [list](https://www.geeksforgeeks.org/list-interface-java-examples/) of Collection in ascending order. It works similar to [java.util.Arrays.sort()](https://www.geeksforgeeks.org/arrays-sort-in-java-with-examples/) method but it is better than as it can sort the elements of Array as well as linked list, queue and many more present in it.

// Java program to demonstrate working of Collections.sort()
import java.util.*;

    public class Collectionsorting
     {
	public static void main(String[] args)
	{
		// Create a list of strings
		ArrayList<String> al = new ArrayList<String>();
		al.add("Geeks For Geeks");
		al.add("Friends");
		al.add("Dear");
		al.add("Is");
		al.add("Superb");

		/* Collections.sort method is sorting the
		elements of ArrayList in ascending order. */
		Collections.sort(al);

		// Let us print the sorted list
		System.out.println("List after the use of" +
						" Collection.sort() :\n" + al);
	}
    }

For sorting in reverse order

`Collections.sort(al, Collections.reverseOrder());`

     class Sortbyroll implements Comparator<Student>
     {
         // Used for sorting in ascending order of
         // roll number
         public int compare(Student a, Student b)
         {
            return a.rollno - b.rollno;
         }
     }

Using a Comparator and Comparable interface

`Collections.sort(ar, new Sortbyroll());`

## Generics

Generics means parameterized types. The idea is to allow type (Integer, String, … etc., and user-defined types) to be a parameter to methods, classes, and interfaces. Using Generics, it is possible to create classes that work with different data types. An entity such as class, interface, or method that operates on a parameterized type is a generic entity.

**Types of Java Generics**

**Generic Method:** Generic Java method takes a parameter and returns some value after performing a task. It is exactly like a normal function, however, a generic method has type parameters that are cited by actual type. This allows the generic method to be used in a more general way. The compiler takes care of the type of safety which enables programmers to code easily since they do not have to perform long, individual type castings.

     static <T> void genericDisplay(T element)
        {
             System.out.println(element.getClass().getName() + " = " + element);
        }

**Generic Classes:** A generic class is implemented exactly like a non-generic class. The only difference is that it contains a type parameter section. There can be more than one type of parameter, separated by a comma. The classes, which accept one or more parameters, ​are known as parameterized classes or parameterized types.

     class Test<T, U>
     {
         T obj1;  // An object of type T
         U obj2;  // An object of type U
  
         // constructor
         Test(T obj1, U obj2)
         {
             this.obj1 = obj1;
             this.obj2 = obj2;
         }
  
         // To print objects of T and U
         public void print()
        {
              System.out.println(obj1);
              System.out.println(obj2);
         }
     }




