# ThreadGroup
* Based on the Functionality we can Group Threads into a Single Unit which is Nothing but ThreadGroup i.e. ThreadGroup Represents a Set of Threads.
* In Addition a ThreadGroup can Also contains other SubThreadGroups.
![alt text](image.png)

* ThreadGroup provides a Convenient Way to Perform Common Operation for all Threads belongs to a Particular Group.
* ThreadGroup Class Present in "java.lang Package" and it is the Direct Child Class of Object.
* In Java Every Thread belongs to Some Group.
* main Thread belongs main Group.
* Every ThreadGroup in java is child group of System group either directly or indirectly. Hence, system group acts as root for all Thread groups in java.
* System ThreadGroup contains System Level Threads like ReferenceHandler, SignalDispatcher, Finalizer, AttachListener, etc.
![alt text](image-1.png)
```java
class Main{
    public static void main(String[] args) {
        System.out.println(Thread.currentThread().getThreadGroup().getName());
        System.out.println(Thread.currentThread().getThreadGroup().getParent().getName());
        /*
        Thread.currentThread() - main Thread
        getThreadGroup() - main ThreadGroup
        getParent() - System ThreadGroup
        getName() - System
        */
    }
    /*
    main
    system
    */
}
```
* ThreadGroup is a java class present in java.lang package and it is direct child class of Object.
## Constructors
```java
ThreadGroup g = new ThreadGroup(String gname);
```
* Creates a new ThreadGroup with the specified group name.
* The parent of this new group is the ThreadGroup of currently executing Thread.
```java
class Main{
    public static void main(String[] args) {
        ThreadGroup g = new ThreadGroup("First Group");
        System.out.println(g.getParent().getName());    //main
    }
}
```
```java
ThreadGroup g = new ThreadGroup(ThreadGroup pd, String gname);
```
* Creates new ThreadGroup with the specified group name.
* The parent of this new ThreadGroup is the specified GroupName.
```java
class Main{
    public static void main(String[] args) {
        ThreadGroup g1 = new ThreadGroup("Parent Group");
        System.out.println(g1.getParent().getName());
        ThreadGroup g2 = new ThreadGroup(g1, "Child Group");
        System.out.println(g2.getParent().getName());
    }
    /*
    main
    Parent Group
    */
}
```
![alt text](image-2.png)

## Important Methods of ThreadGroup Class
* String getName();Returns Name of the ThreadGroup.
* int getMaxPriority();Returns the Maximum Priority of ThreadGroup.
* void setMaxPriority(int p);
    * To set Maximum Priority of ThreadGroup.
    * The default Maximum Priority is 10.
    * Threads in the ThreadGroup that already have higher priority won't be effected, but for newly added threads this maxPriority() is applicable.
