1. Introduction
2. Ways to Define A Thread
    * By Extending Thread class
    * By Implementing Runnable interface
3. Getting and Setting Name of A Thread
4. Thread Priorities
5. Methods To Prevent(Stop) Thread Execution
    * yield()
    * join()
    * sleep()
6. Synchronization
7. Inter Thread communication
8. Deadlock
9. Daemon Threads
10. Multi Threading Enhancements

# Introduction
## Multi-Taksing
* Executing several tasks simultaneously is the concept of multitasking.
* There are two types of multitasking.
    1. Process Based Multitasking
    2. Thread Based Multitasking
## Process Based Multi-Tasking
* Executing several tasks simultaneously where each task is a separate independent program(process) such type of multitasking is called process based multitasking.  
Ex:
* While typing a java program in the editor we can mp3 audio songs from same system. At the same time we can download a file from net. All these tasks are independent of each other and executing simultaneously and hence it is Process based multitasking.
* This type of multitasking is best suitable at "os level".
## Thread Based Multitasking
* Executing several tasks simultaneously where each task is a separate independent part of the same program, is called Thread based multitasking.
* And each independent part is called a "Thread".
* This type of multitasking is best suitable for "programatic level".
* Whether it is process based or Thread based the main objective of multitasking is to improve performance of the system by reducing response time.
* The main important application areas of multithreading are:
    1. To implement multimedia graphics.
    2. To develop animations.
    3. To develop video games.
    4. To develop web and application servers.
* When compared with old languages like "C++", developing multithreading applications are very easy in java because java provides in built support for multithreading through a rich API (Thread, Runnable, ThreadGroup, ThreadLocal...etc).
* In multithreading on 10% of the work the programmer is required to do and 90% of the work will be down by java API.
# Ways to Define A Thread
## Defining A Thread
* We can define a thread in the following 2 ways:
    1. By extending Thread class.
    2. By implementing Runnable interface.
### By exending Thread class
```java
class MyThread extends Thread { //Defining A Thread
    public void run() { //Job of Thread and Executed by Child Thread
        for (int i = 0; i < 10; i++) {
            System.out.println("Child Thread");
        }
    }
}
class Main {
    public static void main(String[] args) {
        MyThread t =  new MyThread();   //Thread Instantiation
        t.start();  //Starting of a Thread
        for (int i = 0; i < 10; i++) {  //Executed By Main Thread
            System.out.println("Main Thread");
        }
    }
}
```
Case 1: Thread Scheduler
* It is the part of JVM.
* It is responsible to schedule threads i.e., if multiple threads are waiting to get the chance of execution then in which order threads will be executed is decided by thread scheduler.
* We can not expect exact algorithm followed by thread scheduler. It is varied from JVM to JVM. Hence, we can not expect threads execution order and exact output.
* Hence whenever situation comes to multi threading, there is no guarantee for exact output but, we can provide several possible outputs.
* The following are various possible outputs for the aobve program.

| Thread 1 | Thread 2 | Thread 3 |
| --- | --- | --- |
| Main Thread | Main Thread | Main Thread |
| Main Thread | Child Thread | Child Thread |
| Main Thread | Child Thread | Child Thread |
| Main Thread | Main Thread | Child Thread |
| Main Thread | Main Thread | Child Thread |
| Main Thread | Main Thread | Child Thread |
| Main Thread | Main Thread | Child Thread |
| Main Thread | Child Thread | Child Thread |
| Main Thread | Child Thread | Child Thread |
| Child Thread | Main Thread | Child Thread |
| Child Thread | Main Thread | Child Thread |
| Child Thread | Main Thread | Child Thread |
| Child Thread | Main Thread | Main Thread |
| Child Thread | Child Thread | Main Thread |
| Child Thread | Child Thread | Main Thread |
| Child Thread | Child Thread | Main Thread |
| Child Thread | Child Thread | Main Thread |
| Child Thread | Child Thread | Main Thread |
| Child Thread | Child Thread | Main Thread |
| Child Thread | Child Thread | Main Thread |

Case 2: Difference between t.start() and t.run() methods
*  In the case of t.start() a new Thread will be created which is responsible for the execution of run() method.
* But in the case of t.run() no new Thread will be created and run() method will be executed just like a normal method by the main Thread.
* In the above program if we are replacing t.start() with t.run() the following is the output.
```java
/*
Child Thread
Child Thread
Child Thread
Child Thread
Child Thread
Child Thread
Child Thread
Child Thread
Child Thread
Child Thread
Main Thread
Main Thread
Main Thread
Main Thread
Main Thread
Main Thread
Main Thread
Main Thread
Main Thread
Main Thread
*/
```
* Entire output produced by only main Thread.

Case 3: importance of Thread class start() method
* For every Thread the required mandatory activities like registering the Thread with Thread Scheduler will takes care by Thread class start() method and programmer is responsible just to define the job of the Thread inside run() method.
* That is start() method acts as best assistant to the programmer.
```java
start()
{
    1. Register Thread with Thread Scheduler
    2. Perform all other mandatory activities.
    3. Invoke or calling run() method.
}
```
* We can conclude that without executing Thread class start() method there is no chance of starting a new Thread in java. Due to this start() is considered as heart of multithreading.

Case 4: Overloading of run() method
* Overloading of run() method is always possible. But, thread class start() can invoke no argument run(). The other overloaded method we have to call explicitly like a normal method call.
```java
class MyThread extends Thread {
    public void run() {
        System.out.println("no arg method");
    }
    public void run(int i) {
        System.out.println("int arg method");
    }
}
class Main {
    public static void main(String[] args) {
        MyThread t = new MyThread();
        t.start();
    }
    //no arg method
}
```
Case 5: If we are not overriding run() method
* If we are not overriding run() method then Thread class run() method will be executed which has empty implementation and hence we won't get any output.
* It is highly recommended to override run() method. Otherwise don't go for multithreading concept.
```java
class MyThread extends Thread {}
class Main
{
    public static void main(String[] args) {
        MyThread t=new MyThread();
        t.start();
    }
}
```
Case 6: overriding of start() method
* If we override start() method then our start() method will be executed just like a normal method call and no new Thread will be started.
```java
class MyThread extends Thread {
    public void start() {
        System.out.println("start method");
    }
    public void run() {
        System.out.println("run method");
    }
}
class Main {
    public static void main(String[] args) {
        MyThread t = new MyThread();
        t.start();
        System.out.println("main method");
    }
    /*
    start method
    main method
     */
}
```
* Entire output produced by only main Thread.
Note : It is never recommended to override start() method. Otherwise, don't go for multi threading concept.

