# Declarations & Access Modifiers
1. Java Source File Structure
2. Class Level Modifiers
3. Member Level Modifiers
4. Interfaces

# Java Source File Structure
* A java program can contain any number of classes. But, at most one class can be declared as public.
* If there is a public class, then name of the program and name of the public class must be matched. Otherwise, we will get compile time error.
```java
class A {
}
class B {
}
class C {
}
```
* Case 1: If there is no public class, then we can use any name and there are no restrictions.  
A.java  
B.java  
C.java  
Rudra.java
* Case 2: If the class B is public then name of the program should be B.java. Otherwise, we will get compile time error saying class B is public, should be declared in a file named B.Java.
* Case 3: If class B and C declared as public and name of the program is B.java, then we will get compile time error saying class C is public, should be declared in a file named C.java.
```java
class A {
    public static void main(String[] args) {
        System.out.println("A class main");
    }
}
class B {
    public static void main(String[] args) {
        System.out.println("B class main");
    }
}
class C {
    public static void main(String[] args) {
        System.out.println("C class main");
    }
}
class D {

}
/*
java A
A class main
Java B
B class main
Java C
C class main
Java D
Error: Main method not found in class D, please define the main method as:
   public static void main(String[] args)
or a JavaFX application class must extend javafx.application.Application
Java Main
Error: Could not find or load main class Main
Caused by: java.lang.ClassNotFoundException: Main
*/
```
## Conclusions
* Whenever we are compiling, a java program for every class present in the program, a separate .class file will be generated.
* We can compile a java program (java source file), but we can run a java .class file.
* Whenever we are executing a java class, the corresponding class main method will be executed. If the class does not contain main method, then we will get run time exception saying NoSuchMethodError: Main.
* If the corresponding .class file not available, then we will get runtime exception saying NoClassDefFoundError.
* It is not recommended to declare multiple classes in a single source file. It is highly recommended to declare only one class per source file and name of the program, we have to keep same as class name. The main advantage of this approach is readability and maintainability of the code will be improved.
## import statement
```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        ArrayList a = new ArrayList<>();
        /*
        error: cannot find symbol
        ArrayList a = new ArrayList<>();   
                          ^
  symbol:   class ArrayList
  location: class Main
        */
    }
}
```
* We can solve this problem by using fully qualified name "java.util.ArrayList a = new java.util.ArrayList<>();".
* The problem with usage of fully qualified name every time is it increases length of the code and reduces readability.
* We can solve this problem by using import statement.
* Whenever we are writing import statement, it is not requires to use fully qualified name every time. We can use short name directly.
```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        ArrayList a = new ArrayList<>();
    }
}
```
* Hence, import statement acts as typing shortcut.
## Types of import statements
* There are 2 types of import statements:
1. Explicit class import
2. Implicit class import
### Explicit class import
Ex: import java.util.ArrayList;

* It is highly recommended to use explicit class import, because it improves readability of the code.
* Best suitable for hi-tech city where readability is important.
### Implicit class import 
Ex: import java.util.*;
* Not recommended to use because, it reduces readability of the code.
* Best suitable for ameerpet where typing is important.
Q1. Which of the following import statements are meaningful?
1. import java.util.ArrayList;  ✔
2. import java.util.ArrayList.*;    ❌
3. import java.util.*;  ✔
4. import java.util;    ❌
## Case 1: Consider the following code
```java
class Main extends java.rmi.server.UnicastRemoteObject{
    
}
```
The code compiles fine, even though we are not writing import statement. Because, we used fully qualified name.

Note: Whenever we are using fully qualified name, it is not required to write import statement. Similarly, whenever we are writing import statement, it not required to use fully qualified name.
## Case 2: 
```java
import java.sql.*;
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Date d = new Date();
        /*
        error: reference to Date is ambiguous
        Date d = new Date();
        ^
  both class java.util.Date in java.util and class java.sql.Date in java.sql match
        ^
        */
    }
}
```
Note: Even in the case of list also, we may get same ambiguity problem because, it is available in both util and awt packages.
## Case 3:
While resolving class names, compiler will always gives the precedence in the following order:
1. Explicit class import
2. classes present in current working directory (default package)
3. Implicit class import
## Case 4:
```java
import java.util.Date;
import java.sql.*;

public class Main {
    public static void main(String[] args) {
        Date d = new Date();
        System.out.println(d.getClass().getName()); //java.util.Date
    }
}
```
* In the above example, util package Date got considered.
## Case 5:
* Whenever we are importing a java package, all classes and interfaces present in that package by default available. But, not sub package classes. If we want to use sub-package class, compulsory we should write import statement until sub-package level.
Ex:
```
java
  |-util
     |-regex
        |-pattern
```
* To use pattern class in our program, which import statement is required.
1. import java.*;   ❌
2. import java.util.*;  ❌
3. import java.util.regex.*;    ✔
4. No import required   ❌
## Case 6:
* All classes and interfaces present in the following packages are by default available to every java program. Hence, we are not required to write import statement.
1. java.lang package
2. default package (current working directory)
## Case 7:
* import statements are totally compile time related concept. if more number of imports, then more will be the compile time. But, there is no effect on execution time (run time).
## Difference Between #include<stdio.h> and import java.io.*
* In the case of #include, all input and output header files will be loaded at the beginning only (translation time). Hence, it is static include.
* But, in the case of import java.io.*, no .class file will be loaded at the beginning. Whenever we are using a particular class, then only corresponding .class file will be loaded. This is like dynamic include or load on demand or load on fly.

Note: 1.5 version new features
1. for-each loop
2. var-arg methods
3. Autoboxing & Autounboxing
4. Generics
5. Co-variant return types
6. Queue
7. Annotations
8. enum
9. static import

