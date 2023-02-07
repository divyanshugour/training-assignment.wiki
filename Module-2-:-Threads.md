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

**1. New**

When an instance of the Thread class is created a new thread is born and is known to be in New-born state. That is, when a thread is born, it enters into new state but its execution phase has not been started yet on the instance.

In simpler terms, Thread object is created but it cannot execute any program statement because it is not in an execution state of the thread. Only start() method can be called on a new thread; otherwise, an IllegalThreadStateException will be thrown.

**2. Runnable**

The second phase of a new-born thread is the execution phase. When the start() method is called on a the new instance of a thread, it enters into a runnable state.
In the runnable state, thread is ready for execution and is waiting for availability of the processor (CPU time). There are many threads that are ready for execution, they all are waiting in a queue (line).

If all threads have equal priority, a time slot is assigned for each thread execution on the basis of first-come, first-serve manner by CPU. The process of allocating time to threads is known as time slicing. A thread can come into runnable state from running, waiting, or new states.

**3. Running**

Running means Processor (CPU) has allocated time slot to thread for its execution. When thread scheduler selects a thread from the runnable state for execution, it goes into running state. 

A running thread may give up its control in any one of the following situations and can enter into the blocked state.

* When sleep() method is invoked on a thread to sleep for specified time period, the thread is out of queue during this time period. The thread again reenters into the runnable state as soon as this time period is elapsed.

* When a thread is suspended using suspend() method for some time in order to satisfy some conditions. A suspended thread can be revived by using resume() method.

* When wait() method is called on a thread to wait for some time. The thread in wait state can be run again using notify() or notifyAll() method.

**4. Blocked (Non-runnable state)**

A thread is considered to be in the blocked state when it is suspended, sleeping, or waiting for some time in order to satisfy some condition.

**5. Dead**

A thread dies or moves into dead state automatically when its run() method completes the execution of statements. That is, a thread is terminated or dead when a thread comes out of run() method. A thread can also be dead when the stop() method is called.

## Sleep, notify, notifyAll, yield, join methods.

The **yield()** basically means that the thread is not doing anything particularly important and if any other threads or processes need to be run, they should run. Otherwise, the current thread will continue to run.

     public static void yield()

**sleep()** Method causes the currently executing thread to sleep for the specified number of milliseconds, subject to the precision and accuracy of system timers and schedulers.

     public static void sleep(long mls) throws InterruptedException   
     public static void sleep(long mls, int n) throws InterruptedException    

The **join()** method of thread class waits for a thread to die. It is used when you want one thread to wait for completion of another. This process is like a relay race where the second runner waits until the first runner comes and hand over the flag to him.

     public final void join()throws InterruptedException  
     public void join(long millis)throwsInterruptedException  
     public final void join(long millis, int nanos)throws InterruptedException  

The **notifyAll()** method of thread class is used to wake up all threads. This method gives the notification to all waiting threads of a particular object.

     public final void notifyAll()  

The **notify()** method of thread class is used to wake up a single thread. This method gives the notification for only one thread which is waiting for a particular object.

     public final void notify()  


## Synchronization.

Synchronization in Java is the capability to control the access of multiple threads to any shared resource. Java Synchronization is better option where we want to allow only one thread to access the shared resource.

There are two types of thread synchronization mutual exclusive and inter-thread communication.

* Mutual Exclusive
* Cooperation (Inter-thread communication in java)

Mutual Exclusive helps keep threads from interfering with one another while sharing data. It can be achieved by using the following three ways:

* By Using Synchronized Method
* By Using Synchronized Block
* By Using Static Synchronization

## Locks.

Synchronization is built around an internal entity known as the lock or monitor. Every object has a lock associated with it. By convention, a thread that needs consistent access to an object's fields has to acquire the object's lock before accessing them, and then release the lock when it's done with them.

From Java 5 the package java.util.concurrent.locks contains several lock implementations.

In Java, Lock is an interface available in the Java.util.concurrent.locks package. Java lock acts as thread synchronization mechanisms that are similar to the synchronized blocks. After some time, a new locking mechanism was introduced. It is very flexible and provides more options in comparison to the Synchronized block.

## Thread Interaction.

wait(), notify(), and notifyAll() must be called from within a synchronized context. A thread can't invoke a wait or notify method on an object unless it owns that object's lock.



Method Signature | Description
-- | --
final void wait( ) throws InterruptedException | Calling this method will male calling thread to give up the monitor and go to sleep until some other thread enters the same monitor and calls notify( ) method.
final void notify( ) | This method is similar to notify(), but it wakes up all the threads which are on waiting for state for object lock but only one thread will get access to object lock.



wait(), notify(), and notifyAll() must be called from within a synchronized context. A thread can't invoke a wait or notify method on an object unless it owns that object's lock.

