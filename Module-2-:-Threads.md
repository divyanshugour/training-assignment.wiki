## Creating Threads and starting.

There are two ways to create a thread:

1. By extending Thread class

     class Multi extends Thread{  
     public void run(){  
     System.out.println("thread is running...");  
     }  
     public static void main(String args[]){  
     Multi t1=new Multi();  
     t1.start();  
     }  
     }  

2. By implementing Runnable interface.

     class Multi3 implements Runnable{  
     public void run(){  
     System.out.println("thread is running...");  
     }  
  
     public  static void main(String args[]){  
     Multi3 m1=new Multi3();  
     Thread t1 =new Thread(m1);   // Using the constructor Thread(Runnable r)  
     t1.start();  
     }  
     }  

## Thread States.

To work with threads in a program, it is important to identify thread state. The following figure shows thread states in Java thread life cycle.

![image](https://user-images.githubusercontent.com/78845422/217154606-357d551d-4a70-44af-ba41-d4f50b32dc99.png)

A thread is a path of execution in a program that goes through the following states of a thread. The five states are as follows:

1. New

When an instance of the Thread class is created a new thread is born and is known to be in New-born state. That is, when a thread is born, it enters into new state but its execution phase has not been started yet on the instance.

In simpler terms, Thread object is created but it cannot execute any program statement because it is not in an execution state of the thread. Only start() method can be called on a new thread; otherwise, an IllegalThreadStateException will be thrown.

2. Runnable

The second phase of a new-born thread is the execution phase. When the start() method is called on a the new instance of a thread, it enters into a runnable state.
In the runnable state, thread is ready for execution and is waiting for availability of the processor (CPU time). There are many threads that are ready for execution, they all are waiting in a queue (line).

If all threads have equal priority, a time slot is assigned for each thread execution on the basis of first-come, first-serve manner by CPU. The process of allocating time to threads is known as time slicing. A thread can come into runnable state from running, waiting, or new states.

3. Running

Running means Processor (CPU) has allocated time slot to thread for its execution. When thread scheduler selects a thread from the runnable state for execution, it goes into running state. 

A running thread may give up its control in any one of the following situations and can enter into the blocked state.

* When sleep() method is invoked on a thread to sleep for specified time period, the thread is out of queue during this time period. The thread again reenters into the runnable state as soon as this time period is elapsed.

* When a thread is suspended using suspend() method for some time in order to satisfy some conditions. A suspended thread can be revived by using resume() method.

* When wait() method is called on a thread to wait for some time. The thread in wait state can be run again using notify() or notifyAll() method.

4. Blocked (Non-runnable state)

A thread is considered to be in the blocked state when it is suspended, sleeping, or waiting for some time in order to satisfy some condition.

5. Dead


## Sleep, notify, notifyAll, yield, join methods.
## Synchronization.
## Locks.
## Thread Interaction.