Case 7:
```java
class MyThread extends Thread {
    public void start() {
        super.start();
        System.out.println("start method");
    }
    public void run() {
        System.out.println("run method");
    }
}
class Main {
    public static void main(String[] args) {
        MyThread t = new MyThread();
        t.start();
        System.out.println("main method");
    }
    /*Posiibility1
    start method
    main method
    run method
     */
    /*Posiibility2
    start method
    run method
    main method
     */
    /*Posiibility3
    run method
    start method
    main method
     */
}
```
Case 8: life cycle of the Thread

![alt text](image.png)

* Once we created a Thread object then the Thread is said to be in new state or born state.
* Once we call start() method then the Thread will be entered into Ready or Runnable state.
* If Thread Scheduler allocates CPU then the Thread will be entered into running state.
* Once run() method completes then the Thread will entered into dead state.

Case 9:
After starting a Thread we are not allowed to restart the same Thread once again. Otherwise we will get runtime exception saying "IllegalThreadStateException".
```java
class Main {
    public static void main(String[] args) {
        Thread t=new Thread();
        t.start();
        System.out.println("Main Method");
        t.start();
        /*
        Main Method
        Exception in thread "main" java.lang.IllegalThreadStateException
        	at java.base/java.lang.Thread.start(Thread.java:1416)
        	at Main.main(Main.java:6)
         */
    }
}
```
### By Implementing Runnable Interface
![alt text](image-1.png)
* We can define a Thread by implementing Runnable interface.
* Runnable interface present in java.lang package and it contains only one method "public void run()".
```java
class MyRunnable implements Runnable {
    public void run() {
        for(int i = 0; i < 10; i++) {   //Job of a Thread
            System.out.println("Child Thread");
        }
    }
}
class Main {
    public static void main(String[] args) {
        MyRunnable r = new MyRunnable();
        Thread t = new Thread(r);
        t.start();
        //r - Target Runnable
        for (int i = 0; i<10; i++){
            System.out.println("Main Thread");
        }
    }
}
/*
Main Thread
Main Thread
Child Thread
Child Thread
Child Thread
Child Thread
Child Thread
Child Thread
Child Thread
Main Thread
Main Thread
Main Thread
Main Thread
Main Thread
Child Thread
Child Thread
Child Thread
Main Thread
Main Thread
Main Thread
*/
```
* We can't expect exact output but there are several possible outputs.

## Case Study
```java
class MyRunnable implements Runnable {
    public void run() {
        for(int i = 0; i < 5; i++) {
            System.out.println("Child Class");
        }
    }
}
class Main {
    public static void main(String[] args) {
        MyRunnable r=new MyRunnable();
        Thread t1=new Thread();
        Thread t2=new Thread(r);
        for(int i = 0; i<5; i++){
            System.out.println("Main Class");
        }
    }
}
```
Case 1: t1.start()
* A new Thread will be created which is responsible for the execution of Thread class run() method, which has empty implementation.

Case 2: t1.run()
* No new Thread will be created but Thread class run() method will be executed just like a normal method call.

Case 3: t2.start()
* New Thread will be created which is responsible for the execution of MyRunnable run() method.

Case 4: t2.run()
* No new Thread will be created and MyRunnable run() method will be executed just like a normal method call.

Case 5: r.start()
* We will get compile time error saying start()method is not available in MyRunnable class.

Case 6: r.run()
* No new Thread will be created and MyRunnable class run() method will be executed just like a normal method call.

## Which Approachis Best To Define A thread?
* Among the 2 ways of defining a Thread, implements Runnable approach is always recommended.
* In the 1st approach our class should always extends Thread class there is no chance of extending any other class hence we are missing the benefits of inheritance.
* But in the 2nd approach while implementing Runnable interface we can extend some other class also. Hence implements Runnable mechanism is recommended to define a Thread.

## Thread Class Constructors
```java
Thread t=new Thread();
Thread t=new Thread(Runnable r);
Thread t=new Thread(String name);
Thread t=new Thread(Runnable r,String name);
Thread t=new Thread(ThreadGroup g,String name);
Thread t=new Thread(ThreadGroup g,Runnable r);
Thread t=new Thread(ThreadGroup g,Runnable r,String name);
Thread t=new Thread(ThreadGroup g,Runnable r,String name,long stackSize);
```
## Non-Recommended Approach to Define A Thread
```java
class MyThread extends Thread {
    public void run() {
        System.out.println("Child Thread");
    }
}
class Main {
    public static void main(String[] args) {
        MyThread t = new MyThread();
        Thread t1 = new Thread(t);
        t1.start();
        System.out.println("Main Thread");
    }
    /*
    Main Thread
    Child Thread
     */
    /*
    Child Thread
    Main Thread
     */
}
```

# Getting and Setting Name of A Thread
* Every Thread in java has some name. It may be provided explicitly by the programmer or automatically generated by JVM.
* We can get and set name of a Thread by using the following 2 methods of Thread class.
    1. public final String getName()
    2. public final void setName(String name)
