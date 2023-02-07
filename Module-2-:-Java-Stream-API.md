Introduced in Java 8, the Stream API is used to process collections of objects. A stream is a sequence of objects that supports various 
methods which can be pipelined to produce the desired result.

**The features of Java stream are –**

* A stream is not a data structure instead it takes input from the Collections, Arrays or I/O channels.

* Streams don’t change the original data structure, they only provide the result as per the pipelined methods.

* Each intermediate operation is lazily executed and returns a stream as a result, hence various intermediate operations can be pipelined. 

* Terminal operations mark the end of the stream and return the result.

**Different Operations On Streams-**

Intermediate Operations:

map: The map method is used to returns a stream consisting of the results of applying the given function to the elements of this stream.

     List number = Arrays.asList(2,3,4,5);
     List square = number.stream().map(x->x*x).collect(Collectors.toList());

filter: The filter method is used to select elements as per the Predicate passed as argument.

     List names = Arrays.asList("Reflection","Collection","Stream");
     List result = names.stream().filter(s->s.startsWith("S")).collect(Collectors.toList());

sorted: The sorted method is used to sort the stream.

     List names = Arrays.asList("Reflection","Collection","Stream");
     List result = names.stream().sorted().collect(Collectors.toList());

Terminal Operations:

collect: The collect method is used to return the result of the intermediate operations performed on the stream.

     List number = Arrays.asList(2,3,4,5,3);
     Set square = number.stream().map(x->x*x).collect(Collectors.toSet());

forEach: The forEach method is used to iterate through every element of the stream.

     List number = Arrays.asList(2,3,4,5);
     number.stream().map(x->x*x).forEach(y->System.out.println(y));

reduce: The reduce method is used to reduce the elements of a stream to a single value.The reduce method takes a BinaryOperator as a parameter.

     List number = Arrays.asList(2,3,4,5);
     int even = number.stream().filter(x->x%2==0).reduce(0,(ans,i)-> ans+i);

## Lambda Expressions

A lambda expression is a short block of code that takes in parameters and returns a value. Lambda expressions are similar to methods, but they do not need a name and they can be implemented right in the body of a method.

(parameter1, parameter2) -> { code block }

## Functional Interfaces

