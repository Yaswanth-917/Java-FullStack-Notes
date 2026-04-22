* Sometimes we can declare a class inside another class such type of classes are called inner classes.
* Inner classes concept introduced in 1.1 version to fix GUI bugs as the part of Event Handling.
* But, because of powerful features and benefits of inner classes slowly programmers started using in regular coding also.
* Without existing one type of object, if there is no chance of existing another type of object then we should go for inner classes.  
Ex1: Without existing University object there is no chance of existing Department object hence we have to define Department class inside University class.
```java
class University{   //Outer class
    class Department{   //Inner class
    }
}
```
Ex2: Without existing Bank object there is no chance of existing Account object hence we have to define Account class inside Bank class.
```java
class Bank{     //Outer class
    class Account{  //Inner class
    }
}
```
Ex3: Without existing Map object there is no chance of existing Entry object hence Entry interface is define inside Map interface. Map is a collection of key-value pairs, each key-value pair is called an Entry.
```java
interface Map{  //Outer class
    interface Entry{    //Inner class
    }
}
```
Note: Without existing Outer class Object there is no chance of existing Inner class Object.

Note:The relationship between outer class and inner class is not IS-A relationship and it is Has-A relationship.
* Based on the behavior and position of declaration all inner classes are divided into 4 types. They are:
    1. Normal or Regular inner classes
    2. Method Local inner classes
    3. Anonymous inner classes
    4. Static nested classes.

# Normal (or) Regular inner class
* If we are declaring any named class inside another class directly without static modifier such type of inner classes are called normal or regular inner classes.
```java
//Outer.java
class Outer
{
    class Inner{    //Normal or Regular Inner class
    }
}
/*
javac Outer.java
    |-Outer.class
    |-Outer$Inner.class
*/
/*
Error: Main method not found in class Outer, please define the main method as:
   public static void main(String[] args)
*/
/*
Error: Main method not found in class Outer, please define the main method as:
   public static void main(String[] args)
*/
```
```java
class Outer {
    class Inner {
    }
    public static void main(String[] args) {
        System.out.println("outer class main method");
    }
}
/*
java Outer      
outer class main method
*/
/*
java Outer$Inner
outer class main method
*/
```
* In a non-static inner class, static members like the main() method are generally not allowed. Therefore, even though the program compiles, the inner class cannot be executed directly from the command prompt, and running the outer class also results in an error because it does not contain the main() method.
```java
class Outer {
    class Inner {
        public static void main(String[] args) {
            System.out.println("inner class main method");
        }
    }
}
/*
java Outer      
Error: Main method not found in class Outer, please define the main method as:
   public static void main(String[] args)
*/
/*
java Outer$Inner
Error: Main method not found in class Outer, please define the main method as:
   public static void main(String[] args)
*/
```
Case1: Accessing inner class code from static area of outer class
```java
class Outer {
    class Inner {
        public void m1() {
            System.out.println("inner class method");
        }
    }
    public static void main(String[] args) {
        Outer o = new Outer();
        Outer.Inner i = o.new Inner();
        i.m1(); //inner class method
    }
}
```
```java
class Outer {
    class Inner {
        public void m1() {
            System.out.println("inner class method");
        }
    }
    public static void main(String[] args) {
        Outer.Inner i = new Outer().new Inner();
        i.m1(); //inner class method
    }
}
```
```java
class Outer {
    class Inner {
        public void m1() {
            System.out.println("inner class method");
        }
    }
    public static void main(String[] args) {
        new Outer().new Inner().m1();   //inner class method
    }
}
```

Case2: Accessing inner class code from instance area of outer class
```java
class Outer {
    class Inner {
        public void methodOne() {
            System.out.println("inner class method");
        }
    }
    public void methodTwo() {
        Inner i = new Inner();
        i.methodOne();
    }
    public static void main(String[] args) {
        Outer o = new Outer();
        o.methodTwo(); // inner class method
    }
}
```
Case3: Accessing inner class code from outside of outer class
```java
class Outer {
    class Inner {
        public void methodOne() {
            System.out.println("inner class method");
        }
    }
}
class Main {
    public static void main(String[] args) {
        new Outer().new Inner().methodOne();    //inner class method
    }
}
```

## Accessing Inner class Code
1. From statc Area of Outer class (or) From Outside of Outer class
```java
Outer o = new Outer();
Outer.Inner i = new Inner();
i.m1();
```
2. From Instance Area of Outer class
```java
Inner i = new Inner();
i.m1();
```