```java
class Main {
    public static void main(String[] args) {
        ThreadGroup g1 = new ThreadGroup("tg");
        Thread t1 = new Thread(g1, "Thread 1");
        Thread t2 = new Thread(g1, "Thread 2");
        g1.setMaxPriority(3);
        Thread t3 = new Thread(g1, "Thread 3");
        System.out.println(t1.getPriority());
        System.out.println(t2.getPriority());
        System.out.println(t3.getPriority());
    }
    /*
    5
    5
    3
    */
}
```
* ThreadGroup getParent(): Returns Parent Group of current ThreadGroup.
* void list(): It prints information about ThreadGroup to the console.
* int activeCount(): Returns number of active Threads present in the ThreadGroup.
* int activeGroupCount(): It returns number of active ThreadGroups present in the current ThreadGroup.
* int enumerate(Thread[] t): To copy all active Threads of this group into provided Thread Array. In this Case SubThreadGroup Threads also will be Considered.
* int enumerate(ThreadGroup[] g): To copy all active SubThreadGroups into ThreadGroupArray.
* boolean isDaemon(): To check whether the ThreadGroup is daemon or not.
* void setDaemon(boolean b): To change the Daemon nature of Group.
* void interrupt(): To interrupt all Threads present in the ThreadGroup.
* void destroy(): To destroy ThreadGroup and its SubThreadGroups.
```java
class MyThread extends Thread {
    MyThread(ThreadGroup g, String name) {
        super(g, name);
    }
    public void run() {
        System.out.println("Child Thread");
        try {
            Thread.sleep(2000);
        } catch (InterruptedException e) {
        }
    }
}
class ThreadGroupDemo {
    public static void main(String[] args) throws InterruptedException {
        ThreadGroup pg = new ThreadGroup("Parent Group");
        ThreadGroup cg = new ThreadGroup(pg, "Child Group");
        MyThread t1 = new MyThread(pg, "Child Thread 1");
        MyThread t2 = new MyThread(pg, "Child Thread 2");
        t1.start();
        t2.start();
        System.out.println(pg.activeCount());
        System.out.println(pg.activeGroupCount());
        pg.list();
        Thread.sleep(5000);
        System.out.println(pg.activeCount());
        pg.list();
    }
    /*
    2
    Child Thread
    Child Thread
    1
    java.lang.ThreadGroup[name=Parent Group,maxpri=10]
        Thread[#26,Child Thread 1,5,Parent Group]
        Thread[#27,Child Thread 2,5,Parent Group]
        java.lang.ThreadGroup[name=Child Group,maxpri=10]
    0
    1
    java.lang.ThreadGroup[name=Parent Group,maxpri=10]
        java.lang.ThreadGroup[name=Child Group,maxpri=10]
    */
}
```
## Write a Program to Display All Active Thread Names belongs to System Group and its Child Groups
```java
class Main {
    public static void main(String[] args) {
        ThreadGroup system = Thread.currentThread().getThreadGroup().getParent();
        Thread[] t = new Thread[system.activeCount()];
        system.enumerate(t);
        for (Thread t1 : t) {
            System.out.println(t1.getName() + "->" + t1.isDaemon());
        }
    }
    /*
    main->false
    Reference Handler->true
    Finalizer->true
    Signal Dispatcher->true
    Attach Listener->true
    Notification Thread->true
    Common-Cleaner->true
    */
}
```
# java.util.concurrent package
## Problems with Traditional synchronized Keyword
* We are not having any flexibility to try for a Lock without waiting.
* There is no way to specify maximum waiting time for a Thread to get lock so that Thread will wait until getting the lock which may creates performance problems which may cause deadlocks.
* If a Thread releases lock then which waiting Thread will get that lock we are not having any control on this.
* There is no API to list out all waiting Threads for a lock.
* The synchronized keyword compulsory we have to use either at method level or within the method and it is not possible to use across multiple methods.
* To overcome above problems SUN people introduced java.util.concurrent.locks package in 1.5 version.
* It also provides several enhancements to the programmer to provide more control on concurrency.
## Lock (Interface)
* Lock object is similar to implicit lock acquired by a Thread to execute synchronized method or synchronized block.
* Lock implementations provide more extensive operations than traditional implicit locks.
### Important Methods Of Lock Interface
1. void lock();
* We can use this method to acquire a lock.
* If lock is already available then immediately current Thread will get that lock. If lock is not already available then it will wait until getting the lock.
* It is exactly same behavior of traditional synchronized keyword.
2. boolean tryLock()
* To acquire the lock without waiting.
* If the lock is available then the Thread acquires that lock and returns true. If the lock is not available then this method returns false and can continue its execution without waiting.
* In this case, Thread never be entered into waiting state.
```java
if(l.tryLock()){
    //Perform Safe Operations
}
else{
    //Perform Alternative Operations
}
```
3. boolean tryLock(long time, TimeUnit unit)
* If lock is available then the Thread will get the lock and continue its execution.
* if the lock is not available then the Thread will wait until specified amount of time. Still if the lock is not available then Thread can continue its execution.
#### TimeUnit
* TimeUnit is an enum present in java.util.concurrent package.
```java
enum TimeUnit{
    NANOSECONDS;
    MICROSECONDS;
    MILLISECONDS;
    SECONDS;
    MINUTES;
    HOURS;
    DAYS;
}
```
```java
if(l.tryLock(1000, TimeUnit.MILLISECONDS)){}
```
4. void lockInterruptibly()
* Acquires the lock if it is available and return immediately.
* If the lock is not available then it will wait.
* While waiting, if the Thread is interrupted then Thread won't get the lock.
5. void unlock()
* To releases the lock.
* To call this method compulsory current Thread should be owner of the lock. Otherwise, we will get runtime exception saying IllegalMonitorStateException.