```java
class MyThread extends Thread {
}
class Main extends Thread {
    public static void main(String[] args) {
        System.out.println(Thread.currentThread().getName());
        MyThread t = new MyThread();
        System.out.println(t.getName());
        Thread.currentThread().setName("Rudra Thread");
        System.out.println(Thread.currentThread().getName());
    }
    /*
    main
    Thread-0
    Rudra Thread
     */
}
```
Note: We can get current executing Thread object reference by using Thread.currentThread() method. 
```java
class MyThread extends Thread {
    public void run() {
        System.out.println("run() Executed By: "+ Thread.currentThread().getName());
    }
}
class Main extends Thread {
    public static void main(String[] args) {
        MyThread t = new MyThread();
        t.start();
        System.out.println("main() Executed By: "+ Thread.currentThread().getName());
    }
    /*
    main() Executed By: main
    run() Executed By: Thread-0

     */
    /*
    run() Executed By: Thread-0
    main() Executed By: main
     */
}
```

# Thread Priorities
* Every Thread in java has some priority. It may be default priority generated by JVM (or) explicitly provided by the programmer.
* The valid range of Thread priorities is 1 to 10[but not 0 to 10] where 1 is the least priority and 10 is highest priority.
* Thread class defines the following constants to represent some standard priorities.
    1. Thread. MIN_PRIORITY----------1
    2. Thread. MAX_PRIORITY----------10
    3. Thread. NORM_PRIORITY--------5
* There are no constants like Thread.LOW_PRIORITY, Thread.HIGH_PRIORITY
* Thread scheduler uses these priorities while allocating CPU.
* The Thread which is having highest priority will get chance for 1st execution.
* If 2 Threads having the same priority then we can't expect exact execution order it depends on Thread scheduler behavior.
* We can get and set the priority of a Thread by using the following methods.
    1. public final int getPriority()
    2. public final void setPriority(int newPriority);//the allowed values are 1 to 10
* The allowed values are 1 to 10 otherwise we will get runtime exception saying "IllegalArgumentException".
```java
t.setPriority(7)    //valid
t.setPriority(17)    //IllegalArgumentException
```

## Default Priority
* The default priority only for the main Thread is 5 but for all the remaining Threads the default priority will be inheriting from parent to child.
* That is whatever the priority parent has by default the same priority will be for the child also.
```java
class MyThread extends Thread {
}
class ThreadPriorityDemo {
    public static void main(String[] args) {
        System.out.println(Thread.currentThread().getPriority());
        Thread.currentThread().setPriority(7);  //->1
        MyThread t = new MyThread();
        System.out.println(t.getPriority());
    }
    /*
    5
    7
     */
}
```
* If we comment Line 1 then child thread priority will become 5.
```java
class MyThread extends Thread {
    public void run() {
        for(int i=0;i<5;i++) {
            System.out.println("child thread");
        }
    }
}
class Main {
    public static void main(String[] args) {
        MyThread t=new MyThread();
        t.setPriority(10); //----> 1
        t.start();
        for(int i=0;i<5;i++) {
            System.out.println("main thread");
        }
    }
    /*
    main thread
    main thread
    main thread
    child thread
    child thread
    child thread
    child thread
    main thread
    main thread
    child thread
     */
}
```
* If we are commenting line 1 then both main and child Threads will have the same priority and hence we can't expect exact execution order.
* If we are not commenting line 1 then child Thread has the priority 10 and main Thread has the priority 5 hence child Thread will get chance for execution and after completing child Thread main Thread will get the chance.
* Some operating systems(like windowsXP) may not provide proper support for Thread priorities. We have to install separate bats provided by vendor to provide support for priorities.

# Methods To Prevent(Stop) Thread Execution
* We can prevent(stop) a Thread execution by using the following methods.
1. yield();
2. join();
3. sleep();
## yield()
* yield() method causes "to pause current executing Thread for giving the chance of remaining waiting Threads of same priority".
* If all waiting Threads have the low priority or if there is no waiting Threads then the same Thread will be continued its execution.
* If several waiting Threads with same priority available then we can't expect exact which Thread will get chance for execution.
* The Thread which is yielded when it get chance once again for execution is depends on mercy of the Thread scheduler.
```java
public static native void yield();
```
![alt text](image-2.png)
```java
class MyThread extends Thread {
    public void run() {
        for (int i = 0; i < 5; i++) {
            Thread.yield(); //->1
            System.out.println("child thread");
        }
    }
}
class Main {
    public static void main(String[] args) {
        MyThread t = new MyThread();
        t.start();
        for (int i = 0; i < 5; i++) {
            System.out.println("main thread");
        }
    }
    /*
    main thread
    main thread
    main thread
    main thread
    main thread
    child thread
    child thread
    child thread
    child thread
    child thread
    */
}
```
In the above program if we comment line 1, then both Threads execute simultaneously and we can not expect which Thread will complete first.
* If we are not commenting line 1 then child Thread always calling yield() method and hence main Thread will get the chance more number of times for execution.
* Hence the chance of completing the main Thread first is high.
Note : Some operating systems may not provide proper support for yield() method.

## join()
* If a Thread wants to wait until completing some other Thread then we should go for join() method.
Example: If a Thread t1 executes t2.join() then t1 should go for waiting state until completing t2.
* If t1 executes t2.join(), then immediately t1 will be entered into waiting state until t2 completes.
* Once t2 completes, then t1 can continue its execution.
![alt text](image-3.png)
* Wedding Cards Printing Thread (t2) has to wait until Venue Fixing Thread (t1) completion. Hence, t2 has to call t1.join().
* Wedding Cards Distribution Thread (t3) has to wait until Wedding Cards Printing Thread (t2) completion. Hence, t3 has to call t2.join().
```java
public final void join() throws InterruptedException
public final void join(long ms) throws InterruptedException
public final void join(long ms,int ns) throws InterruptedException
```
* Every join() method throws InterruptedException, which is checked exception hence compulsory we should handle either by try catch or by throws keyword. Otherwise we will get compiletime error. 
![alt text](image-4.png)