## static import
* Introduced in 1.5 version.
* According to SUN, usage of static import reduces length of the code and improves readability. But, according to world wide programminng experts, usage of static import creates confusion and reduces readability. Hence, if there is no specific requirement, then it is not recommended to use static import.
* Ususally, we can access static members by using class name. But, whenever we are writing static import, we can access static members directly without class name.
```java
//Without static import
public class Main {
    public static void main(String[] args) {
        System.out.println(Math.sqrt(4));
        System.out.println(Math.max(10,20));
        System.out.println(Math.random());
        /*
        2.0
        20
        0.2553916410624254
        */
    }
}
```
```java
//With static import
import static java.lang.Math.sqrt;
import static java.lang.Math.*;
public class Main {
    public static void main(String[] args) {
        System.out.println(sqrt(4));
        System.out.println(max(10,20));
        System.out.println(random());
        /*
        2.0
        20
        0.2553916410624254
        */
    }
}
```
## Explain about System.out.println()
```java
class Test{
    static String s = "java";
    Test.s.length()
    /*
    Test - class name
    s - static variable present in Test class of the type java.lang.String
    length() - method present in String class
    */
}
```
```java
import java.io.PrintStream;
class System{
    static PrintStream out;
    System.out.println();
    /*
    System - class name present in java.lang package
    out - static variable present in System class of the type PrintStream
    println() - method present in PrintStream class
    */
}
```
out is static variable present in System class. Hence, we can access by using class name System. But, whenever we are writing static import, it is not required to use class name and we can access out directly.
```java
import static java.lang.System.out;
class Main {
    public static void main(String[] args) {
        out.println("Hello");
        out.println("Hi");
        /*
        Hello
        Hi
        */
    }
}
```
```java
import static java.lang.Integer.*;
import static java.lang.Byte.*;
class Main {
    public static void main(String[] args) {
        System.out.println(MAX_VALUE);
        /*
        error: reference to MAX_VALUE is ambiguous
        System.out.println(MAX_VALUE);
                           ^
  both variable MAX_VALUE in Byte and variable MAX_VALUE in Integer match
        */
    }
}
```
* While resolving static members, compiler will always consider the precedence or priority in the following order.
1. Current class static members
2. Explicit static import
3. Implicit static import
```java
import static java.lang.Integer.MAX_VALUE;
import static java.lang.Byte.*;
class Main {
    static int MAX_VALUE = 999;
    public static void main(String[] args) {
        System.out.println(MAX_VALUE);
        //999
    }
}
```
* If we comment "static int MAX_VALUE = 999;", then explicit static import will be considered and hence, integer MAX_VALUE will be considered. In this case, the output is 2147483647.
```java
import static java.lang.Integer.MAX_VALUE;
import static java.lang.Byte.*;
class Main {
    // static int MAX_VALUE = 999;
    public static void main(String[] args) {
        System.out.println(MAX_VALUE);
        //2147483647
    }
}
```
*  If we comment both "static int MAX_VALUE = 999;" and "import static java.lang.Integer.MAX_VALUE;", then implicit static import will be considered and hence, byte MAX_VALUE will be considered. In this case, the output is 127.
```java
// import static java.lang.Integer.MAX_VALUE;
import static java.lang.Byte.*;
class Main {
    // static int MAX_VALUE = 999;
    public static void main(String[] args) {
        System.out.println(MAX_VALUE);
        //127
    }
}
```
## Normal import
### Explicit import
Syntax: import packagename.classname;  
Ex: import java.util.ArrayList;
### Implicit import
Syntax: import packagename.*;  
Ex: import java.util.*;
## Static import
### Explicit import
Syntax: import static packagename.classname.staticmember;  
Ex: import static java.lang.Math.sqrt;
### Implicit import
Syntax: import static packagename.classname.*;  
Ex: import static java.lang.Math.*;


Q. Which of the following import statements are valid?  
1. import java.lang.Math.*;    ❌  
2. import static java.lang.Math.*; ✔  
3. import java.lang.Math.sqrt; ❌  
4. import static java.lang.Math.sqrt();    ❌  
5. import java.lang.Math.sqrt.*;   ❌  
6. import static java.lang.Math.sqrt;    ✔  
7. import java.lang;   ❌  
8. import static java.lang;    ❌  
9. import java.lang.*; ✔  
10. import static java.lang.*;  ❌  

* 2 packages contains a class/interface with the same name is very rare and hence, ambiguity problem is also very rare in normal import.
* But, 2 classes/interfaces contains a vavriable or method with same name is very common and hence, ambiguity problem is also very common problem in static import.
* Usage of static import reduces readability and creates confusion and hence, if there is no specific requirement, then it is not recommended to use static import.
## Difference Between Normal import and static import
* We can use normal import to import classes and interfaces of a particular package. Whenever we are writing normal import, it is not required to use fully qualified name and we can use short names directly.
* We can use static import to import static members of a particular class or interface. Whenever we are writing static import, it is not required to use class name to access static members and we can access directly.

## Packages
* It is an encapsulation mechanism to group related classes and interfaces into a single unit, which is nothing but package.
Ex1: All classes and interfaces which are required for database operations are grouped into a single package which is nothing but java.sql package.  
Ex2: All classes and interfaces which are useful for file IO operations are grouped into a separate package which is nothing but java.io package.
* The main advantages of packages are:
1. To resolve naming conflicts (i.e., unique identification of our components).
2. It improves modularity of the application.
3. It improves maintainability of the application.
4. It provides security for our components.
* There is one universally accepted naming convention for packages i.e., to use internet domain name in reverse.
Ex: 
```java
package com.axisbank.loan.housing.account
/*
com.axisbank - client's internet domain name in reverse
loan - module name
housing - sub-module name
account - class name
*/
```
```java
package com.rudra.java;
public class Main {
    public static void main(String[] args) {
        System.out.println("Pakage Demo");
    }
    /*
    javac Main.java
    Generated .class file will be placed in current working directory
    cwd
     |- Test.class
    */
   /*
   javac -d . Main.java
   -d - Destination to place generated .class files
   . - current working directory
   Generated .class file will be placed in correspondin package structure.
   cwd
    |-com
       |-rudra
           |-java
               |-Main.java
   */
}
```
* If the corresponding package structure not already available, then this command itself will create corresponding package structure.
* As destination instead of . we can take any valid directory name.
Ex: java -d F: Main.java
        F:
         |-com
            |-rudra
                |-java
                    |-Main.java
* If the specified directory not already available, then we will get compile time error.
Ex: javac -d Z: Main.java
* If Z: not available, then we will get compile time error saying directory not found Z:
* At the time of execution, we have to use fully qualified name.
```java
package com.rudra.java;

public class Main {
    public static void main(String[] args) {
        System.out.println("Pakage Demo");
    }
    /*
    javac -d . Main.java
    src
     |-com
        |-rudra
            |-java
                |-Main.java
    java com.rudra.java.Main      
    Pakage Demo
    */
}
```
Conclusion:

1. In any java source file, there can be atmost 1 package statement i.e., more than 1 package statement is not allowed. Otherwise, we will get compile time error.
```java
package pack1;
package pack2;
/*
javac -d . Main.java
error: class, interface, enum, or record expected
package pack2;
^
*/
public class Main {
    
}
```
2. In any java program, the first non comment statement should be package statement (if it is available). Otherwise, we will get compile time error.
```java
import java.util.*;
package pack1;
/*
javac -d . Main.java
Main.java:2: error: class, interface, annotation type, enum, record, method or field expected
package pack1;
^
^
*/
public class Main {
    
}
```
* The following is valid java source file structure:
1. package statement-> Atmost one
2. import statement-> Any number
3. class/interface/enum declaration-> Any number

Note: An empty source file is a valid java program. Hence, the following are valid java source files.
```java
/*
Empty source file
*/
```
```java
package pack1;
/*
only package statement
*/
```
```java
import java.util.*;
/*
only import statement
*/
```
```java
package pack1;
import java.util.*;
/*
Both package and import statements
*/
```
```java
class Test{
}
/*
Class file
*/
```