A functional interface is an interface that contains only one abstract method. They can have only one functionality to exhibit. From Java 8 onwards, [lambda expressions](https://www.geeksforgeeks.org/lambda-expressions-java-8/) can be used to represent the instance of a functional interface. A functional interface can have any number of default methods. Runnable, ActionListener, Comparable are some of the examples of functional interfaces.

     @FunctionalInterface
 
     interface Square {
       int calculate(int x);
     }


## Supplier, Consumer and BiConsumer

Supplier is a functional interface, in Java 8 under package java.util.function, that represents the structure and does not take any input but returns an output. This functional interface can be used as the assignment target for a lambda expression or method reference.

     @FunctionalInterface
     public interface Supplier<T> {

        T get();

     }

Consumer functional interface in Java 8 under package java.util.function represents the structure and takes input but does not return any output. This functional interface can be used as the assignment target for a lambda expression or method reference. 

     @FunctionalInterface
     public interface Consumer<T> {

       void accept(T t);

       default Consumer<T> andThen(Consumer<? super T> after);

     }

BiConsumer is a functional interface and can therefore be used as the assignment target for a lambda expression or method reference. It represents an operation that accepts two input arguments and returns no result. This is the two-arity specialization of Consumer. Unlike most other functional interfaces, BiConsumer is expected to operate via side-effects.

     @FunctionalInterface
     public interface BiConsumer<T, U> {

       void accept(T t, U u);

       default BiConsumer<T,U>	andThen(BiConsumer<? super T,? super U> after)

     }


## Predicate and BiPredicate

The Functional Interface PREDICATE is defined in the java.util.function package. It improves manageability of code, helps in unit-testing them separately, and contain some methods like:

* **isEqual(Object targetRef) :** Returns a predicate that tests if two arguments are equal according to Objects.equals(Object, Object).

* **and(Predicate other) :** Returns a composed predicate that represents a short-circuiting logical AND of this predicate and another.

* **negate() :** Returns a predicate that represents the logical negation of this predicate.

* **or(Predicate other) :** Returns a composed predicate that represents a short-circuiting logical OR of this predicate and another.

* **test(T t) :** Evaluates this predicate on the given argument.boolean test(T t)


## Function and BiFunction

The Function interface is a pre-defined functional interface that can be used as an assignment target for a lambda expression or method reference. It takes a single parameter and returns result by calling the apply() method. While the BiFunction interface is also a pre-defined functional interface that takes two parameters and returns a result. It is similar to the Function interface except it takes two parameters.

    @FunctionalInterface
    public interface Function<T, R>

    @FunctionalInterface
    public interface BiFunction<T, U, R>

EXAMPLE:

    import java.util.function.BiFunction;
    import java.util.function.Function;

    public class SampleFunctionBiFunctionTest {
    public static void main(String[] args) {
      Function<Integer, Integer> printNumber = a -> a*10;
      System.out.println("The number is: "+ printNumber.apply(10));

      BiFunction<Integer, Integer, Integer> add = (a, b) -> a+b;
      System.out.println("The addition of two numbers are: "+ add.apply(3,2));
    }
    }


## UnaryOperator and BinaryOperator

java.util.function.UnaryOperator is a java 8 functional interface that extends java.util.function.Function. UnaryOperator is used to work on a single operand. It returns the same type as an operand. UnaryOperator can be used as lambda expression to pass as an argument. While defining UnaryOperator, we need to define Function.apply(Object) where Function will be the instance of UnaryOperator.

     UnaryOperator<Integer> uOp = (Integer i) -> i * 10;

java.util.function.BinaryOperator is a functional interface that can be assigned as lambda expression. BinaryOperator extends java.util.function.BiFunction. It accepts two operands of the same type and process it and then returns results of the same type as operands.

     BinaryOperator<Integer> bOp = (Integer i1, Integer i2) -> i1 * i2 * 10;

## Using Java Streams with Collections.

Filtering Collection by using Stream

      List<Float> productPriceList2 =productsList.stream()  
                                     .filter(p -> p.price > 30000)// filtering data  
                                     .map(p->p.price)        // fetching price  
                                     .collect(Collectors.toList()); //

Java Stream Iterating

      Stream.iterate(1, element->element+1)  
        .filter(element->element%5==0)  
        .limit(5)  
        .forEach(System.out::println);

Filtering and Iterating Collection

         productsList.stream()  
                             .filter(product -> product.price == 30000)  
                             .forEach(product -> System.out.println(product.name));

reduce() Method in Collection   

      Float totalPrice = productsList.stream()  
                    .map(product->product.price)  
                    .reduce(0.0f,(sum, price)->sum+price);  

Sum by using Collectors Methods

       double totalPrice3 = productsList.stream()  
                        .collect(Collectors.summingDouble(product->product.price)); 
  

Find Max and Min Product Price

      Product productA = productsList.stream().max((product1, product2)->product1.price > product2.price ? 1: -1).get();    

      Product productB = productsList.stream().min((product1, product2)->product1.price > product2.price ? 1: -1).get();    

count() Method in Collection

      long count = productsList.stream()  
                    .filter(product->product.price<30000)  
                    .count();  

Convert List into Set

     Set<Float> productPriceList =   
            productsList.stream()  
            .filter(product->product.price < 30000)   // filter product on the base of price  
            .map(product->product.price)  
            .collect(Collectors.toSet());

Convert List into Map

     Map<Integer,String> productPriceMap =   
            productsList.stream()  
                        .collect(Collectors.toMap(p->p.id, p->p.name));  

Method Reference in stream

     List<Float> productPriceList =   
                  productsList.stream()  
                            .filter(p -> p.price > 30000) // filtering data  
                            .map(Product::getPrice)         // fetching price by referring getPrice method  
                            .collect(Collectors.toList());  // collecting as list  