Case1: Waiting of main Thread until completing child Thread
```java
class MyThread extends Thread {
    public void run() {
        for (int i = 0; i < 5; i++) {
            System.out.println("Sita Thread");
            try {
                Thread.sleep(2000);
            } catch (InterruptedException e) {
            }
        }
    }
}
class Main {
    public static void main(String[] args) throws InterruptedException {
        MyThread t = new MyThread();
        t.start();
        t.join(); //--->1
        for (int i = 0; i < 5; i++) {
            System.out.println("Rama Thread");
        }
    }
    /*
    Sita Thread
    Sita Thread
    Sita Thread
    Sita Thread
    Sita Thread
    Rama Thread
    Rama Thread
    Rama Thread
    Rama Thread
    Rama Thread
 */
}
```
* If we are commenting line 1 then both Threads will be executed simultaneously and we can't expect exact execution order.
* If we are not commenting line 1 then main Thread calls join() on child Thread object. Hence, main THread will wait until completing child Thread. In this case output is Sita Thread 5 times followed by Rama Thread 5 times.

```java
class MyThread extends Thread {
    public void run() {
        for (int i = 0; i < 5; i++) {
            System.out.println("Sita Thread");
            try {
                Thread.sleep(2000);
            } catch (InterruptedException e) {
            }
        }
    }
}
class Main {
    public static void main(String[] args) throws InterruptedException {
        MyThread t = new MyThread();
        t.start();
        t.join(5000); //--->1
        for (int i = 0; i < 5; i++) {
            System.out.println("Rama Thread");
        }
    }
    /*
Sita Thread
Sita Thread
Sita Thread
Rama Thread
Rama Thread
Rama Thread
Rama Thread
Rama Thread
Sita Thread
Sita Thread
 */
}
```
Case 2: Waiting of child Thread until completing main Thread
```java
class MyThread extends Thread {
    static Thread mt;
    public void run() {
        try {
            mt.join();
        } catch (InterruptedException e) {
        }
        for (int i = 0; i < 5; i++) {
            System.out.println("Child Thread");
        }
    }
}
class Main {
    public static void main(String[] args) throws InterruptedException {
        MyThread.mt = Thread.currentThread();
        MyThread t = new MyThread();
        t.start();
        for (int i = 0; i < 5; i++) {
            Thread.sleep(2000);
            System.out.println("Main Thread");
        }
    }
    /*
    Main Thread
    Main Thread
    Main Thread
    Main Thread
    Main Thread
    Child Thread
    Child Thread
    Child Thread
    Child Thread
    Child Thread
     */
}
```
* In the above example, child Thread calls join() on main Thread object. Hence, child Thread has to wait until completing main Thread. In this case, output is Main Thread 5 times followed by Child Thread 5 times.
Case 3:
* If main thread calls join() on child thread object and child thread called join() on main thread object then both threads will wait for each other forever and the program will be hanged(like deadlock if a Thread class join() method on the same thread itself then the program will be hanged).
```java
class MyThread extends Thread {
    static Thread mt;
    public void run() {
        try {
            mt.join();
        } catch (InterruptedException e) {
        }
    }
}
class Main {
    public static void main(String[] args) throws InterruptedException {
        MyThread.mt = Thread.currentThread();
        MyThread t = new MyThread();
        t.start();
        t.join();
    }
}
```

Case 4:
* If a Thread calls join Method on the same Thread itself then the program will be stucked (this is something like deadlock). In this case, Thread has to wait infinite amount of time.
```java
class Main {
    public static void main(String[] args) throws InterruptedException {
        Thread.currentThread().join();
    }
}
```

## Sleep()
* If a Thread don't want to perform any operation for a particular amount of time then we should go for sleep() method.
    1. public static native void sleep(long ms) throws InterruptedException
    2. public static void sleep(long ms,int ns)throws InterruptedException

![alt text](image-5.png)

```java
class Main {
    public static void main(String[] args) throws InterruptedException{
        for (int i = 0; i < 5; i++) {
            System.out.println("Slide-"+i);
            Thread.sleep(2000);
        }
    }
    /*
    Slide-0
    Slide-1
    Slide-2
    Slide-3
    Slide-4
    */
}
```

### Interrupting a Thread
Q. How a Thread can interrupt another thread?
* A Thread can interrupt a sleeping or waiting Thread by using interrupt()(break off) method of Thread class.
```java
public void interrupt();
```
```java
class MyThread extends Thread {
    public void run() {
        try {
            for (int i = 0; i < 5; i++) {
                System.out.println("i am lazy Thread :" + i);
                Thread.sleep(2000);
            }
        } catch (InterruptedException e) {
            System.out.println("i got interrupted");
        }
    }
}
class Main {
    public static void main(String[] args) {
        MyThread t = new MyThread();
        t.start();
        t.interrupt(); //--->1
        System.out.println("end of main thread");
    }
    /*
    end of main thread
    i am lazy Thread :0
    i got interrupted
    */
}
```
* If we are commenting line 1 then main Thread won't interrupt child Thread and hence child Thread will be continued until its completion.
* If we are not commenting line 1 then main Thread interrupts child Thread and hence child Thread won't continued until its completion.

Note:
* Whenever we are calling interrupt() method we may not see the effect immediately, if the target Thread is in sleeping or waiting state it will be interrupted immediately.
* If the target Thread is not in sleeping or waiting state then interrupt call will wait until target Thread will enter into sleeping or waiting state. Once target Thread entered into sleeping or waiting state it will effect immediately.
* In its lifetime if the target Thread never entered into sleeping or waiting state then there is no impact of interrupt call simply interrupt call will be wasted.
```java
class MyThread extends Thread {
    public void run() {
        for (int i = 0; i < 5; i++) {
            System.out.println("iam lazy thread");
        }
        System.out.println("I'm entered into sleeping stage");
        try {
            Thread.sleep(3000);
        } catch (InterruptedException e) {
            System.out.println("i got interrupted");
        }
    }
}

class Main {
    public static void main(String[] args) {
        MyThread t = new MyThread();
        t.start();
        t.interrupt();
        System.out.println("end of main thread");
    }
    /*
    end of main thread
    iam lazy thread
    iam lazy thread
    iam lazy thread
    iam lazy thread
    iam lazy thread
    I'm entered into sleeping stage
    i got interrupted
    */
}
```
* In the above program interrupt() method call invoked by main Thread will wait until child Thread entered into sleeping state.
* Once child Thread entered into sleeping state then it will be interrupted immediately.