## Reentrant Lock (Class)
* ReentrantLock is a implementation class of Lock Interface and it is a direct child class of object.
* Reentrant means Thread can acquire same lock multiple times without any issues. Internally reentrant lock increments Thread personal count whenever we call l.lock() and decrements count value whenever Thread calls l.unlock(). And lock will be released when count reaches 0.
```java
ReentrantLock l = new ReentrantLock(); //Creates an instance of ReentrantLock.
```
```java
ReentrantLock l = new ReentrantLock(boolean fairness); //Creates ReentrantLock with given fairness policy. If fairness is true then longest waiting thread can acquire the lock if it is available i.e. it follows First Come First Serve policy. If fairness is false, then which waiting Thread will get the chance we can’t expect. Default fairness value is false.
```
Q1. Which of the following declaration are equal?  
1. ReentrantLock l = new ReentrantLock();  √
2. ReentrantLock l = new ReentrantLock(true);  
3. ReentrantLock l = new ReentrantLock(false);  √
4. All the above.

## Important Methods of Reentrant Lock
* void lock();
* booleantryLock();
* booleantryLock(long l, TimeUnit t);
* void lockInterruptedly();
* void unlock();
    * To Release the Lock.
    * If the Current Thread is Not Owner of the Lock then we will get Runtime Exception Saying IllegalMonitorStateException.
* int getHoldCount(); Returns number of Holds on this Lock by Current Thread.
* boolean isHeldByCurrentThread(); Returns true if and Only if Lock is Hold by Current Thread.
* int getQueueLength(); Returns the Number of Threads waiting for the Lock.
* Collection getQueuedThreads(); Returns a Collection containing Thread Objects which are waiting to get the Lock.
* boolean hasQueuedThreads(); Returns true if any Thread waiting to get the Lock.
* boolean isLocked(); Returns true if the Lock acquired by some Thread.
* boolean isFair(); Returns true if the Lock’s Fairness Set to true.
* Thread getOwner(); Returns the Thread which acquires the Lock.
```java
import java.util.concurrent.locks.ReentrantLock;
class Main {
    public static void main(String[] args) {
        ReentrantLock l = new ReentrantLock();
        l.lock();
        l.lock();
        System.out.println(l.isLocked());
        System.out.println(l.isHeldByCurrentThread());
        System.out.println(l.getQueueLength());
        l.unlock();
        System.out.println(l.getHoldCount());
        System.out.println(l.isLocked());
        l.unlock();
        System.out.println(l.isLocked());
        System.out.println(l.isFair());
    }
    /*
    true
    true
    0
    1
    true
    false
    false
    */
}
```

```java
import java.util.concurrent.locks.ReentrantLock;
class Display {
    ReentrantLock l = new ReentrantLock(true);
    public void wish(String name) {
        l.lock(); // ->1
        for (int i = 0; i < 5; i++) {
            System.out.print("Good Morning: ");
            try {
                Thread.sleep(1000);
            } catch (InterruptedException e) {
            }
            System.out.println(name);
        }
        l.unlock();// ->2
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
        Display d = new Display();
        MyThread t1 = new MyThread(d, "Vasudev");
        MyThread t2 = new MyThread(d, "Rudra");
        MyThread t3 = new MyThread(d, "VYR");
        t1.start();
        t2.start();
        t3.start();
    }
}
/*
Good Morning: Vasudev
Good Morning: Vasudev
Good Morning: Vasudev
Good Morning: Vasudev
Good Morning: Vasudev
Good Morning: Rudra
Good Morning: Rudra
Good Morning: Rudra
Good Morning: Rudra
Good Morning: Rudra
Good Morning: VYR
Good Morning: VYR
Good Morning: VYR
Good Morning: VYR
Good Morning: VYR
*/
```
* If we comment line1 and line2 then the Threads will be executed simultaneously and we will get irregular output.
* If we are not commenting line1 and line2 then the Threads will be executed one by one and we will get regular output.