# Class Level Modifiers
* Whenever we are writing our own classes, we have to provide some information about our class to the JVM like
1. Whether this class can be accessible from anywhere or not.
2. Whether child class creation is possible or not.
3. Whether object creation is possible or not.
* We can specify this information by using appropriate modifier.
* The only applicable modifiers for top level classes are 
1. public
2. default
3. final
4. abstract
5. strictfp
* But, for inner classes the applicable modifiers are:
1. public
2. default
3. final
4. abstract
5. strictfp
6. private
7. protected
8. static

```java
private class Main {
    public static void main(String[] args) {
        System.out.println("Hello World!");
        /*
        error: modifier private not allowed here
private class Main {
        ^
         */
    }
}
```
## Access Specifiers VS Access Modifiers
* public, private, protected, default are considered as specifiers. Except these, remaining are considered as modifiers.
* But, this rule is applicable only for old languages like C++. But, not in java.
* In java, all are considered as modifiers only. There is no word like specifiers.
```java
private class Main {
    public static void main(String[] args) {
        /*
        error: modifier private not allowed here
private class Main {
        ^
         */
    }
}
```

---

## public Classes
* If a class is declared as public, then we can access that class from anywhere.
```java
package pack1;
public class A {
    public  void m1(){
        System.out.println("Hello");
    }
}
/*
javac -d . A.java
*/
```
```java
package pack2;
import pack1.A;
class B {
    public static void main(String[] args) {
        A a = new A();
        a.m1();
    }
}
/*
javac -d . B.java
java pack2.B
Hello
*/
```
* If class A is not public, then while compiling B.class, we will get compile time error saying "pack1.A is not public in pack1; cannot be accessed from outside package".

## default classes
* If a class declared as default, then we can access that class only within the current package i.e., from outside package, we can not access.
* Hence, default access is also known as package level access.

## final modifier
* final is a modifier applicable for classes, methods, and variables.
### final method
* Whatever methods parent has, by default available to the child through inheritance.
* If the child not satisified with parent method implementation, then child is allowed to redefine that method based on its requirement. This process is called overriding.
* If the parent class method is declared as final, then we can not override that method in the child class because, it's implementation is final.
```java
class Parent {
    public void property() {
        System.out.println("Cash, Land, Gold");
    }
    public final void marriage() {
        System.out.println("Asha");
    }
}
class Child extends Parent {
    public void marriage() {
        System.out.println("Hema/Sravya");
    }
}
/*
error: marriage() in Child cannot override marriage() in Parent
    public void marriage() {
                ^
  overridden method is final
  */
```
### final class
* if a class declared as final, we can not extend functionality of that class i.e., we can not create child class for that class i.e., inheritance is not possible for final classes.
```java
final class Parent {

}
class Child extends Parent {
    /*
    error: cannot inherit from final Parent
class Child extends Parent {
                    ^
     */
}
```
Note: Every method present inside final class is always final by default. But, every variable present inside final class need not be final.
```java
class Main {
    static int x = 10;
    public static void main(String[] args) {
        x = 777;
        System.out.println(x);  //777
    }
}
```
Note: The main advantage of final keyword is we can achieve security and we can provide unique implementation. But, the main disadvantage of final keyword is we are missing key benefits of OOPS: inheritance (because of final classes) and polymorphism (because of final methods). Hence, if there is no specific requirement then it is not recommended to use final keyword.

## abstract modifier
* abstract is a modifier applicable for classes and methods but not for variables.
### abstract method
* Even though we don't know about implementation, still we can declare a method with abstract modifier i.e., for abstract methods, only declaration is available but not implementation. Hence, abstract method declaration should ends with ;.
```java
public abstract void m1; //valid
public abstract void m1{} //invalid
```
* child class is responsible to provide implementation for parent class abstract methods.
```java
abstract class Vehicle{
    abstract public int getNoofWheels();
}
class Bus extends Vehicle{
    public int getNoofWheels(){
        return 7;
    }
}
class Auto extends Vehicle{
    public int getNoofWheels(){
        return 3;
    }
}
```
* By declaring abstract method in the parent class, we can provide guidelines to the child classes such that which methods compulsory child has to implement.
* abstract method never talks about implementation. If any modifier talks about implementation then it forms illegal combination with abstract modifier.
* The following are various illegal combination of modifiers for methods w.r.t abstract
1. abstract - final
2. abstract - native
3. abstract - synchronized
4. abstract - static
5. abstract - private
6. abstract - strictfp
```java
abstract class Vehicle{
    abstract final int getNoofWheels();
    /*
    error: illegal combination of modifiers: abstract and final
    abstract final int getNoofWheels();
                       ^
     */
}
```
### abstract class
* For any java class, if we are not allowed to create an object (because of partial implementation), such type of class we have to declare with abstract modifier i.e., for abstract classes instantiation is not possible.
```java
abstract class Main {
    public static void main(String[] args) {
        Main m = new Main();
        /*
        error: Main is abstract; cannot be instantiated
        Main m = new Main();
                 ^
         */
    }
}
```
## abstract class VS abstract method
* If a class contains atleast one abstract method, then compulsory we should declare class as abstract. Otherwise, we will get compile time error. Becuase, if a class contain atleast one abstract method, then implementation is not complete and hence, it is not recommended to create object. To restrict object instantiation, compulsory we should declare class as abstract.
* Even though class does not contain any abstract method, still we can declare class as abstract if we don't want instantiation i.e., abstract class can contain zero number of abstract methods also.

Ex:
1. HttpServlet class is abstract but it does not contain any abstract methods.
2. Every Adapter class is recommended to declare as abstract but it does not contain any abstract method.
```java
class Parent{
    public void m1();
    /*
    error: missing method body, or declare abstract
    public void m1();
                ^
     */
}
```
```java
class Parent{
    public abstract void m1(){}
    /*
    error: abstract methods cannot have a body
    public abstract void m1(){}
                         ^
     */
}
```
```java
class Parent{
    public abstract void m1();
    /*
    error: Parent is not abstract and does not override abstract method m1() in Parent
class Parent{
^
     */
}
```
* If we are extending abstract class, then for each and every abstract method of parent class, we should provide implementation. Otherwise, we have to declare child class as abstract.
* In this case, next level child class is responsible to provide implementation.
```java
abstract class Parent{
    public abstract void m1();
    public abstract void m2();
}
class Child extends Parent{
    public void m1() {}
}
/*
error: Child is not abstract and does not override abstract method m2() in Parent
class Child extends Parent{
^
 */
```
## final VS abstract
* abstract methods compulsory we should override in child classes to provide implementation whereas, we can not override final methods. Hence, final abstract combination is illegal combination for methods.
* For final classes, we can not create child class whereas, for abstract classes we should create child class to provide implementation. Hence, final abstract combination is illegal combination for classes.
* abstract class can contain final method whereas, final class can not contain abstract method.
```java
abstract class Main {
    public final void m1(){
        //valid
    }
}
```
```java
final class Main {
    public abstract void m1(){
        //invalid
    }
}
```
Note: It is highly recommended to use abstract modifier because, it promotes seceral OOP features like inheritance and polymorphism.