### Compression of yield, join and sleep() Method?

| Property | Yield() | Join() | Sleep() |
|---------|---------|--------|---------|
|Purpose | To pause current executing Thread for giving the chance of remaining waiting Threads of same priority. | If a Thread wants to wait until completing some other Thread then we should go for join. | If a Thread don't want to perform any operation for a particular amount of time then we should go for sleep() method. |
|Is it overloaded | No | Yes | Yes |
|Is it final | No | Yes | No |
|Does it throw Interruptedexception | No | Yes | Yes |
|Is it native | Yes | No | sleep(long ms)->native, sleep(long ms, int ns)->Non-native |
|Is it static|yes|no|yes|

# Synchronization
* Synchronized is the modifier only applicable for methods and blocks but not for classes and variables.
* If multiple Threads trying to operate on simultaneously on the same java object then there maybe a chance of data inconsistency problem.
* To oversome this problem, we should go for synchronized keyword.
* If a method or block declared as the synchronized then at a time only one Thread is allow to execute that method or block on the given object so that data inconsistency problem will be resolved.
* The main advantage of synchronized keyword is we can resolve data inconsistency problems.
* But the main disadvantage of synchronized keyword is it increases waiting time of the Thread and effects performance of the system.
* Hence if there is no specific requirement then never recommended to use synchronized keyword.
* Internally synchronization concept is implemented by using lock concept.
* Every object in java has a unique lock. Whenever we are using synchronized keyword then only lock concept will come into the picture.
* Acquiring and releasing lock internally takes care by JVM and programmer not responsible for this activity.
* If a Thread wants to execute any synchronized method on the given object 1st it has to get the lock of that object. Once a Thread got the lock of that object then it's allow to execute any synchronized method on that object. If the synchronized method execution completes then automatically Thread releases lock.
* While a Thread executing any synchronized method on the given object the remaining Threads are not allowed execute any synchronized method simultaneously on the same object. But remaining Threads are allowed to execute any non-synchronized method simultaneously. [lock concept is implemented based on object but not based on method].
```java
class X{
    sync m1();
    sync m2();
    m3;
}
```
* Lock concept is implemented based on object but not based on method.
* Object has 2 areas:
    1. Non-synchronized Area -> This area can be accessed by any no.of Threads simultaneously.
    2. Synchronized Area -> This area can be accessed by only one thread at a time.
```java
class X{
    Synchronized m1(){
        // Where ever we are performing update operation(Add/Remove/Delete/Replace) i.e., where state of Object is changing
    }
    m2(){
        //Wherever Object state is won't be changed like read() operation
    }
}
```
* If we are not declaring wish() method as synchronized then both Threads will be executed simultaneously and we will get irregular output.
```java
class ReservationSystem{
    checkAvailibility(){
        //Non-Synchronized because it is read()
    }
    bookTicket(){
        //Synchronized because it is update()
    }
}
```
```java
class Display {
    public void wish(String name) {
        for (int i = 0; i < 5; i++) {
            System.out.print("good morning:");
            try {
                Thread.sleep(1000);
            } catch (InterruptedException e) {
            }
            System.out.println(name);
        }
    }
}
class MyThread extends Thread {
    Display d;
    String name;
    MyThread(Display d, String name) {
        this.d = d;
        this.name = name;
    }
    public void run() {
        d.wish(name);
    }
}
class Main {
    public static void main(String[] args) {
        Display d1 = new Display();
        MyThread t1 = new MyThread(d1, "Vasudev");
        MyThread t2 = new MyThread(d1, "Rudra");
        t1.start();
        t2.start();
    }
}
/*
good morning:good morning:Vasudev
good morning:Rudra
good morning:Vasudev
good morning:Rudra
good morning:Vasudev
good morning:Rudra
good morning:Vasudev
good morning:Rudra
good morning:Vasudev
Rudra
*/
```
* If we declare wish() method as synchronized then the Threads will be executed one by one that is until completing the 1st Thread the 2nd Thread will wait.
```java
class Display {
    public synchronized void wish(String name) {
        for (int i = 0; i < 5; i++) {
            System.out.print("good morning:");
            try {
                Thread.sleep(1000);
            } catch (InterruptedException e) {
            }
            System.out.println(name);
        }
    }
}
class MyThread extends Thread {
    Display d;
    String name;
    MyThread(Display d, String name) {
        this.d = d;
        this.name = name;
    }
    public void run() {
        d.wish(name);
    }
}
class Main {
    public static void main(String[] args) {
        Display d1 = new Display();
        MyThread t1 = new MyThread(d1, "Vasudev");
        MyThread t2 = new MyThread(d1, "Rudra");
        t1.start();
        t2.start();
    }
}
/*
good morning:Vasudev
good morning:Vasudev
good morning:Vasudev
good morning:Vasudev
good morning:Vasudev
good morning:Rudra
good morning:Rudra
good morning:Rudra
good morning:Rudra
good morning:Rudra
*/
```
## Case Study
```java
class Display {
    public synchronized void wish(String name) {
        for (int i = 0; i < 5; i++) {
            System.out.print("good morning:");
            try {
                Thread.sleep(1000);
            } catch (InterruptedException e) {
            }
            System.out.println(name);
        }
    }
}
class MyThread extends Thread {
    Display d;
    String name;
    MyThread(Display d, String name) {
        this.d = d;
        this.name = name;
    }
    public void run() {
        d.wish(name);
    }
}
class Main {
    public static void main(String[] args) {
        Display d1=new Display();
        Display d2=new Display();
        MyThread t1=new MyThread(d1,"dhoni");
        MyThread t2=new MyThread(d2,"yuvaraj");
        t1.start();
        t2.start();
    }
}
/*
good morning:good morning:yuvaraj
good morning:dhoni
good morning:yuvaraj
good morning:dhoni
good morning:yuvaraj
dhoni
good morning:good morning:dhoni
good morning:yuvaraj
good morning:dhoni
yuvaraj
*/
```
![alt text](image-6.png)
* Even though we declared wish() method as synchronized but we will get irregular output in this case, because both Threads are operating on different objects.

