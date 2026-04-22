# Garbage Collection

1. Introduction
2. The way to make an object eligible for GC
3. The Ways For Requesting JVM To Run GC
4. Finalization

# Introduction
* In old languages like C++, programmer is responsible to create new Object and to destroy useless objects.
* Usually, programmer taking very much care while creating objects and neglecting destruction of useless objects.
* Because of negligence at certain point for creation of new Object, sufficient memory may not be available(Because total memory filled with useless objects only) and total application will be down with memory problems.
* Hence, OutOfMemoryError is very common problem in old languages like C++.
* But in Java, programmer is responsible only for creation of Objects and programmer is not responsible to destroy useless objects.
* SUN people provided one assistant to destroy useless objects.
* This assistant is always running in the background(Daemon Thread) and destroy useless objects.
* Just because of this assistant, the chance of failing in java program with memory problems is very low.
* This assistant is nothing but Garbage Collector.
* Hence the main objective of Garbage Collector is to destroy useless objects.

# The Way To Make An Object Eligible For GC
* Eventhough programmer is not responsible to destroy useless objects, it is highly recommended to make an Object eligible for GC if it is no longer required.
* An Object is said to be eligible for GC if and only if it does not contain any reference variable.
* The following are various ways to make an Object eligible for GC.
## Nullifying the reference variable
* If an Object is no longer required, then assign null to all its reference variables then that Object automatically eligible for Garbage Collection.
* This approach is nothing but Nullifying the reference variable.
![alt text](image.png)
## Reassign the reference variable
* If an Object is no longer required then reassign its reference variable to some other Object then old object by default eligible for Garbage Collection.
![alt text](image-1.png)
## Objects created inside a method
* The objects which are created inside a method are by default eligible for Garbage Collector once method completes.
```java
class Test {
    public static void main(String args[]) {
        m1();
        //2 Objects(s1, s2) are eligible For GC once m1() execution completed
    }
    public static void m1() {
        Student s1 = new Student();
        Student s2 = new Student();

    }
}
```
```java
class Main {
    public static void main(String args[]) {
        Student s = m1();
        //1 Object(s2) is eligible For GC once m1() execution completed
    }
    public static Student m1() {
        Student s1 = new Student();
        Student s2 = new Student();
        return s1;
    }
}
```
```java
class Main {
    public static void main(String args[]) {
        m1();
        //2 Object(s1, s2) are eligible For GC once m1() execution completed
    }
    public static Student m1() {
        Student s1 = new Student();
        Student s2 = new Student();
        return s1;
    }
}
```
```java
class Main {
    static Student s;
    public static void main(String args[]) {
        m1();
        //1 Object(s1) is eligible For GC once m1() execution completed
    }
    public static Student m1() {
        s = new Student();
        Student s1 = new Student();
    }
}
```
## Island of Isolation
```java
class Main {
    Main i;
    public static void main(String args[]) {
        Main t1 = new Main();
        Main t2 = new Main();
        Main t3 = new Main();
        //No objects eligible for Garbage Collection
        t1.i = t2;
        t2.i = t3;
        t3.i = t1;
        //No objects eligible for Garbage Collection
        t1 = null;
        //No objects eligible for Garbage Collection
        t2 = null;
        //No objects eligible for Garbage Collection
        t3 = null;
        //3 Objects(t1.i, t2.i, t3.i) are eligible For GC
    }
}
```
![alt text](<Screenshot 2026-04-17 172441.png>)

Note:
* If an Object does not contain any reference variable then it is eligible for Garbage Collection always.
* Eventhough Object having references, sometimes it is eligible for Garbage Collection(If all references are internal references). Example is Island of Isolation.

# The Ways For Requesting JVM To Run GC
* Once we made an Object eligible for GC, it may not be destroyed immediately by Garbage Collector.
* Whenever JVM runs GC then only the objects will be destroyed.
* But, when exactly JVM run Garbage Collection, we can not expect.
* It is varied from JVM to JVM.
* Instead of waiting until JVM runs Garbage Collector, we can request JVM to run Garbage Collector programmatically.
* But whether JVM accept our request or not there is no guarantee.
* But most of the times, JVM accept our request.
* The following are 2 ways for requesting JVM to run Garbage Collector.
## By Using System class
* System class contains a static method gc() for this purpose.
```java
System.gc();
```