* From normal or regular inner class we can access all members of outer class (both static and non static, private and non private methods and variables) directly.
```java
class Outer {
    int x = 10;
    static int y = 20;
    class Inner {
        public void methodOne() {
            System.out.println(x);
            System.out.println(y);
        }
    }
    public static void main(String[] args) {
        new Outer().new Inner().methodOne();
    }
    /*
    10
    20
    */
}
```
* Within the inner class "this" always refers current inner class object. To refer current outer class object we have to use "outerclassname.this".
```java
class Outer {
    int x = 10;
    class Inner {
        int x = 100;
        public void methodOne() {
            int x = 1000;
            System.out.println(x);// 1000
            System.out.println(this.x);// 100
            System.out.println(Outer.this.x);// 10
        }
    }
    public static void main(String[] args) {
        new Outer().new Inner().methodOne();
    }
    /*
    1000
    100
    10
    */
}
```
* The only applicable modifiers for outer classes are:
    1. public
    2. default
    3. final
    4. abstract
    5. strictfp
* But for inner classes applicable modifiers are:
    1. public
    2. default
    3. final
    4. abstract
    5. strictfp
    6. private
    7. protected
    8. static
## Nesting Of Inner class
* Inside inner class we can declare another inner class i.e., nesting of inner classes is possible.
```java
class A {
    class B {
        class C {
            public void m1() {
                System.out.println("Innermost class method");
            }
        }
    }
}
public class Main {
    public static void main(String[] args) {
        A a = new A();
        A.B b = a.new B();
        A.B.C c = b.new C();
        c.m1(); //Innermost class method
    }
}
```

# Method Local inner classes
* Sometimes we can declare a class inside a method such type of inner classes are called method local inner classes.
* The main objective of method local inner class is to define method specific repeatedly required functionality.
* Method Local inner classes are best suitable to meet nested method requirement.
* We can access method local inner class only within the method where we declared it. That is from outside of the method we can't access. As the scope of method local inner classes is very less, this type of inner classes are most rarely used type of inner classes.
```java
class Test {
    public void methodOne() {
        class Inner {
            public void sum(int i, int j) {
                System.out.println("The sum:" + (i + j));
            }
        }
        Inner i = new Inner();
        i.sum(10, 20);
        // Few Lines of Code
        i.sum(100, 200);
        // Few Lines of Code
        i.sum(1000, 2000);
        // Few Lines of Code
    }
    public static void main(String[] args) {
        Test t = new Test();
        t.methodOne();
    }
    /*
    The sum:30
    The sum:300
    The sum:3000
    */
}
```
* We can declare method local inner class inside both instance and static methods.
* If we are declaring inner class inside instance method then we can access both static and non static members of outer class directly.
* But if we are declaring inner class inside static method then we can access only static members of outer class directly from that method local inner class and we can't access instance members directly.
```java
class Main{
    int x = 10;
    static int y = 20;
    public void methodOne() {
        class Inner {
            public void methodTwo() {
                System.out.println(x);  //->1
                System.out.println(y);
            }
        }
        Inner i = new Inner();
        i.methodTwo();
    }
    public static void main(String[] args) {
        Main m = new Main();
        m.methodOne();
    }
    /*Upto Version 1.7
    non-static variable x cannot be referenced from a static context
    */
    /*From Version 1.8
    10
    20
    */
}
```
* If we declare methodOne() method as static then at line 1 we will get compile time error saying "non-static variable x cannot be referenced from a static context".
* From method local inner class we can't access local variables of the method in which we declared inner class. But if that local variable is declared as final then we won't get any compile time error.
```java
class Main {
    public void methodOne() {
        int y = 20;
        class Inner {
            public void methodTwo() {
                System.out.println(y);
            }
        }
        Inner i = new Inner();
        i.methodTwo();
    }
    public static void main(String[] args) {
        Main m = new Main();
        m.methodOne();
    }
    /*Upto Version 1.7
    local variable y is accessed from within inner class; needs to be declared final.
    */
    /* From Version 1.8
    20
    */
}
```
* If we declared y as final then we won't get any compile time error.
* But above rule is cleared with Java 8,because of the concept of "effectively final" was introduced.

|Feature|Upto Java 1.7|From java 1.8|
|----|----|---|
|Requirement|Must be explicitly final|Can be final or effectively final|
|Code Status|Compile Error|Success|
|Modification|Not allowed|Not allowed. If tried, it loses its "effectively final" status|