Conclusion:
* If multiple threads are operating on multiple objects then there is no impact of Syncronization.
* If multiple threads are operating on same java objects then syncronized concept is required(applicable). 

## Class Level Lock
* Every class in java has a unique lock which is nothing nut class level lock. If a Thread wants to execute a static synchronized method then it required class level lock.
* Once a Thread got class level lock then it is allow to execute any static synchronized method of that class.
* Once mthod execution completes, automatically Thread releases the lock.
* While a Thread executing any static synchronized method the remaining Threads are not allow to execute any static synchronized method of that class simultaneously.
* But remaining Threads are allowed to execute normal synchronized methods, normal static methods, and normal instance methods simultaneously.
* Class level lock and object lock both are different and there is no relationship between these two.
```java
class Display{
    public synchronized void displayn(){
        for (int i = 1; i <= 5; i++) {
            System.out.print(i);
            try{
                Thread.sleep(1000);
            }
            catch(InterruptedException e){
            }
        }
    }
    public synchronized void displayc(){
        for (int i = 65; i <= 70; i++) {
            System.out.print((char)i);
            try{
                Thread.sleep(1000);
            }
            catch(InterruptedException e){
            }
        }
    }
}
class MyThread1 extends Thread{
    Display d;
    MyThread1(Display d){
        this.d = d;
    }
    public void run(){
        d.displayn();
    }
}
class MyThread2 extends Thread{
    Display d;
    MyThread2(Display d){
        this.d = d;
    }
    public void run(){
        d.displayc();
    }
}
class Main{
    public static void main(String[] args) {
        Display d = new Display();
        MyThread1 t1 = new MyThread1(d);
        MyThread2 t2 = new MyThread2(d);
        t1.start();
        t2.start();
    }
    //12345ABCDEF
}
```

## Synchronized block
* If very few lines of the code required synchronization then it's never recommended to declare entire method as synchronized we have to enclose those few lines of the code with in synchronized block.
* The main advantage of synchronized block over synchronized method is it reduces waiting time of Thread and improves performance of the system.
* We can declare Synchronizzed block as follows:
1. To get lock of current object
```java
Synchronized(this){
    //If Thread got lock of current object then only it is allowed to execute this block.
}
```
2. To get the lock of a particular object 'b'
```java
Synchronized(b){
    //If thread got lock of 'b' object then only it is allowed to execute this block.
}
```
3. To get class level lock
```java
Synchronized(Display.class){
    //If thread got class level lock of Display then only it allowed to execute this block.
}
```
```java
class Display {
    public void wish(String name) {
        //1 Lakh Lines Of Code
        synchronized(this){
            for (int i = 0; i < 5; i++) {
                System.out.print("good morning:");
                try {
                    Thread.sleep(1000);
                } catch (InterruptedException e) {
                }
                System.out.println(name);
            }
        }
        //1 Lakh Lines Of Code
    }
}
class MyThread extends Thread {
    Display d;
    String name;
    MyThread(Display d, String name) {
        this.d = d;
        this.name = name;
    }
    public void run() {
        d.wish(name);
    }
}
class Main {
    public static void main(String[] args) {
        Display d=new Display();
        MyThread t1=new MyThread(d,"dhoni");
        MyThread t2=new MyThread(d,"yuvaraj");
        t1.start();
        t2.start();
    }
}
/*
good morning:dhoni
good morning:dhoni
good morning:dhoni
good morning:dhoni
good morning:dhoni
good morning:yuvaraj
good morning:yuvaraj
good morning:yuvaraj
good morning:yuvaraj
good morning:yuvaraj
*/
```
```java
class Display {
    public void wish(String name) {
        //1 Lakh Lines Of Code
        synchronized(Display.class){
            for (int i = 0; i < 5; i++) {
                System.out.print("good morning:");
                try {
                    Thread.sleep(1000);
                } catch (InterruptedException e) {
                }
                System.out.println(name);
            }
        }
        //1 Lakh Lines Of Code
    }
}
class MyThread extends Thread {
    Display d;
    String name;
    MyThread(Display d, String name) {
        this.d = d;
        this.name = name;
    }
    public void run() {
        d.wish(name);
    }
}
class Main {
    public static void main(String[] args) {
        Display d=new Display();
        MyThread t1=new MyThread(d,"dhoni");
        MyThread t2=new MyThread(d,"yuvaraj");
        t1.start();
        t2.start();
    }
}
/*
good morning:dhoni
good morning:dhoni
good morning:dhoni
good morning:dhoni
good morning:dhoni
good morning:yuvaraj
good morning:yuvaraj
good morning:yuvaraj
good morning:yuvaraj
good morning:yuvaraj
*/
```
* Lock concept applicable for Object types and Class types but not for primitives. Hence, we can not pass primitive type as argument to synchronized block. Otherwise we will get compile time error saying Unexpected type.
```java
public class Main {
    public void wish(String name){
        int x = 10;
        synchronized(x){}
    }
    /*
    error: unexpected type
          synchronized(x){}
          ^
    required: reference
    found:    int
    */
}
```
Questions
1. What is synchronized keyword and where it can apply?
2. Explain advantage of synchronized keyword.
3. Explain disadvantage of synchronized keyword.
4. What is Race condition?
    A. If multiple threads are operating simultaneously on same java Object then there may be a chance of data inconsistency problem. this is called race condition. We can overcome this problem by using synchronized keyword.
5. What is object lock and when it is required?
6. What is class level lock and when it is required?
7. What is the difference between object level lock and class level lock?
8. While a Thread executing a synchronized method on the given object is the remaining Threads are allowed to execute any other synchronized methods simultaneously on the same object?
    A. No
9. What is synchronized block?
10. How to declare synchronized block to get lock of current object?
11. How to declare synchronized block to get class level lock?
12. What is the advantage of synchronized block over synchronized method?
13. Is a Thread can acquire multiple locks simultaneously?
    A. Yes, up course from different objects.
