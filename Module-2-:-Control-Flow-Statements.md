Java compiler executes the code from top to bottom. The statements in the code are executed according to the order in which they appear. However, [Java](https://www.javatpoint.com/java-tutorial) provides statements that can be used to control the flow of Java code. Such statements are called control flow statements. It is one of the fundamental features of Java, which provides a smooth flow of program.

## For Loop

In Java, [for loop](https://www.javatpoint.com/java-for-loop) is similar to [C](https://www.javatpoint.com/c-programming-language-tutorial) and [C++](https://www.javatpoint.com/cpp-tutorial). It enables us to initialize the loop variable, check the condition, and increment/decrement in a single line of code. We use the for loop only when we exactly know the number of times, we want to execute the block of code.

    for(initialization, condition, increment/decrement) {    
    //block of statements    
    }

## Enhanced For Loop

Java provides an enhanced for loop to traverse the data structures like array or collection. In the for-each loop, we don't need to update the loop variable. The syntax to use the for-each loop in java is given below.

    for(data_type var : array_name/collection_name){    
    //statements    
    }    


## While Loop

The [while loop](https://www.javatpoint.com/java-while-loop) is also used to iterate over the number of statements multiple times. However, if we don't know the number of iterations in advance, it is recommended to use a while loop. Unlike for loop, the initialization and increment/decrement doesn't take place inside the loop statement in while loop.

    while(condition){    
    //looping statements    
    }    

## Switch

In Java, [Switch statements](https://www.javatpoint.com/java-switch) are similar to if-else-if statements. The switch statement contains multiple blocks of code called cases and a single case is executed based on the variable which is being switched. The switch statement is easier to use instead of if-else-if statements. It also enhances the readability of the program.

    switch (expression){  
        case value1:  
            statement1;  
            break;  
        .  
        .  
        .  
        case valueN:  
            statement;  
            break;  
        default:  
            default statement;  
    }  


## Do Loop

The [do-while loop](https://www.javatpoint.com/java-do-while-loop) checks the condition at the end of the loop after executing the loop statements. When the number of iteration is not known and we have to execute the loop at least once, we can use do-while loop.

    do     
    {    
    //statements    
    } while (condition);    

## Continue/Break

As the name suggests, the [break statement](https://www.javatpoint.com/java-break) is used to break the current flow of the program and transfer the control to the next statement outside a loop or switch statement. However, it breaks only the inner loop in the case of the nested loop.

    for(int i = 0; i<= 10; i++) {  
        System.out.println(i);  
        if(i==6) {  
            break;  
    }  
    }  

Unlike break statement, the [continue statement](https://www.javatpoint.com/java-continue) doesn't break the loop, whereas, it skips the specific part of the loop and jumps to the next iteration of the loop immediately.

    for (int j = i; j<=5; j++) {    
        if(j == 4) {  
            continue;  
        }  
        System.out.println(j);  
    }  

## Labelled/Unlabelled Statements

Yes. Java supports labeled statements. You can put a label before a for statement and use the break/continue controls to jump to that label. 


 public class Tester {
   public static void main(String args[]) {

      first:
         for (int i = 0; i < 3; i++) {
            for (int j = 0; j < 3; j++){
               if(i == 1){
                  continue first;
               }
               System.out.print(" [i = " + i + ", j = " + j + "] ");
            }
         }
         System.out.println();
     
      second:
         for (int i = 0; i < 3; i++) {
            for (int j = 0; j < 3; j++){
               if(i == 1){
                  break second;
               }
               System.out.print(" [i = " + i + ", j = " + j + "] ");
            }
         }
    }
 }