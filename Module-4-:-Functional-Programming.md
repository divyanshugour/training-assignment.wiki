## Functional Programming

Functions are fundamental to code organization; they exist in all higher-order programming languages. Generally, functional programming means using functions to the best effect for creating clean and maintainable software. More specifically, functional programming is a set of approaches to coding, usually described as a programming paradigm.

Functional programming aims to write code that is clearer to understand and more bug resistant. This is achieved by avoiding using flow-control statements (for, while, break, continue, goto) which make the code harder to follow. Also, functional programming requires us to write pure, deterministic functions which are less likely to be buggy.

### The Tenets of Functional Programming

So far, we have learned that functional programming is dependent on a few rules. They are as follows.

1. Don’t mutate data
2. Use pure functions: fixed output for fixed inputs, and no side effects
3. Use expressions and declarations

When we satisfy these conditions, we can say our code is functional.

### Pure Functions

Pure functions take some input and give a fixed output. Also, they cause no side effects in the outside world.

    const add = (a, b) => a + b;

Here, add is a pure function. This is because, for a fixed value of a and b, the output will always be the same.

     const SECRET = 42;  
     const getId = (a) => SECRET * a;

getId is not a pure function. The reason is that it uses the global variable SECRET for computing the output. If SECRET were to change, the getId function will return a different value for the same input. Thus, it is not a pure function.

## Functional Programming in JavaScript

### Filter

As the name suggests, this filters the array.

     array.filter(condition);

The condition here is a function that gets each item of the array, and it should decide whether to keep the item or not and return the truthy boolean value for that.

     const filterEven = x => x%2 === 0;  
     [1, 2, 3].filter(filterEven);  
     // [2]

Notice that filterEven is a pure function. If it had been impure, then it would have made the entire filter call impure.

### Map

map maps each item of array to a function and creates a new array based on the return values of the function calls.

    array.map(mapper)

mapper is a function that takes an item of an array as input and returns the output.

     const double = x => 2 * x;  
     [1, 2, 3].map(double);  
     // [2, 4, 6]

### Reduce

reduce reduces the array to a single value.

     array.reduce(reducer);

reducer is a function that takes the accumulated value and the next item in the array and returns the new value. It is called like this for all values in the array, one after another.

     const sum = (accumulatedSum, arrayItem) => accumulatedSum + arrayItem  
     [1, 2, 3].reduce(sum);
     // 6

### Currying in Functional Programming

Currying is another tool used heavily in functional code. The arity of a function refers to how many arguments it receives.

Currying a function turns a function that has an arity of more than 1, to 1. It does this by returning an inner function to take the next argument. Here's an example:

     function add(firstNum, secondNum){
	     return firstNum + secondNum;
     }

     // Lets curry this function

     function curryAdd(firstNum){
  	     return function(secondNum){
                 return firstNum + secondNum;
         }
     }

### Recursion

Recursion allows us to stop mutating state variables, for one.

There are also certain data structures (tree structures) that are more efficient when solved with recursion. They generally require less code, so some coders like the readability of recursion.

     function recurse(start, end){
         if (start == end) {
             console.log(end)
             return;
         } else {
             console.log(start)
             return recurse(start+1, end)
         }
     }


### Function composition

Function composition allows us to take two or more functions and turn them into one function that does exactly what the two functions (or more) do.

     function add10(num) {
     	 return num + 10;
     }
     function add100(num) {
         return num + 100;
     }

     // We can compose these two down to =>
     function composed(num){
	  return add10(add100(num));
     }

Composition allows you to structure your code out of re-usable functions, to stop repeating yourself. You can start to treat functions like small building blocks you can combine together to achieve a more complicated output.

These then become the "units" or the computation power in your programs. They're lots of small functions that work generically, all composed into larger functions to do the "real" work.

It's a powerful way of architecting your code, and keeps you from creating huge functions copied and pasted with tiny differences between them.

It can also help you test when your code is not tightly coupled. And it makes your code more reusable. You can just change the composition of your functions or add more tiny functions into the composition, rather than having all the code copied and pasted all over the codebase (for when you need it to do something similar but not quite the same as another function).