```java
class X{
    public synchronized void m1(){  //Here thread has lock of X Object
        Y y = new Y();
        synchronized(y){    ////Here thread has lock of X anf Y Objects
            Z z = new Z();
            synchronized(z){    //Here thread has lock of X, Y and Z Objects
                //...
            }
        }
    }
}
class Main{
    public static void main(String[] args){
        X x = new X();
        x.m1();
    }
}
```
14.  What is synchronized statement?
A. The statements which present inside synchronized method and synchronized block are called synchronized statements. [Interview people created terminology].

# Inter Thread Communication (wait(),notify(), notifyAll())
* Two Threads can communicate with each other by using wait(), notify() and notifyAll() methods.
* The Thread which is required updation it has to call wait() method on the required object then immediately the Thread will entered into waiting state. The Thread which is performing updation of object, it is responsible to give notification by calling notify() method. After getting notification the waiting Thread will get those updations.
* wait(), notify() and notifyAll() methods are available in Object class but not in Thread class because Thread can call these methods on any common object.
* To call wait(), notify() and notifyAll() methods compulsory the current Thread should be owner of that object i.e., current Thread should has lock of that object i.e., current Thread should be in synchronized area.
* Hence we can call wait(), notify() and notifyAll() methods only from synchronized area otherwise we will get runtime exception saying IllegalMonitorStateException.
* Once a Thread calls wait() method on the given object 1st it releases the lock of that particular object immediately and entered into waiting state.
* Once a Thread calls notify() (or) notifyAll() methods it releases the lock of that object but may not immediately.
* Except these (wait(),notify(),notifyAll()) methods there is no other place(method) where the lock release will be happen.

|Method|Is Thread Releases Lock|
|---|---|
|yield()|No|
|join()|No|
|sleep()|No|
|wait()|Yes|
|notify()|Yes|
|notifyAll()|Yes|

Q. Which of the following are valid?
1. Once a Thread calls wait() on any Object immediately it will entered into waiting state without releasing the lock.
NO
2. Once a Thread calls wait() on any Object it releases the lock of that Object but may not immediately.
NO
3. Once a Thread calls wait() on any Object it immediately releases all locks whatever it has and entered into waiting state.
NO
4. Once a Thread calls wait() on any Object it immediately releases the lock of that perticular Object and entered into waiting state.
YES
5. Once a Thread calls notify() on any Object it immediately releases the lock of that particular Object.
NO
6. Once a Thread calls notify() on any Object it releases the lock of that Object but may not immediately.
YES

Methods
```java
public final void wait() throws InterruptedException
public final native void wait(long ms) throws InterruptedException
public final void wait(long ms,int ns) throws InterruptedException
public final native void notify()
public final native void notifyAll()
```
Note: Every wait() throws InterruptedException which is checked exception. Hence, whenever we are using wait() compulsory we should handle these InterruptedException either by try-catch or throws keyword. Otherwise we will get compile time error.
![alt text](image-7.png)

```java
class Main {
    public static void main(String[] args) throws InterruptedException {
        ThreadB b = new ThreadB();
        b.start();
        synchronized (b) {
            System.out.println("main Thread calling wait() method");// step-1
            b.wait();
            System.out.println("main Thread got notification call");// step-4
            System.out.println(b.total);
        }
    }
}
class ThreadB extends Thread {
    int total = 0;
    public void run() {
        synchronized (this) {
            System.out.println("child thread starts calcuation");// step-2
            for (int i = 0; i <= 100; i++) {
                total = total + i;
            }
            System.out.println("child thread giving notification call");// step-3
            this.notify();
        }
    }
}
/*
main Thread calling wait() method
child thread starts calcuation
child thread giving notification call
main Thread got notification call
5050
*/
```
```java
class Main {
    public static void main(String[] args) throws InterruptedException {
        ThreadB b = new ThreadB();
        b.start();
        Thread.sleep(10000);
        synchronized (b) {
            System.out.println("main Thread calling wait() method");// step-1
            b.wait(10000);
            System.out.println("main Thread got notification call");// step-4
            System.out.println(b.total);
        }
    }
}
class ThreadB extends Thread {
    int total = 0;
    public void run() {
        synchronized (this) {
            System.out.println("child thread starts calcuation");// step-2
            for (int i = 0; i <= 100; i++) {
                total = total + i;
            }
            System.out.println("child thread giving notification call");// step-3
            this.notify();
        }
    }
}
/*
child thread starts calcuation
child thread giving notification call
main Thread calling wait() method
main Thread got notification call
5050
*/
```

## Producer Consumer Problem
* Producer(producer Thread) will produce the items to the queue and consumer(consumer thread) will consume the items from the queue. If the queue is empty then consumer has to call wait() method on the queue object then it will entered into waiting state.
* After producing the items producer Thread call notify() method on the queue to give notification so that consumer Thread will get that notification and consume items.
![alt text](image-8.png)
```java
class ProducerThread{
    produce(){
        synchronized(q){
            //Produce items to the Queue.
            q.notify();
        }
    }
}
class ConsumerThread{
    consume(){
        synchronized(q)
        if(q is empty){
            q.wait();
        }
        else{
            //consume items
        }
    }
}
```

## Difference Between Notify() And NotifyAll()
* We can use notify() method to give notification for only one waiting Thread. If multiple Threads are waiting then only one Thread will get the chance and remaining Threads has to wait for further notification. But which Thread will be notify(inform) we can't expect exactly it depends on JVM.
* We can use notifyAll() to give the notification for all waiting Threads of a particular Object. Even though multiple Threads notify() but execution will be performed one by one because Threads require lock and only one lock is available.

Note: On which object we are calling wait() method, Thread require lock of that particular object. For example, if we are calling wait() on s1 then we have to get lock of s1 but not lock of s2.
```java
import java.util.Stack;
class Main{
    public static void main(String[] args) throws InterruptedException {
        Stack s1 = new Stack();
        Stack s2 = new Stack();
        synchronized(s1){
            s2.wait();
        }
        //Exception in thread "main" java.lang.IllegalMonitorStateException: current thread is not owner
    }
}
```
```java
import java.util.Stack;
class Main{
    public static void main(String[] args) throws InterruptedException {
        Stack s1 = new Stack<>();
        synchronized(s1){
            s1.wait();
        }
        //valid
    }
}
```