* Consider the following program.
```java
class Main {
    int i = 10;
    static int j = 20;
    public void methodOne() {
        int k = 30;
        final int l = 40;
        class Inner {
            public void methodTwo() {
                System.out.println(i);
                System.out.println(j); // -->line 1
                System.out.println(k);
                System.out.println(l);
            }
        }
        Inner i = new Inner();
        i.methodTwo();
    }
    public static void main(String[] args) {
        Main m = new Main();
        m.methodOne();
    }
    /*Upto Version 1.7
    */
   /* From Version 1.8
    */
}
```
Q1. At line 1 which of the following variables we can access?  
* Upto Version 1.7: i, j, l will give output and k will give error.
* From Version 1.8: i, j, k and l

Q2. If we declare methodOne() method as static then which variables we can access at line 1 ?  
* Upto Version 1.7: j, l will give output and i, k will give error
* From Version 1.8: j, k, l will give output and i will give error

Q3. If we declare methodTwo() method as static then which variables we can access at line 1 ?  
* Upto Version 1.7: We will get compile time error because we cannot declare static members inside Inner classes
* From Version 1.8: j, l will give output and i, k will give error.

* The only applicable modifiers for method local inner classes are:
    1. final
    2. abstract
    3. strictfp
* By mistake if we are declaring any other modifier we will get compile time error.

# Anonymous Inner classes
* Sometimes we can declare inner class without name such type of inner classes are called anonymous inner classes.
* The main objective of anonymous inner classes is "just for instant use" (One Time Usage).
* Based on declaration and behavior, there are 3 types of anonymous inner classes
    1. Anonymous inner class that extends a class.
    2. Anonymous inner class that implements an interface.
    3. Anonymous inner class that defined inside arguments.

