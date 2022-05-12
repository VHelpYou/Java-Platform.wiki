# MultiThreading

Multithreading is a Java feature that allows concurrent execution of two or more parts of a program for maximum utilization of CPU. <br/>
Each part of such a program is called a thread. So, threads are light-weight processes within a process.

Threads can be created by using two mechanisms :
> 1. Extending the Thread class
> 2. Implementing the Runnable Interface
```
class MultithreadingDemo extends Thread {/* Extending java.lang.Thread class */
    //override the run method.
    public void run()
    {

    }
    }
```
```
class MultithreadingDemo implements Runnable { /* Implementing Runnable interface*/
    override run method
    public void run()
    {

    }
}
```
But while spanning a thread created using Runnable has to be wrapped
inside the Thread Class and call.
```
Thread object
                = new Thread(new MultithreadingDemo());
            object.start();
```
## Lifecycle and States of a Thread in Java
1. New
2. Runnable
3. Blocked
4. Waiting
5. Timed Waiting
6. Terminated

<img width="858" alt="image" src="https://user-images.githubusercontent.com/19195479/167752224-1d4cc004-6176-4ae9-a0e9-aa7369c28d23.png">

` Thread.getState() `
` Declaration: public static final Thread.State `
## Thread Pools in Java
A thread pool reuses previously created threads to execute current tasks and offers a solution to the problem of thread cycle overhead and resource thrashing.

## Synchronization in Java
Multi-threaded programs may often come to a situation where multiple threads try to access the same resources and finally produce erroneous and unforeseen results.
There are 2 Ways to handle this problem
1. Synchronized block
2. Synchronized Method

```
synchronized(sync_object)
{
   // Access shared variables and other
   // shared resources
}
```

REF
https://www.baeldung.com/java-executor-service-tutorial