## Demo Program To Demonstrate tryLock()
```java
import java.util.concurrent.locks.ReentrantLock;
class MyThread extends Thread {
    static ReentrantLock l = new ReentrantLock();
    MyThread(String name) {
        super(name);
    }
    public void run() {
        if (l.tryLock()) {
            System.out.println(Thread.currentThread().getName() + " Got Lock and Performing Safe Operations");
            try {
                Thread.sleep(2000);
            } catch (InterruptedException e) {
            }
            l.unlock();
        } else {
            System.out.println(Thread.currentThread().getName()
                    + " Unable To Get Lock and Hence Performing Alternative Operations");
        }
    }

}
class ReentrantLockDemo {
    public static void main(String args[]) {
        MyThread t1 = new MyThread("First Thread");
        MyThread t2 = new MyThread("Second Thread");
        t1.start();
        t2.start();
    }
}
/*
Second Thread Unable To Get Lock and Hence Performing Alternative Operations
First Thread Got Lock and Performing Safe Operations
*/
```

## Demo Program To Demonstrate tryLock() with Time Period
```java
import java.util.concurrent.TimeUnit;
import java.util.concurrent.locks.ReentrantLock;
class MyThread extends Thread {
    static ReentrantLock l = new ReentrantLock();
    MyThread(String name) {
        super(name);
    }
    public void run() {
        do {
            try {
                if (l.tryLock(1000, TimeUnit.MILLISECONDS)) {
                    System.out.println(Thread.currentThread().getName() + "------- Got Lock");
                    Thread.sleep(5000);
                    l.unlock();
                    System.out.println(Thread.currentThread().getName() + "------- Releases Lock");
                    break;
                }
                else {
                    System.out.println(
                            Thread.currentThread().getName() + "------- Unable To Get Lock And Will Try Again");
                }
            }
            catch (InterruptedException e) {}
        } while (true);
    }
}
class Main {
    public static void main(String args[]) {
        MyThread t1 = new MyThread("First Thread");
        MyThread t2 = new MyThread("Second Thread");
        t1.start();
        t2.start();

    }
}
/*
First Thread------- Got Lock
Second Thread------- Unable To Get Lock And Will Try Again
Second Thread------- Unable To Get Lock And Will Try Again
Second Thread------- Unable To Get Lock And Will Try Again
Second Thread------- Unable To Get Lock And Will Try Again
Second Thread------- Unable To Get Lock And Will Try Again
First Thread------- Releases Lock
Second Thread------- Got Lock
Second Thread------- Releases Lock
*/
```
# Thread Pools (Executor Framework)
* Creating a new Thread for every job may create performance and memory problems.
* To overcome this we should go for Thread Pool.
* Thread Pool is a pool of already created Threads ready to do our job.
* Java 1.5 version introduces Thread Pool Framework to implement Thread Pools.
* ThreadPool framework also known as Executor Framework.
* We can create a Thread Pool as follows
```java
ExecutorService service = Executors.newFixedThreadPool(3);
```
* We can submit a Runnable job by using submit().
```java
service.submit(job);
```
* We can shutdown ExecutorService by using shutdown().
```java
service.shutdown();
```
```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
class PrintJob implements Runnable {
    String name;
    PrintJob(String name) {
        this.name = name;
    }
    public void run() {
        System.out.println(name + "....Job Started By Thread:" + Thread.currentThread().getName());
        try {
            Thread.sleep(10000);
        } catch (InterruptedException e) {
        }
        System.out.println(name + "....Job Completed By Thread:" + Thread.currentThread().getName());
    }
}
class ExecutorDemo {
    public static void main(String[] args) {
        PrintJob[] jobs = {
                new PrintJob("Durga"),
                new PrintJob("Ravi"),
                new PrintJob("Nagendra"),
                new PrintJob("Pavan"),
                new PrintJob("Bhaskar"),
                new PrintJob("Varma")
        };
        ExecutorService service = Executors.newFixedThreadPool(3);
        for (PrintJob job : jobs) {
            service.submit(job);
        }
        service.shutdown();
    }
}
/*
Durga....Job Started By Thread:pool-1-thread-1
Ravi....Job Started By Thread:pool-1-thread-2
Nagendra....Job Started By Thread:pool-1-thread-3
Durga....Job Completed By Thread:pool-1-thread-1
Ravi....Job Completed By Thread:pool-1-thread-2
Nagendra....Job Completed By Thread:pool-1-thread-3
Pavan....Job Started By Thread:pool-1-thread-2
Bhaskar....Job Started By Thread:pool-1-thread-1
Varma....Job Started By Thread:pool-1-thread-3
Bhaskar....Job Completed By Thread:pool-1-thread-1
Pavan....Job Completed By Thread:pool-1-thread-2
Varma....Job Completed By Thread:pool-1-thread-3
*/
```
* In the above program 3 Threads are responsible to execute 6 jobs. So that a single Thread can be reused for multiple jobs.
Note: Usually we can use ThreadPool concept to implement Servers (Web Servers And Application Servers).