```java
class PopCorn {
    public void taste() {
        System.out.println("spicy");
    }
    //100 More Methods
}
class Main {
    public static void main(String[] args) {
        PopCorn p = new PopCorn() {
            public void taste() {
                System.out.println("salty");
            }
        };
        p.taste();
        PopCorn p1 = new PopCorn();
        p1.taste();
        PopCorn p2 = new PopCorn() {
            public void taste() {
                System.out.println("sweet");
            }
        };
        p2.taste();
        System.out.println(p.getClass().getName());
        System.out.println(p1.getClass().getName());
        System.out.println(p2.getClass().getName());
    }
    /*Output
    salty
    spicy
    sweet
    Main$1
    PopCorn
    Main$2
    */
   /*.class Files are
   PopCorn.class
   Main.class
   Main$1.class (for salty)
   Main$2.class (for sweet)
    */
}
```
Analysis:
```java
PopCorn p=new PopCorn();  //We are just creating a PopCorn object.
```
```java
PopCorn p=new PopCorn(){
};
//We are declaring a class that extends PopCorn without name(Anonymous inner class). For that child class we are creating an object with parent reference.
```
```java
PopCorn p=new PopCorn(){
    public void taste(){
        System.out.println("salty");
    }
};
/*
1. We are declaring a class that extends PopCorn without name(anonymous inner class)
2. In that child class we are overriding taste() method.
3. For that child class we are creating object with parent reference
*/
```
## Defining A Thread By Extending Thread class
```java
//Normal class Approach
class MyThread extends Thread{
    public void run() {
        for (int i = 0; i < 5; i++) {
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
```java
//Anonymous Inner class Approach
class Main {
    public static void main(String[] args) {
        Thread t = new Thread() {
            public void run() {
                for (int i = 0; i < 5; i++) {
                    System.out.println("child thread");
                }
            }
        };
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
## Defining A Thread By Implementing Runnable Interface
```java
//Normal class Approach
class MyRunnable implements Runnable{
    public void run() {
        for (int i = 0; i < 5; i++) {
            System.out.println("child thread");
        }
    }
}
class Main {
    public static void main(String[] args) {
        MyRunnable r = new MyRunnable();
        Thread t = new Thread(r);
        t.start();
        for (int i = 0; i < 5; i++) {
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
    child thread
    main thread
    main thread
    */ 
}
```
```java
//Anonymous Inner class Approach
class Main {
    public static void main(String[] args) {
        Runnable r = new Runnable() {
            public void run() {
                for (int i = 0; i < 5; i++) {
                    System.out.println("Child thread");
                }
            }
        };
        Thread t = new Thread(r);
        t.start();
        for (int i = 0; i < 5; i++) {
            System.out.println("Main thread");
        }
    }
    /*
    Main thread
    Main thread
    Main thread
    Main thread
    Main thread
    Child thread
    Child thread
    Child thread
    Child thread
    Child thread
    */
}
```
## Anonymous Inner Class that define inside arguments
```java
//Anonymous Inner class Approach
class Main {
    public static void main(String[] args) {
        Runnable r = new Runnable() {
            public void run() {
                for (int i = 0; i < 5; i++) {
                    System.out.println("Child thread");
                }
            }
        };
        Thread t = new Thread(r);
        t.start();
        for (int i = 0; i < 5; i++) {
            System.out.println("Main thread");
        }
    }
    /*
    Main thread
    Main thread
    Main thread
    Main thread
    Main thread
    Child thread
    Child thread
    Child thread
    Child thread
    Child thread
    */
}
```
```java
//Simplified Code Version
class Test {
    public static void main(String[] args) {
        new Thread(
                new Runnable() {
                    public void run() {
                        for (int i = 0; i < 5; i++) {
                            System.out.println("child thread");
                        }
                    }
                }).start();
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

## Normal Java class Vs Anonymous inner class
* A normal Java class can extends only one class at a time. Ofcource anonymous inner class also can extends only one class at a time.
* A normal java class can implement any number of interfaces at a time. But anonymous inner class can implement only one interface at a time.
* A normal java class can extends a class and can implement an interface simultaneously. But anonymous inner class can extends a class or can implements an interface but not both simultaneously.
* In normal Java class we can write constructor because we know name of the class. But in anonymous inner class we can't write constructor because anonymous inner class not having any name.

Note: If the requirement is standard and required several times then we should go for normal top level class. If the requirement is temporary and required only once (instant use) then we should go for anonymous inner class.

## Where Anonymous inner classes are Best Suitable?
* We can use anonymous inner classes frequently in GUI based applications to implement EventHandling.
```java
import javax.swing.JButton;
import javax.swing.JFrame;
class MyGUIFrame extends JFrame {
    JButton b1, b2, b3;
    // Few Lines of code
    b1.AddActionListener(new ActionListener(){
    public void actionPerformed(ActionEvent e){
            //b1 specific functionality
        }
    });
    b2.AddActionListener(new ActionListener(){
        public void actionPerformed(ActionEvent e){
            //b2 specific functionality
        }
    });
}
```
```java
import java.awt.*;
import java.awt.event.*;
class JarDemo {
    public static void main(String args[]) {
        Frame f = new Frame();
        f.addWindowListener(new WindowAdapter() {
            public void windowClosing(WindowEvent e) {
                for (int i = 1; i <= 5; i++) {
                    System.out.println("I am closing window: "+i);
                }
                System.exit(0);
            }
            /*
            I am closing window: 1
            I am closing window: 2
            I am closing window: 3
            I am closing window: 4
            I am closing window: 5
            */
        });
        f.add(new Label("I can create Executable Jar Filw"));
        f.setSize(500, 500);
        f.setVisible(true);
    }
}
```
# static Nested classes
* Sometimes we can declare inner classes with static modifier such type of inner classes are called static nested classes.
* In the case of normal or regular inner classes without existing outer class object there is no chance of existing inner class object i.e., inner class object is always strongly associated with outer class object.
* But in the case of static nested class without existing outer class object there may be a chance of existing static nested class object i.e., static nested class object is not strongly associated with outer class object.
```java
class Outer {
    static class Nested {
        public void methodOne() {
            System.out.println("nested class method");
        }
    }
    public static void main(String[] args) {
        Nested n = new Nested();
        n.methodOne();  //nested class method
    }
}
```
* If we want to create Nested class object outside of Outer class then we can create as follows
```java
Outer.Nested n = new Outer.Nested();
```
* In normal or regular inner classes we can't declare any static members.
* But in static nested classes, we can declare static members including main() method. Hence, we can invoke static nested class directly from command prompt.
```java
class Main {
    static class Nested {
        public static void main(String[] args) {
            System.out.println("static Nested class main()");
        }
    }
    public static void main(String[] args) {
        System.out.println("Outer class main()");
    }
}
/*
java Main
Outer class main()
*/
/*
java Main$Nested
Outer class main()
*/
```
* From normal or regular inner classes, we can access both static and non static members of outer class directly. But, from static nested classes we can access static members of outer class directly and we can't access non static members.
```java
class Test {
    int x = 10;
    static int y = 20;
    static class Nested {
        public void methodOne() {
            System.out.println(x);
            System.out.println(y);
        }
    }
    /*
    error: non-static variable x cannot be referenced from a static context
            System.out.println(x);
                               ^
    */
}
```

## Differences Between Normal (or) Regular Inner class & static Nested class
|Normal /regular inner class|Static nested class|
|---|---|
|Without existing outer class object there is no chance of existing inner class object i.e., inner class object is strongly associated with outer class object.|Without existing outer class object there may be a chance of existing static nested class object i.e., static nested class object is not strongly associated with outer class object.
|Inside normal or regular inner class we can't declare static members.|Inside static nested class we can declare static members.|
|Inside normal inner class we can't declare main() method and hence we can't invoke regular inner class directly from the command prompt.|Inside static nested class we can declare main() method and hence we can invoke static nested class directly from the command prompt.|
|From the normal or regular inner class we can access both static and non static members of outer class directly.|From static nested class we can access only static members of outer class directly.|

## Various possible combinations of nested class & interfaces
Case1: class Inside A class
* We can declare a class inside another class
* Without existing one type of object, if there is no chance of existing another type of object, then we can declare a class inside a class.
* Universtiy consists of several Departments.
* Without existing University object, there is no chance of existing Department object. Hence, we have to declare Department class inside University class. 
```java
class University {
    class Department {
    }
}
```
Case2: interface Inside A class
* Inside a class, if we require multiple implementations of an interface and all these implementations are related to a particular class, then we should declare interface inside a class.
```java
class VehicleType {
    interface Vehicle {
        public int getNoOfWheels();
    }
    class Bus implements Vehicle {
        public int getNoOfWheels() {
            return 6;
        }
    }
    class Auto implements Vehicle {
        public int getNoOfWheels() {
            return 3;
        }
    }
}
```
Case3: interface Inside A interface
* We can declare an interface inside another interface. 
Ex: 
* A Map is a group of key-value pairs and each key-value pair is called an Entry.
* Without existing Map Object there is no chance of existing Entry Object.
* hence, interface Entry is defined inside Map interface.
```java
interface Map {
    interface Entry {
        Object getKey();
        Object getValue();
        void setValue(Object newValue);
    }
}
```
* Every interface present inside interface is always public and static whether we are declaring or not.
* Hence, we can implement inner interface directly without implementing outer interface.
* Similarly, whenever we are implementing outer interface, we are not required to implement inner interface i.e., we can implement outer and inner interfaces independently.
```java
interface Outer {
    public void methodOne();
    interface Inner {
        public void methodTwo();
    }
}
class Test1 implements Outer {
    public void methodOne() {
        System.out.println("Outer interface method ");
    }
}
class Test2 implements Outer.Inner {
    public void methodTwo() {
        System.out.println("Inner interface method");
    }
    public static void main(String args[]) {
        Test1 t1 = new Test1();
        t1.methodOne();
        Test2 t2 = new Test2();
        t2.methodTwo();
    }
    /*
    Outer interface method 
    Inner interface method
    */
}
```
Case4: class Inside A interface
* If functionality of a class is closely associated with interface then it is highly recommended to declare class inside interface.
```java
interface EmailService {
    public void sendEmail(EmailDetails e);
    class EmailDetails {
        String from;
        String to;
        String subject;
        String body;
    }
}
```
* In the above example, EmaiDetails is required for EmailService and we are not using anywhere else. Hence, EmailDetails class is recommended to declare inside EmailService interface.
* We can also define a class inside interface to provide default implementation for that interface.
```java
interface Vehicle {
    public int getNoOfWheels();
    class DefaultVehicle implements Vehicle {
        public int getNoOfWheels() {
            return 2;
        }
    }
}
class Bus implements Vehicle {
    public int getNoOfWheels() {
        return 6;
    }
}
class Test {
    public static void main(String args[]) {
        Bus b = new Bus();
        System.out.println(b.getNoOfWheels());
        Vehicle.DefaultVehicle d = new Vehicle.DefaultVehicle();
        System.out.println(d.getNoOfWheels());
    }
    /*
    6
    2
    */
}
```
* In the above example, DefaultVehicle is the default implementation of Vehicle interface whereas, Bus is customized implementation of Vehicle interface.

Note: The class which is declared inside interface is always public static whether we are declaring or not. Hence we can create object directly without having outer interface type object.

# Conclusions
* Among classes and interfaces, we can declare anything inside anything.
```java
class A{
    class B{
    }
}
```
```java
class A{
    interface B{
    }
}
```
```java
interface A{
    interface B{
    }
}
```
```java
interface A{
    class B{
    }
}
```
* The interface which is declared inside interface is always public and static whether we are declaring or not.
* The class which is declared inside interface is always public and static whether we are declaring or not.
* The interface which is declared inside a class is always static, but need not be public.