## strictfp (strict floating point) modifier
* Introduced in 1.2 version.
* We can declare strictfp for classes and methods but not for variables.
* Usually the result of floating point arithmetic is varied from platform to platform. If we want platform independent results for floating point arithmetic then we should go for strictfp modifier.
### strictfp method
* If a method declared as strictfp, all floating point calculations in that method has to follow IEEE 754 standard, so that we will get platform independent results.
* abstract modifier never talks about implementation whereas strictfp method always talks about implementation. Hence, abstract-strictfp combination is illegal for methods.
### strictfp class
* If a class declared as strictfp, then every floating point calculation present in every concrete method has to follow IEE 754 standard so that we will get platform independent results.
* We can declare abstract strictfp combination for classes i.e., abstract-strictfp combination is legal for classes, but illegal for methods.
```java
abstract strictfp class Main {
    //valid
}
```
```java
abstract strictfp class Main {
    abstract strictfp void m1();
    /*
    error: illegal combination of modifiers: abstract and strictfp
    abstract strictfp void m1();
                           ^
     */
}
```

# Member Level Modifiers (Method or Variable Level Modifiers)
## public Members
* If a member declared as public, then we can access that member from anywhere. But, corresponding class should be visible i.e., before checking member visibility, we have to check class visibility.
```java
package pack1;

class A {
    public void m1(){
        System.out.println("A Class Method");
    }
}
```
```java
import pack1.A;

public class Main {
    public static void main(String[] args) {
        A a = new A();
        a.m1();
    }
    /*
    javac -d . Main.java
    error: A is not public in pack1; cannot be accessed from outside package
import pack1.A;
            ^
     */
}
```
* In the above example, even though m1() is public, we can not access from outside package. Because, corresponding class A is not public i.e., if both class and method are public then only we can access the method from outside package.
## default Members
* If a memeber declared as default then, we can access that member only within the current package i.e., from outside of the package we can not access. Hence default access is also known as package level access.
## private Members
* If a member is private then we can access that member only wihin the class i.e., from outside of the class we can not access.
* abstract methods should be available to the child classes to provide implementation. Whereas, private methods are not available to child classes. Hence, private-abstract combination is illegal for methods.
## protected Members (The Most Misunderstood Modifier)
* If a member declared as protected then we can access that member anywhere within the current package. But, only in child classes of outside package.
>protected = default+child
* We can access protected members within the current package anywhere either by using parent reference or child reference.
* But, we can access protected members in outside package only in child classes and we should use child reference only i.e., parent reference can not be used to access protected members from outside package.
```java
package pack1;

public class Main {
    protected void m1(){
        System.out.println("Most Misunderstood Modifier");
    }
}
class B extends Main{
    static void main(String[] args) {
        B b = new B();
        b.m1();
        Main m = new Main();
        m.m1();
        Main m1 = new Main();
        m1.m1();
    }
}
/*
javac -d . Main.java
java pack1.B
Most Misunderstood Modifier
Most Misunderstood Modifier
Most Misunderstood Modifier
 */
```
```java
package pack2;
import pack1.Main;

class C extends Main {
    public static void main(String[] args) {
        Main m = new Main();
        m.m1();
        C c = new C();
        c.m1();
        Main m1 = new B();
        m1.m1();
    }
}
/*
javac -d . C.java
error: m1() has protected access in Main
        m.m1();
         ^
 */

```
* We can access protected members from outside package only in child classes and we should use that child class reference only. For example, from D class, if we want to access we should use D class reference only.
```java
package pack2;
import pack1.Main;

class C extends Main {}
class D extends C {
    public static void main() {
        Main m = new Main();
        m.m1();
        C c = new C();
        c.m1();
        D d = new D();
        d.m1();
        Main m1 = new C();
        m1.m1();
        Main m2 = new D();
        m2.m1();
        C c1 = new C();
        c1.m1();
    }
}
/*
javac -d . C.java   
C.java:8: error: m1() has protected access in Main
        m.m1();
         ^
C.java:10: error: m1() has protected access in Main
        c.m1();
         ^
C.java:14: error: m1() has protected access in Main
        m1.m1();
          ^
C.java:16: error: m1() has protected access in Main
        m2.m1();
          ^
C.java:18: error: m1() has protected access in Main
        c1.m1();
          ^
 */
```
## Summary Table of private, default, protected, public Modifiers

|Visibility|private|default|protected|public|
|------|--------|-----------|---------|-------|
|Within the same class|Yes|Yes|Yes|Yes|
|From child class of same package|No|Yes|Yes|Yes|
|From non-child class of same package|No|Yes|Yes|Yes|
|From child class of outside package|No|No|Yes (We should use child reference only)|Yes|
|From non-child class of outside package|No|No|No|Yes|

* The most restricted access modifier is private. The most accessible modifier is public.

private < default < protected < public
* Recommended modifier for data member (variable) is private. Recommended modifier for methods is public.

## final Variables
### final instance variables
* If the value of a variable is varied from object to object, such types variables are called instance variables.
* For every object, a separate copy of instance variables will be created.
* For instance variables, we are not required to perform initialization explicitly. JVM will always provide default values.
```java
class Main {
    int x;
    public static void main(String[] args) {
         Main m = new Main();
        System.out.println(m.x);    //0
    }
}
```
* If the instance variable declared as final, then compulsory we have to perform initialization explicitly whether we are using or not and JVM won't provide default values.
```java
class Main {
    final int x;
    /*
    error: variable x not initialized in the default constructor
    final int x;
              ^
     */
}
```
* For final instance variables, compulsory we should perform initialization before constructor completion i.e., the following are various places for initialization.
1. At the time of declaration
```java
class Main {
    final int x=10; //valid
}
```
2. Inside instance block
```java
class Main {
    final int x;
    {
        x = 10;
    }
}
```
3. Inside constructor
```java
class Main {
    final int x;
    Main()
    {
        x = 10;
    }
}
```
* These are the only possible places to perform initialization for final instance variables. If we are trying to perform initialization anywhere else then we will get compile time error.
```java
class Main {
    final int x;
    public void m1(){
        x=10;
    }
    /*
    error: cannot assign a value to final variable x
        x=10;
        ^
     */
}
```
### final static variables
* If the value of a variable is not varied from object to object, such type of variables are not recommended to declare as instance variables. We have to declare those variables at class level by using static modifier.
* In the case of instance variables, for every object a separate copy will be created but, in the case of static variables, a single copy will be created at class level and shared by every object of that class.
* For static variables, it is not required to perform initialization explicitly. JVM will always provide default values.
```java
class Main {
    static int x;
    public static void main(String[] args) {
        System.out.println(x);  //0
    }
}
```
* If the static variable declared as the final, then compulsory we should perform initialization explicitly. Otherwise, we will get compile time error and JVM won't provide any default values.
```java
class Main {
    final static int x;
    public static void main(String[] args) {
        System.out.println(x);
    }
    /*
    error: variable x might not have been initialized
    final static int x;
                     ^
     */
}
```
* For final static variables compulsory we should perform initialization before class loading completion i.e., the following are various places for this.
1. At the time of declaration
```java
class Main {
    final static int x=10;  //valid
}
```
2. Inside static block
```java
class Main {
    final static int x;
    static{
        x=10;   //valid
    }
}
```
* These are the only possible places to perform initialization for final static variables. If we are trying to perform initialization anywhere else, then we will get compile time error.
```java
class Main {
    final static int x;
    public void m1() {
        x=10;
    }
    /*
    error: cannot assign a value to static final variable x
        x=10;
        ^
     */
}
```