## By Using Runtime class
* Java application can communicate with JVM by using Runtime Object.
* Runtime class present in java.lang package and it is a singleton class.
* We can create Runtime Object by using Runtime.getRuntime()
```java
Runtime r = Runtime.getRuntime();
```
* Once we got Runtime Object, we can call the following methods on that Object.
```java
totalMemory()
```
* It returns number of bytes of total memory present in the heap(i.e., heap size).
```java
freeMemory()
```
* It returns number of bytes of free memory present in the heap.
```java
gc()
```
* For requesting JVM to run Garbage Collector.
```java
import java.util.Date;
class RuntimeDemo {
    public static void main(String args[]) {
        Runtime r = Runtime.getRuntime();
        System.out.println("total memory of the heap: " + r.totalMemory());
        System.out.println("free memory of the heap: " + r.freeMemory());
        for (int i = 0; i < 10000; i++) {
            Date d = new Date();
            d = null;
        }
        System.out.println("free memory of the heap: " + r.freeMemory());
        r.gc();
        System.out.println("free memory of the heap: " + r.freeMemory());
    }
    /*
    total memory of the heap: 266338304
    free memory of the heap: 263039328
    free memory of the heap: 263039328
    free memory of the heap: 13318568
    */
}
```
Note: gc() present in System class is a static method whereas gc() present in Runtime class is instance method.

Q. Which of the following is valid way for requesting JVM to run Garbage Collector.
```java
System.gc(); //valid
Runtime.gc(); //invalid
(new Runtime).gc(); //invalid
Runtime.getRuntime().gc(); //valid
```
Note:
* It is convenient to use System class gc() when compared with Runtime class gc().
* With respect to performance, it is highly recommended to use Runtime class gc() when compared with System class gc().
* Because, System class gc() internally class Runtime class gc().
```java
class System{
    public static void gc(){
        Runtime.getRuntime().gc();
    }
}
```

# Finalization
* Just before destroy and Object, Garbage Collector calls finalize() to perform cleanup activities.
* Once finalize() completes, automatically Garbage Collector destroys that Object.
* finalize() method present in Object class with the following declaration.
```java
protected void finalize() throws Throwable
```
* We can override finalize() in our class to define our cleanup activities.

Case1:
* Just before destroying an Object, Garbage Collector called finalize() on the Object which is eligible for GC.
* Then the corresponding class finalize() will be executed.
* For example, if String Object is eligible for GC then String class finalize() will be executed but not Test class finalize().
```java
class Main{
    public static void main(String args[]) {
        String s = new String("Rudra");
        s = null;
        System.gc();
        System.out.println("End of main");
    }
    public void finalize() {
        System.out.println("finalize() method called");
    }
    /*
    End of main
    */
}
```
* In the above example, String Object is eligible for GC and hence String class finalize() got executed which has empty implementation and hence the output is "End of main".
* If we replace String Object with Test Object then Test class finalize() will be executed.
```java
class Main{
    public static void main(String args[]) {
        Main s = new Main();
        s = null;
        System.gc();
        System.out.println("End of main");
    }
    public void finalize() {
        System.out.println("finalize() method called");
    }
    /*
    End of main
    finalize() method called
    */
    /*
    finalize() method called
    End of main
    */
}
```

Case2:
* Based on our requirement, we can call finalize() explicitly then it will be executed just like a normal method call and Object won't be destroyed.
```java
class Main {
    public static void main(String args[]) {
        Main m = new Main();
        m.finalize();
        m.finalize();
        m = null;
        System.gc();
        System.out.println("End of main");
    }
    public void finalize() {
        System.out.println("finalize() method called");
    }
    /*
    finalize() method called
    finalize() method called
    End of main
    finalize() method called
    */
}
```
* In the above program, finalize() executed 3 times.
* In that 2 times explicitly by the programmer and 1 time by the Garbage Collector.

Note:
* If we are calling finalize() explicitly then it will be executed like a normal method call and Object won't be destroyed.
* If Garbage Collector called finalize() method then Object will be destroyed.
* init(), service() and destroy() are considered as lifecycle methods of Servlet.
* Just before destroying Servlet Object, webcontainer calls destroy() to perform cleanup activities.
* But, based on our requirement we can call destroy() from init() and service(), then destroy() will be executed just like a normal method call and Servlet Object won't be destroyed.