# Dead Lock
* If 2 Threads are waiting for each other forever(without end) such type of situation(infinite waiting) is called dead lock.
* Synchronized keyword is the only reason for deadlock situation hence whenever we are using synchronized keyword we have to take special care.
* There are no resolution techniques for dead lock but several prevention(avoidance) techniques are possible.

```java
class A {
    public synchronized void d1(B b) {
        System.out.println("Thread1 starts execution of d1() method");
        try {
            Thread.sleep(2000);
        } catch (InterruptedException e) {
        }
        System.out.println("Thread1 trying to call b.last()");
        b.last();
    }

    public synchronized void last() {
        System.out.println("inside A, this is last()method");
    }
}

class B {
    public synchronized void d2(A a) {
        System.out.println("Thread2 starts execution of d2() method");
        try {
            Thread.sleep(2000);
        } catch (InterruptedException e) {
        }
        System.out.println("Thread2 trying to call a.last()");
        a.last();
    }

    public synchronized void last() {
        System.out.println("inside B, this is last() method");
    }
}

class Main extends Thread{
    A a = new A();
    B b = new B();
    public void m1(){
        this.start();   //Executed by Main Thread
        a.d1(b);
    }
    public void run(){
        b.d2(a);
    }
    public static void main(String[] args) {
        Main m = new Main();
        m.m1();
    }
}
/*
Thread1 starts execution of d1() method
Thread2 starts execution of d2() method
Thread2 trying to call a.last()
Thread1 trying to call b.last()
//here cursor always waiting.
*/
```
Note : In the above program if we remove atleast one syncronized keywoed then the program won't enter into DeadLock.Hence syncronized keyword in the only reason for DeadLock. Due to this while using syncronized keyword we have to handle carefully.

## Deadlock vs Starvation
* Long waiting of a Thread where waiting never ends is called deadlock.
* Long waiting of a Thread where waiting ends at certain point is called starvation.
* Ex: Low priority Thread has to wait until completing all high priority Threads. It may be long waiting but ends at certain point, which is nothing but starvation.

# Daemon Threads
* The Threads which are executing in the background are called daemon Threads.
* Ex: Garbage Collector, Signal Dispatcher, Attach Listener, etc.
* The main objective of daemon Threads is to provide support for non-daemon Threads like main Thread.
* For example, if main Thread runs with low memory then JVM runs Garbage Collector to destroy useless objects so that number of bytes of free memory will be improved. With this free memory, main() Thread can continue its execution.
* Usually, daemon Threads having low priority but based on our requirement, daemon Threads can run with high priority also.
* We can check daemon nature of a Thread by using isDaemon() of Thread class.
```java
public boolean isDaemon()
```
* We can change daemon nature of a Thread by using setDaemon () method.
```java
public final void setDaemon(boolean b);
```
* But we can change daemon nature before starting Thread only. That is after starting the Thread if we are trying to change the daemon nature we will get Runtime Exception saying IllegalThreadStateException.
* Default Nature: Main Thread is always non daemon and for all remaining Threads, daemon nature will be inherited from parent to child i.e., if the parent Thread is daemon then automatically child Thread is also daemon and if parent Thread is non-daemon then automatically child Thread is also non daemon.

Note: It is impossible to change daemon nature of main Thread. Because, it is already started by JVM at beginning.
```java
class MyThread extends Thread {
}
class Main {
    public static void main(String[] args) {
        System.out.println(Thread.currentThread().isDaemon());
        //Thread.currentThread().setDaemon(true);
        //Exception in thread "main" java.lang.IllegalThreadStateException
        MyThread t = new MyThread();
        System.out.println(t.isDaemon());
        t.setDaemon(true);
        System.out.println(t.isDaemon());
    }
    /*
    false
    false
    true
    */
}
```
* Whenever the last non daemon Thread terminates automatically all daemon Threads will be terminated irrespective of their position.
```java
class MyThread extends Thread {
    public void run() {
        for (int i = 0; i < 5; i++) {
            System.out.println("lazy thread");
            try {
                Thread.sleep(2000);
            } catch (InterruptedException e) {
            }
        }
    }
}
class Main {
    public static void main(String[] args) {
        MyThread t = new MyThread();
        t.setDaemon(true); // -->1
        t.start();
        System.out.println("end of main Thread");
    }
}
/*
end of main Thread
*/
/*
end of main Thread
lazy thread
*/
/*
lazy thread
end of main Thread
*/
```
* If we comment line 1 then both main & child Threads are non-Daemon, and hence both threads will be executed until their completion.
* If we are not comment line 1 then main thread is non-Daemon and child thread is Daemon. Hence whenever main Thread terminates automatically child thread will be terminated.

## GreenThread
* Java multiThreading concept is implementing by using the following 2 methods:
    1. GreenThread Model
    2. Native OS Model
### GreenThread Model
* The threads which are managed completely by JVM without taking support for underlying OS, such type of threads are called Green Threads. 
* Very few OS like Sun Solaries provide support for GreenThread Model. Anyway GreenThread Model is deprecated and not recommended to use.
### Native OS Model
* The Threads which are managed with the help of underlying OS are called Native Threads.
* All Windows based OS provide support for Native OS Model.

## How to Stop A Thread?
* We can call stop() method to stop a Thread in the middle then it will be entered into dead state immediately.
```java
public final void stop();
```
* stop() method has been deprecated and hence not recommended to use.

* A Thread can suspend another Thread by using suspend() method then immediately that Thread will be entered into suspended state.
* A Thread can resume a suspended Thread by using resume() method then suspended Thread will continue its execution.
    1. public final void suspend();
    2. public final void resume();
* Both methods are deprecated and not recommended to use.

![alt text](image-9.png)