### final local variables
* Sometimes, to meet temporary requirements of the programmer we have to declare variables inside a method or block or constructor. Such type of variables are called local variables/temporary variables/stack variables/automatic variables.
* For local variables, JVM won't provide any default values. Compulsory we should perform initialization explicitly before using that local variable i.e., if we are not using then it is not required to perform initialization for local variable.
```java
class Main {
    public static void main(String[] args) {
        int x;
        System.out.println("Hello");
    }
    //Hello
}
```
```java
class Main {
    public static void main(String[] args) {
        int x;
        System.out.println(x);
    }
    /*
    error: variable x might not have been initialized
        System.out.println(x);
                           ^
     */
}
```
* Even though local variable is final, before using only we have to perform initialization i.e., if we are not using then it is not required to perform initialization, even though it is final.
```java
class Main {
    public static void main(String[] args) {
        final int x;
        System.out.println("Hello");
    }
    //Hello
}
```
* The only applicable modifier for local variable is final. By mistake, if we are trying to apply any other modifier then we will get compile time error.
```java
class Main {
    public static void main(String[] args) {
        final int a = 10;   //valid
        public int b = 10;  //invalid
        private int c = 10; //invalid
        protected int d = 10;   //invalid
        static int e = 10;  //invalid
        transient int f = 10;   //invalid
        volatile int g = 10;    //invalid
    }
}
/*
error: illegal start of expression
        public int b = 10;
        ^
 */
```
* If we are not declaring any modifier then by default it is default, but this rule is applicable only for instance and static variables, but not for local variables.
## formal parameters
* Formal parameters of a method simply acts as local variables of that method. Hence, formal parameter can be declared as final. If formal parameter declared as final within the method, we can not perform reassignment.
```java
class Main {
    public static void main(String[] args) {
        m1(10,20);
    }
    public static void m1(final int x,int y){
        x=100;
        /*
        error: final parameter x may not be assigned
        x=100;
        ^
         */
        y=200;
        System.out.println(x+"..."+y);
    }
}
```
## static modifier
* static is a modifier applicable for methods and variables but not for classes. We can not declare top level class with static modifier but, we can declare inner class as static (such type of inner classes are called static nested classes).
* In the case of instance variables, for every object a separate copy will be created. But, in the case of static variables, a single copy will be created at class level and shared by every object of that class.
```java
class Main{
    static int x = 10;
    int y = 20;
    public static void main(String[] args) {
        Main m = new Main();
        m.x = 888;
        m.y = 999;
        Main e = new Main();
        System.out.println(e.x+"..."+e.y);  //888...20
    }
}
```
![alt text](image.png)
* We can not access instance members directly from static area but, we can access from instance area directly. We can access static members from both instance and static areas directly.

Q1. Consider the following declarations
1. int x = 10;
2. static int x = 10;
3. public void m1() {
    System.out.println(x);
   }
4. public static void m1() {
    System.out.println(x);
   }

Within the same class which of the above declarations we can take simultaneously.

A. 1 & 3    //valid  
B. 1 & 4    //invalid  
```java
/*
error: non-static variable x cannot be referenced from a static context
            System.out.println(x);
                               ^
*/
```
c. 2 & 3    //valid  
D. 2 & 4    //valid  
E. 1 & 2    //invalid  
```java
/*
error: variable x is already defined in class Main
    static int x = 20;
               ^
*/
```
F. 3 & 4    //invalid
```java
/*
error: method m1() is already defined in class Main
public static void m1(){
                   ^
 */
```
### Case-1
* Overloading concept applicable for static methods including main method but, JVM can always call String[] args main method only.
```java
class Main {
    public static void main(String[] args) {
        System.out.println("String[]");
    }
    public static void main(int[] args){
        System.out.println("Int[]");
    }
    //String[]
}
```
* Other overloaded method we have to call just like a normal method call.
### Case-2
* Inheritance concept applicable for static methods including main method. Hence, while executing child class, if child does not contain main method, then parent class main method will be executed.
```java
class Parent{
    public static void main(String[] args) {
        System.out.println("Parent Method");
    }
}
class Child extends Parent{
}
/*
java Parent
Parent Method
java Child
Parent Method
 */
```
### Case-3
```java
class Parent{
    public static void main(String[] args) {
        System.out.println("Parent Method");
    }
}
class Child extends Parent{
    public static void main(String[] args) {
        System.out.println("Child Method");
    }
}
/*
java Parent
Parent Method
java Child     
Child Method
 */
```
* It is method hiding but not overriding.
* It seems overriding concept applicable for static methods, but it is not overriding and it is method hiding.
Note: For static methods overloading and inheritance concepts are applicable but overriding concept is not applicable. But instead of overriding, method hiding concept is applicable.
* Inside method implementation, if we are using atleast one instance variable, then that method talks about a particular object. Hence, we should declare method as instance method.
* Inside method implementation, if we are not using any instance variable, then this method no way related to a particular object. Hence, we have to declare such type of method as static method irrespective of whether we are using static variables or not.
```java
class Student {
    String name;
    int rollno;
    int marks;
    static String cname;
    getStudentInfo() {  //instance method
        return name + "..." + marks;
    }
    getCollegeInfo() {  //static method
        return cname;
    }
    getAverage(int x, int y) {  //static method
        return x+y/2;
    }
    getCompleteInfo() { //instance method
        return name+"..."+rollno+"..."+marks+"..."cname;
    }
}
```
* For static methods, implementation should be available where as for abstract methods, implementation is not available. Hence, abstract-static combination is illegal for methods.
## synchronized modifier
* synchronized is the modifier applicable for methods and blocks but not for classes and variables.
* If multiple threads trying to operate simultaneously on the same java object then there may be a chance of data inconsistency problem. This is called race condition. we can overcome this problem by using synchronized keyword.
* If a method or block declared as synchronized then at a time, only one thread is allowed to execute that method/block and given object so that data inconsistency problem will be resolved.
* But, the main disadvantage of synchronized keyword is it increases waiting time of threads and created performance problems. Hence, if there is no specific requirement, then it is not recommended to use synchronized keyword.
* Synchronized method should compulsory contain implementation whereas abstract method does not contain any implementation. Hence, abstract-synchronized is illegal combination of modifiers for methods.