Case3:
* If programmer calls finalize() and while executing the finalize(), if an exception raised which is uncaught then the program will be terminated abnormally by raising that exception.
* If Garbage collector calls finalize() and while executing finalize(), if an exception raised which is uncaught then JVM ignores that Exception & rest of the program will be executed normally.
```java
class Main{
    public static void main(String[] args) {
        Main m = new Main();
        m.finalize();   //Stmt1
        m = null;
        System.gc();
        System.out.println("End Of Main");
    }
    public void finalize(){
        System.out.println("finalize() called");
        System.out.println(10/0);
    }
    //Exception in thread "main" java.lang.ArithmeticException: / by zero
}
```
* If we are not commenting Stmt1 then programmer calls finalize() and while executing that finalize() ArithmeticException raised which is uncaught.
* Hence the program will be terminated abnormally by raising that Exception.
* If we are commenting Stmt1 then GarbageCollector calls finalize() & while executing that finalize() an Exception raised which is uncaught and hence JVM ignores that Exception and rest of the program will be continued normally.
```java
class Main{
    public static void main(String[] args) {
        Main m = new Main();
        // m.finalize();   //Stmt1
        m = null;
        System.gc();
        System.out.println("End Of Main");
    }
    public void finalize(){
        System.out.println("finalize() called");
        System.out.println(10/0);
    }
    /*
    End Of Main
    finalize() called
    */
    /*
    finalize() called
    End Of Main
    */
}
```
Q.Which of the following is valid?
1. JVM ignores every Exception which is raised while executing finalize().   //invalid
2. JVM ignores only uncaught exceptions which are raised while executing finalize()  //valid

* Even though Object eligible for GC multiple times, but Garbage Collector calls finalize() only once.
```java
class FinalizeDemo {
    static FinalizeDemo s;
    public static void main(String args[]) throws Exception {
        FinalizeDemo f = new FinalizeDemo();
        System.out.println(f.hashCode());
        f = null;
        System.gc();
        Thread.sleep(5000);
        System.out.println(s.hashCode());
        s = null;
        System.gc();
        Thread.sleep(5000);
        System.out.println("end of main method");
    }
    public void finalize() {
        System.out.println("finalize method called");
        s = this;
    }
    /*
    622488023
    finalize method called
    622488023
    end of main method
    */
}
```
* In the above program, even though Object eligible for GC 2 times, but Garbage Collector calls finalize() only once.

Case4:
* We can not expect exact behavior of Garbage Collector, it is varied from JVM to JVM.
* Hence for the following questions, we can not provide exact answers.
    1. When exacty JVM runs Garbage Collector?
    2. In which order Garbage Collector identifies eligible objects.
    3. In which order Garbage Collector destroys eligible objects.
    4. Whether Garbage Collector destroys all eligible objects or not.
    5. What is algorithm followed by Garbage Collector, etc.

Note:
* Whenever program runs with low memory, then JVM runs Garbage Collector, but we can not expect exactly at what time.
* Most of the Garbage Collector follows standard algorithm Mark & Sweep.
* But, it does not mean every Garbage Collector follow same algorithm.
```java
class FinalizeDemo {
    static int count=0;
    public static void main(String[] args) {
        for (int i = 0; i < 10; i++) {
            //if we keep on increasing conidition value, then at certain point memory problem will be raised. Then JVM runs Garbage Collector. Garbage Collector calls finalize() on every Object separately and destroys that Object.
            FinalizeDemo f = new FinalizeDemo();
            f=null;
        }
    }
    public void finalize(){
        System.out.println("Finalize count: "+ ++count);
    }
}
```

Case5(Memory Leaks):
* The objects which are not using in our problem and which are not eligible for GC.
* Such type of useless objects are called Memory Leaks.
* In our program, if memory leaks present then the program will be terminated by raising OutOfMemoryError.
* Hence, if an Object no longer required, it is highly recommended to make that Object eligible for GC.
* The following are various third party memory management tools to identify Memory Leaks.
1. HP OVO
2. HP J Meter
3. JProbe
4. Patrol
5. IBM Tivoli