## Callable and Future
* In the case of Runnable job, Thread won’t return anything.
* If a Thread is required to return some result after execution then we should go for Callable.
* Callable Interface contains only one method call().
```java
public Object call() throws Exception.
```
* If we submit a Callable Object to executor then after completing the job, Thread returns Object of the type Future i.e., Future Object can be used to retrieve the result from callable job.
```java
import java.util.concurrent.Callable;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

class MyCallable implements Callable {
    int num;

    MyCallable(int num) {
        this.num = num;
    }

    public Object call() throws Exception {
        System.out.println(Thread.currentThread().getName()+" is responsible to find sum of first "+num+" numbers");;
        int sum = 0;
        for (int i = 0; i <= num; i++) {
            sum = sum + i;
        }
        return sum;
    }
}

class Main {
    public static void main(String[] args) throws Exception {
        MyCallable[] jobs = {
                new MyCallable(10),
                new MyCallable(20),
                new MyCallable(30),
                new MyCallable(40),
                new MyCallable(50),
                new MyCallable(60)
        };
        ExecutorService service = Executors.newFixedThreadPool(3);
        for(MyCallable job:jobs){
            Future f = service.submit(job);
            System.out.println(f.get());
        }
        service.shutdown();
    }
    /*
    pool-1-thread-1 is responsible to find sum of first 10 numbers
    55
    pool-1-thread-2 is responsible to find sum of first 20 numbers
    210
    pool-1-thread-3 is responsible to find sum of first 30 numbers
    465
    pool-1-thread-1 is responsible to find sum of first 40 numbers
    820
    pool-1-thread-2 is responsible to find sum of first 50 numbers
    1275
    pool-1-thread-3 is responsible to find sum of first 60 numbers
    1830
    */
}
```
## Differences between Runnable and Callable

|Runnable|Callable|
|----|----|
|If a Thread is not required to return anything after completing job then we should go for Runnable.|If a Thread required to return something after completing job, then we should go for Callable.|
|Runnable interface contains only one method run()|Callable interface contains only one method call()|
|Runnable job not required to return anything hence return type of run method is void|Callable job is required to return something hence return type of call method is Object|
|Within the run method if there’s is any chance of raising checked exception compulsory we should handle by using try catch. Because we can’t use throws keyword for run() method.|Inside call() method if there is any chance of raising checked exception we are not required to handle by using try catch because call() method already throws Exception|
|Runnable is present in java.lang package|Callable is present in java.util.concurrent package|
|Introduced in 1.0 version|Introduced in 1.5 version|

# Thread Local
* ThreadLocal class provides Thread Local variables. ThreadLocal class maintains values per Thread basis.
* Each ThreadLocal object maintains a separate value like userId, TransactionId etc. For each Thread that access that ThreadLocal Object.
* Thread can access its local value and manipulate or even can remove its value. In every part of the code which is executed by the Thread we can access its local variable.

Example:
* Consider Servlet which invokes some business methods.
* We have a requirement to generate unique TransactionId for each and every request and we have to pass this TransactionId to business methods.
* For this requirement we can use ThreadLocal to maintain a separate TransactionId for every request i.e. for every Thread.