## native modifier
* native is a modifier applicable only for methods and we can not apply anywhere else.
* The methods are which are implemented in non-java (mostly C/C++) are called native methods/foreign methods.
* The main objectives of native keyword are:
1. To improve performance of the system.
2. To achieve machine level or memory level communication.
3. To use already exisiting legacy non-java code.
### Pseudocode to use native keyword in java
```java
class Main{
    static {
        System.loadLibrary("native library path");  //1. Load native libraries
    }
    public native void m1();    //2. Declare a native method
}
```
```java
class Client{
    public static void main(String[] args) {
        Native n = new Native();
        n.m1(); //3. Invoke a native method
    }
}
```
* For native methods, implementation is already available in old languages like C/C++ and we are not responsible to provide implementation. Hence, native method declaration should ends with ;.
```java
class Main{
    public native void m1() {}
}
/*
error: native methods cannot have a body
    public native void m1() {}
                       ^
 */
```
* For native methods, implementation is already available in old languages. But, for abstract methods, implementation should not be available. Hence, we can not declare native method as abstract i.e., native-abstract combination is illegal combination for methods.
* We can not declare native method as strictfp because there is no guarantee that old languages follow IEEE 754 standard. Hence, native-strictfp combination is illegal combination for methods.
* The main advantage of native keyword is performance will be improved but, the main disadvantage of native keyword is it breaks platform independent nature of java.
## transient keyword
* transient is a modifier applicable only for variables. We can use transient keyword in serialization context.
* At the time of serialization, if we don't want to save the value of a particular variable to meet security constraint then we should declare that variable as transient. At the time of serialization, JVM ignores original value of transient variable and save default value to the file. Hence, transient means not to serialize.
![alt text](<Screenshot 2026-02-09 153654.png>)

## volatile
* volatile is a modifier applicable only for variables and we can not apply anywhere else.
* If the value of a variable keep on changing by multiple threads, then there may be a chance of data inconsistency problem. We can solve this problem by using volatile modifier.
* If a variable declared as volatile then for every thread JVM will create a separate local copy. Every modification performed by the thread will takes place in local copy so that there is no effect on remaining threads.
* The main advantage of volatile keyword is we can overcome data inconsistency problem. But the main disadvantage of volatile keyword is creating and maintaining a separate copy for every thread increases complexity of programming and creates performance problems. Hence, if there is no specific requirement, it is never recommended to use volatile keyword and it is almost deprecated keyword.
* final variable means the value never changes whereas volatile variable means the value keep on changing. Hence, volatile-final is illegal combination for variables.

| Modifier | Outer Classes | Inner Classes | Methods | Variables | Blocks | Outer Interfaces | Inner Interfaces | Outer enum | Inner enum | Constructors |
|----------|---------------|---------------|---------|-----------|--------|------------------|------------------|------------|------------|--------------|
| public | Yes | Yes | Yes | Yes | No | Yes | Yes | Yes | Yes | Yes |
| private | No | Yes | Yes | Yes | No | No | Yes | No | Yes | Yes |
| protected | No | Yes | Yes | Yes | No | No | Yes | No | Yes | Yes |
| default | Yes | Yes | Yes | Yes | No | Yes | Yes | Yes | Yes | Yes |
| final | Yes | Yes | Yes | Yes | No | No | No | No | No | No |
| abstract | Yes | Yes | Yes | No | No | Yes | Yes | No | No | No |
| static | No | Yes | Yes | Yes | Yes | No | Yes | No | Yes | No |
| synchronized | No | No | Yes | No | Yes | No | No | No | No | No |
| native | No | No | Yes | No | No | No | No | No | No | No |
| strictfp | Yes | Yes | Yes | No | No | Yes | Yes | Yes | Yes | No |
| transient | No | No | No | Yes | No | No | No | No | No | No |
| volatile | No | No | No | Yes | No | No | No | No | No | No |

* The only applicable modifier for local variable is final.
* The only applicable modifiers for constructors are public, private, protected, default.
* The modifiers which are applicable only for methods is native.
* The modifiers which are applicable only for variables are volatile and transient.
* The modifiers which are applicable for classes but not for interfaces is final.
* The modifiers which are applicable for classes but not for enum are final and abstract.

# Interfaces
1. Introduction
2. Interface Declaration & Implementation
3. extends VS implements
4. Interface Methods
5. Interface Variables
6. Interface naming conflicts  
    i. Method naming conflicts  
    ii. Variable naming conflicts
7. Marker interface*
8. Adapter classes
9. Interface VS abstract class VS concrete class
10. Differences between interface and abstract class*
11. Conclusions

## Introduction
Definition 1:  
* Any service requirement specification (SRS) is considered as an interface.
Ex1: JDBC API acts as requirement specification to develop database driver. Database vendor is responsible to implement this JDBC API.
![alt text](image-2.png)
Ex2: Servlet API acts as requirement specification to develop web server. Web Server vendor is responsible to implement servlet API.
![alt text](image-3.png)
Definition 2:  
* From client point of view an interface defines the set of services what he is expecting.
* From service provider point of view an interface defines the set of services what he is offering.
* Hence, any contract between client and service provider is considered as an interface.
Ex:
* Through bank ATM GUI screen bank people are highlighting the set of services what they are offering. At the same time, the same GUI screen represents the set of services what customer is expecting. Hence, this GUI screen acts as contract between customer and bank people.
![alt text](image-4.png)
Definition 3:
* Inside interface every method is always abstract whether we are decalring or not. Hence, interface is considered as 100% pure abstract class.
Summary Definition:
* Any service requirement specification or any contract between client and service provider or 100% pure abstract class is nothing but interface.
## Interface Declaration & Implementation
* Whenever we are implementing an interface, for each and every method of that interface, we have to provide implementation. Otherwise, we have to declare class as abstract. Then, next level child class is responsible to provide implementation.
* Every interface method is always public and abstract whether we are declaring or not. Hence, whenever we are implementing an interface method, compulsory we should declare as public. Otherwise, we will get compile time error.
```java
interface Interf{
    void m1();
    void m2();
}
abstract class ServiceProvider implements Interf{
    public void m1(){
    }
}
class SubServiceProvider extends ServiceProvider{
    public void m2(){
    }
}
```
## extends VS implements
* A class can extend only one class at a time.
* An interface can extend any number of interfaces simultaneously.
```java
interface A{}
interface B{}
interface C extends A,B{
    //valid
}
```
* A class can implement any number of interfaces simultaneously.
* A class can extend another class and can implement any number of interfaces simultaneously.
```java
interface A{}
interface B{}
class C{}
class D extends C implements A,B{
    //valid
}
```
Q1. Which of the following is valid?
1. A class can extend any number of classes at a time.❌
2. A class can implement only one interface at a time.❌
3. An interface can extend only one interface at a time.❌
4. An interface can implement any number of interfaces simultaneously.❌
5. A class can extend another class or can implement an interface but not both simultaneously.❌
6. None of the above.✔

Q2. Consider the following expression "X extends Y". For which of the following possibilites of X and Y, the above expression is valid?
1. Both X and Y should be classes.❌
2. Both X and Y should be interfaces.❌
3. Both X and Y can be either classes or interfaces.✔
4. No Restrictions.❌

Q3. "X extends Y,Z" -> X,Y,Z should be interfaces

Q4. "X implements Y,Z" -> X should be class and Y,Z should be interfaces.

Q5. "X extends Y implements Z" -> X,Y should be classes and Z should be interface.
Q6. "X implements Z extends Y " -> because we have to take extends first followed by interface.

## Interface methods
* Every method present inside interface is always public and abstract whether we are declaring or not.
```java
interface Interf{
    void m1();
}
/*
public - To make this method available to every implementation class
abstract - Implementation class is responsible to provide implementation
 */
```
* Hence, inside interface the following method declarations are equal.
>* void m1();
>* public void m1();
>* abstract void m1();
>* public abstract void m1();

* As every interface method is always public and abstract, we can not declare interface method with the following modifiers:
>* private
>* protected
>* static
>* final
>* synchronized
>* strictfp
>* native

Q1. Which of the following method declarations are allowed inside interface?
>* public void m1(){}❌
>* private void m1();❌
>* protected void m1();❌
>* static void m1();❌
>* public abstract native void m1();❌
>* abstract public void m1();✔

## Interface Variables
* An interface can contain variables and main purpose of interface variable is to define requirement level constants. Every interface variable is always public static final whether we are declaring or not.
```java
interface Interf{
    int x = 10;
}
/*
public - To make this variable available to implementation class.
static - Without existing Objects also, implementation class can access this variable.
final - If one implementation class changes value then remaining implementation classes will be effected. To restrict this every interface variable is always final.
*/
```
* Hence within the interface, following variable declarations are equal.
>* int x = 10;
>* public int x = 10;
>* static int x = 10;
>* final int x = 10;
>* public static int x = 10;
>* public final int x = 10;
>* static final int x = 10;
>* public static final int x = 10;
* As every interface variable is always public static final, we can not declare with the following modifiers
>* private
>* protected
>* transient
>* volatile
* For interface variables, we should perform initialization at the time of declaration, otherwise we will get compile time error
```java
interface Interf{
    int x;
    /*
    error: = expected
    int x;
         ^
     */
}
```
Q1. Inside interface which of the following variable declarations are allowed?
>* int x;❌
>* private int x = 10;❌
>* protected int x = 10;❌
>* volatile int x = 10;❌
>* transient int x = 10;❌
>* public static int x = 10;✔
* Inside implementation class, we can access interface variables but, we can not modify values.
```java
interface Interf{
    int x = 10;
}
class Main implements Interf{
    public static void main(String[] args) {
        x = 777;
        System.out.println(x);
    }
    /*
    error: cannot assign a value to static final variable x
        x = 777;
        ^
     */
}
```
```java
interface Interf{
    int x = 10;
}
class Main implements Interf{
    public static void main(String[] args) {
        int x = 777;
        System.out.println(x);  //777
    }
}
```
## Interface naming conflicts  
### Method naming conflicts  
Case-1: If two interfaces contain some method with same signature and same return type, then in the implementation class we have to provide implementation for only one method.
```java
interface Left{
    public void m1();
}
interface Right{
    public void m1();
}
class Main implements Left,Right{
    public void m1(){
        //valid
    }
}
```
Case-2: If 2 interfaces contains a method with same name but different argument types then in the implementation class, we have to provide implementation both methods and these methods acts as overloaded methods.
```java
interface Left{
    public void m1();
}
interface Right{
    public void m1(int i);
}
class Main implements Left,Right{
    public void m1(){
        //valid
    }
    public void m1(int i){
        //valid
    }
}
```
* If 2 interfaces contains a method with same signature but different return types, then it is impossible to implement both interfaces simultaneously (if return types are not covariant).
```java
interface Left{
    public void m1();
}
interface Right{
    public int m1();
}
```
* We can not write any java class which implements both interfaces simultaneously.

Q1. Is a java class can implement any number of interfaces simultaneously?

Yes. Except a particular case. If two interfaces contains a method with same signature but different return types then it is impossible to implement both interfaces simultaneously.
### Variable naming conflicts
* 2 interfaces can contain a variable with same name and there may be a chance of variable naming conflicts. But we can solve this problem by using interface names.
```java
interface Left{
    int x = 777;
}
interface Right{
    int x = 888;
}
class Main implements Left, Right{
    public static void main(String[] args) {
        System.out.println(Left.x); //777
        System.out.println(Right.x);    //888
        System.out.println(x);
        /*
        error: reference to x is ambiguous
        System.out.println(x);
                           ^
  both variable x in Left and variable x in Right match
         */
    }
}
```
## Marker interface
* If an interface does not contain any methods and by implementing that interface if our objects will get some ability such type of interfaces are called marker interface or ability interface or tag interface.
Ex: Serializable, Clonable, RandomAccess, SingleThreadModel.
* These are marked for some ability.

Ex1: By implementing Serializable interface, our objects can be saved to the file and can travel across the network.

Ex2: By implementing clonable interface our objects are in a position to produce exactly duplicate cloned objects.

Q. Without having any methods, how the objects will get some ability in marker interfaces?
* Internally JVM is responsible to provide required ability.

Q. Why JVM is providing required ability in marker interfaces?
* To reduce the complexity of programming and to make java language as simple.

Q. Is it possible to create our own marker interface?
* Yes, but customization of JVM is required.