Note: ThreadLocal class introduced in 1.2 version and enhanced in 1.5 version.
* ThreadLocal can be associated with Thread Scope. Total code which is executed by Thread has access to the corresponding Thread Local variables. Thread can access its own local variable and can’t access other Threads local variables.
* Once Thread entered in Dead State all its local variables are by default eligible for Garbage Collection.
* Constructor:
```java
ThreadLocal tl = new ThreadLocal() //creates ThreadLocal variable.
```
## Methods:
* Object get(): Returns the value of Thread local variable associated with current Thread.
* Object initialValue(): returns initial value of Thread Local variable associated with current Thread. Default implementation of this method returns null, to customize our own initial value we have to override this method.
* void set(Object newValue): to set a new value
* void remove(): to remove the value of Thread Local variable associated with current Thread. It is newly added method in 1.5v. After removal if we are trying to access it will be reinitialised once again by invoking its initial value method.
```java
class Main {
    public static void main(String[] args) {
        ThreadLocal tl = new ThreadLocal();
        System.out.println(tl.get());
        tl.set("Durga");
        System.out.println(tl.get());
        tl.remove();
        System.out.println(tl.get());
    }
    /*
    null
    Durga
    null
    */
}
```
```java
//Overriding of intialValue()
class Main {
    public static void main(String[] args) {
        ThreadLocal tl = new ThreadLocal() {
            protected Object initialValue() {
                return "abc";
            }
        };
        System.out.println(tl.get());
        tl.set("Durga");
        System.out.println(tl.get());
        tl.remove();
        System.out.println(tl.get());
    }
    /*
    abc
    Durga
    abc
    */
}
```
```java
//Separate value in ThreadLocal for every Thread
class CutomerThread extends Thread {
    static Integer custId = 0;
    private static ThreadLocal tl = new ThreadLocal() {
        protected Integer initialValue() {
            return ++custId;

        }
    };
    public CutomerThread(String name) {
        super(name);
    }
    public void run() {
        System.out.println(Thread.currentThread().getName() + " Executing with Cutomer Id: " + tl.get());

    }
}
class Main {
    public static void main(String[] args) {
        CutomerThread c1 = new CutomerThread("Customer Thread-1");
        CutomerThread c2 = new CutomerThread("Customer Thread-2");
        CutomerThread c3 = new CutomerThread("Customer Thread-3");
        CutomerThread c4 = new CutomerThread("Customer Thread-4");
        c1.start();
        c2.start();
        c3.start();
        c4.start();
    }
    /*
    Customer Thread-3 Executing with Cutomer Id: 3
    Customer Thread-1 Executing with Cutomer Id: 1
    Customer Thread-4 Executing with Cutomer Id: 2
    Customer Thread-2 Executing with Cutomer Id: 4
    */
}
```
Note: In the above program for every Customer Thread a separate CustomerId will be maintained by ThreadLocal Object.
## ThreadLocal Vs Inheritance
* Parent Threads ThreadLocal variable by default is not available to child Thread. If we want to make Parent Threads ThreadLocal variable value available to child Thread, then we should go for InheritableThreadLocal class.
* By default, Child Thread’s value is exactly same as Parent Threads value, but we can provide customized for Child Thread by overriding childValue() method.
* Constructor: 
```java
InheritableThreadLocal itl = new InheritableThreadLocal();
```
* Methods:
* InheritableThreadLocal is the child class of ThreadLocal hence all methods present in ThreadLocal by default available to InheritableThreadLocal. In addition to this method it contains only one new method which is
```java
public Object childValue(Object parentValue)
```
```java
class ParentThread extends Thread {
    public static InheritableThreadLocal tl = new InheritableThreadLocal() {
        public Object childValue(Object p) {
            return "CC";
        }
    };
    @Override
    public void run() {
        tl.set("PP");
        System.out.println("Parent Thread Value: " + tl.get());
        ChildThread ct = new ChildThread();
        ct.start();

    }
}
class ChildThread extends Thread {
    public void run() {
        System.out.println("Child Thread Value: " + ParentThread.tl.get());
    }
    class Main {
        public static void main(String[] args) {
            ParentThread pt = new ParentThread();
            pt.start();
        }
    }
}
/*
Parent Thread Value: PP
Child Thread Value: CC
*/
```
* In the above program if we replace InheritableThreadLocal with ThreadLocal and if we override childValue method then output will be:  
Parent Thread Value: PP  
Child Thread Value: null
* In the above program if we are maintaining InheritableThreadLocal and if we are not overriding childValue method then the output is:  
Parent Thread Value: PP  
Child Thread Value: PP