##  Adapter classes
* Adapter class is a simple java class that implements an interface with only empty implementation.
```java
interface X{
    m1();
    m2();
    m3();
    m4();
    m5();
}
abstract class Adapterx implements X{
    m1(){}
    m2(){}
    m3(){}
    m4(){}
    m5(){}
}
```
* If we implement an interface, for each and every method of that interace compulsory we should provide implementation whether it is required or not required.
```java
class Main implements X{
    m3(){
        ....
        ....
        ....
    }
    m1(){}
    m2(){}
    m4(){}
    m5(){}
}
```
* The problem in this approach is it increases length of the code and reduces readability. We can solve this problem by using adapter classes. Instead of implementing interface, if we extend adapter class we have to provide implementation only for required methods and we are not responsible to provide implementation for each and every method of the interface so that length of the code will be reduced.
```java
class Main extends AdapterX{
    m3() {
        ....
        ....
        ....
    }
}
class Sample extends AdapterX{
    m5(){
        ....
        ....
        ....
    }
}
class Demo extends AdapterX{
    m1(){
        ....
        ....
        ....
    }
}
```
Ex:  We can develop a servlet in the following 3 ways:
1. By implementing Servlet(I)
2. By extending GenericServlet(Abstract Class)
3. By extending HttpServlet(Abstract Class)
![alt text](image-5.png)
* If we implement Servlet interface for each and every method of that interface we should provide implementation. It increases length of the code and reduces readability.
* Instead of implementing Servlet interface directly, if we extend generic servlet we have to provide implementation only for service method and for all remaining methods, we are not required to provide implementation. Hence, more or less GenericServlet acts as adapter class for servlet interface.

Note: Marker interface and adapter classes simplifies complexity of programming and these are best utilites to the programmer and programmers life will become simple.
##  Interface VS abstract class VS concrete class
* If we don't know anything about implementation just we hace requirement specification then we should go for interface.
* Ex: Servlet
* If we are talking about implementation but not completely (partial implementation) then we should go for abstract class.
* Ex: GenericServlet, HttpServlet, etc.
* If we are talking about implementation completely and ready to provide service then we should go for concrete class.
* Ex: MyOwnServlet
![alt text](image-6.png)
## Differences between interface and abstract class
|Interface|Abstract Class|
|----------|-------------|
|If we don't know anything about implementation and just we have requirement specification then we should go for interface.|If we are talking about implementation but not completely(partial implementation) then we should go for abstract class.|
|Inside interface, every method is always public-abstract whether we are declaring or not. Hence, interface is considered as 100% pure abstract class.|Every method present inside abstract class need not be public and abstract and we can take concrete methods also.|
|As every interface method is always public and abstract and hence, we can not declare with the following modifiers: private, protected, final, static, synchronized, native and strictfp.|There are no restrictions on abstract class method modifiers.|
|Every variable present inside interface is always public static final whether we are declaring or not.|Every variable present inside abstract class need not be public static final.|
|As every interface variable is always public static final, we can not declare with the following modifiers: private, protected, volatile and transient.|There are no restrictions on abstract class variable modifiers.|
|For interface variables compulsory we should perform initialization at the time of declaration only. Otherwise, we will get compile time error.|For abstract class variables, we are not required to perform initialization at the time of declaration.|
|Inside interface, we can not declare static and instance blocks.|Inside abstract class, we can declare static and instance blocks.|
|Inside interface, we can not declare constructors.|Inside abstract class, we can declare constructor.|

## Conclusions
Q1. Anyway we can not create object for abstract class either directly or indirectly. But abstract class can contain constructor. What is the need?
* Abstract class constructor will be executed whenever we are creating child class object to perform initialization of child class object.
Approach1: Without having constructor in abstract class
```java
abstract class Person {
    String name;
    int age;
    //100 Properties
}
class Student extends Person {
    int rollno;
    Student(String name, int age/*, ...100 properties+*/, int rollno) {
        this.name = name;
        this.age = age;
        //100 lines of code
        this.rollno = rollno;
    }
}
class Teacher extends Person {
    String Subject;
    Teacher(String name, int age/*, ...100 properties+*/, String Subject) {
        this.name = name;
        this.age = age;
        //100 lines of code
        this.Subject = Subject;
    }
}
class Main {
    public static void main(String[] args) {
        Student s1 = new Student("Vasudev", 24, 21/*101 properties*/);
        Teacher t = new Teacher("Rudra", 32, "OS"/*101 properties*/);

    }
}
//More code and Code Redundancy Problems
```
Approach2: With constrctor inside abstract class.
```java
abstract class Person {
    String name;
    int age;
    //100 Properties
    Person(String name, int age/*100 properties*/) {
        this.name = name;
        this.age = age;
        //100 lines of code
    }// This constructor will work for every child object intitialization
}
class Student extends Person {
    int rollno;
    Student(String name, int age/*, ...100 properties+*/, int rollno) {
        super(name, age/*100 properties*/);
        this.rollno = rollno;
    }
}
class Teacher extends Person {
    String Subject;
    Teacher(String name, int age/*, ...100 properties+*/, String Subject) {
        super(name, age/*100 properties*/);
        this.Subject = Subject;
    }
}
class Main {
    public static void main(String[] args) {
        Student s1 = new Student("Vasudev", 24, 21/*101 properties*/);
        Teacher t = new Teacher("Rudra", 32, "OS"/*101 properties*/);

    }
}
//Less code and Code Reusability
```
Note: Either directly or indirectly, we can't create object for abstract class.

Q. Anyway we can't create objects for abstract class and interface. But, abstract class can contain constructor but interface does not contain constructor. What is the reason?
* The main purpose of constructor is to perform initialization for the instance variables.
* Abstract class can contain instance variables which are required for child object. To perform initialization of those instance variables, constructor is required for abstract class.
* But, every variable present inside interface is always public static final whether we are declaring or not and there is no chance of existing instance variable in an interface. Hence, constructor concept is not required for interface.

Whenever we are creating child class object, parent object won't be created. Just parent class constructor class will be executed for the child object purpose only.
```java
class Parent{
    Parent(){
        System.out.println(this.hashCode());    //112810359
    }
}
class Child extends Parent{
    Child(){
        System.out.println(this.hashCode());    //112810359
    }
}
class Main{
    public static void main(String[] args){
        Child child = new Child();
        System.out.println(child.hashCode());   //112810359
    }
}
```

Q. Inside interface Every method is always abstract and we can take only abstract methods in abstract class also. Then what is the difference between interface and abstract class i.e., is it possible to replace interface with abstract class?
* We can replace interface with abstract class but it is not a good programming practice. This is something like recruiting IAS officer for sweeping activity.
* If everything is abstract then it is highly recommended to go for interface but not for abstract class.

Approach1:
```java
abstract class X {
    
}
class Main extends X {
    ...
}
```
* While extending abstract class, it is not possible to extend any other class and hence, we are missing inheritance benefit. 
* In this case, object creation is costly.
```java
Test t = new Test();
//2mins
```

Approach2:
```java
interface X {

}
class Main implements X {
    ...
}
```
* While implementing interace, we can extend some other class and hence, we won't miss any inheritance benfit.
* In this case, object creation is not costly.
```java
Test t = new Test();
//2secs
```
