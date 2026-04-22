# Assertion (1.4 Version)
1. Introduction
2. assert as keyword and identifier
3. Types of assert statements
4. Various possible runtime flags
5. Appropriate and Inappropriate use of assertions
6. AssertionError

# Introduction
* A very common way of debugging is usage of System.out.println statements, but the problem with System.out.println is after fixing the bug, compulsorily we have to delete System.out.println statements.
* Otherwise, these System.out.println will be executed at runtime for every request, which creates performance problems and disturbs server logs.
* To overcome this problem, SUN people introduced the Assertions concept in the 1.4 version.
* The main advantage of Assertions when compared with System.out.println is after fixing the bug, we are not required to remove Assert statements because they won't be executed by default at runtime.
* Based on our requirement, we can enable and disable assertions, and by default, assertions are disabled.
* Hence, the main objective of assertions is to perform debugging.
* Usually, we can perform debugging in Development(dev) and Test environments, but not in the production environment.
* Hence, the Assertion concept is applicable for Development and Test environments but not for production.

# assert as keyword and identifier
* assert keyword introduced in 1.4 Version.
* Hence, from 1.4 Version onwards, we can not use assert as identifier.
* Otherwise, we will get compile time error.
```java
class Main {
    public static void main(String[] args) {
        int assert=10;
        System.out.println(assert);
    }
    /*
    error: as of release 1.4, 'assert' is a keyword, and may not be used as an identifier
    */
}
```
Q. Which of the following are valid to compile?
1. javac -source 1.2 Test.java  //valid
2. javac -source 1.3 Test.java  //valid
3. javac -source 1.4 Test.java  //invalid
4. javac -source 1.5 Test.java  //invalid

Note:
1. If we are using assert as identifier and if we are trying to compile according to old version (1.3 or lower) then the code compiles fine but with warning.
2. We can compile a Java program according to a particular version by using -source option but only upto Version 8.

# Types of assert statements
* There are 2 types of assert statements:
    1. Simple version
    2. Augmented version
## Simple Version
```java
assert(b); //b should be boolean type
```
* If b is true: Then our assumption is satisfied and hence the rest of the program will be executed normally.
* If b is false: Then our assumption fails (i.e., somewhere something goes wrong) and hence the program will be terminated abnormally by raising an AssertionError.
* Once we get an AssertionError, we will analyze the code and we can fix the problem.
```java
class Main {
    public static void main(String[] args) {
        int x = 10;
        // Some code here...
        assert (x > 10);
        // Some code here...
        System.out.println(x);
    }
}
/*
PS E:\Java-FullStack-Notes\Core Java Notes> javac Main.java
PS E:\Java-FullStack-Notes\Core Java Notes> java Main
10
PS E:\Java-FullStack-Notes\Core Java Notes> java -ea Main
Exception in thread "main" java.lang.AssertionError
*/
```
Note: By default, assert statements won't be executed because assertions are disabled by default, but we can enable assertions by using the -ea option.

## Augmented Version
* We can augment some description with AssertionError by using the augmented version.
```java
assert(b):e;
//b: Should be boolean type.
//e: Can be any type, but mostly we take String type.
```

```java
class Main {
    public static void main(String[] args) {
        int x = 10;
        // ...
        assert (x > 10) : "Here x value should be > 10 but it is not";
        // ...
        System.out.println(x);
    }
}
/*
PS E:\Java-FullStack-Notes\Core Java Notes> javac Main.java
PS E:\Java-FullStack-Notes\Core Java Notes> java Main    
10
PS E:\Java-FullStack-Notes\Core Java Notes> java -ea Main  
Exception in thread "main" java.lang.AssertionError: Here x value should be > 10 but it is not
*/
```
## Conclusion1
```java
assert (b) : e;
//e will be executed if and only if the first argument b is false i.e., if the first argument is true, then the second argument won't be evaluated at all.
```
```java
class Main {
    public static void main(String[] args) {
        int x = 10;
        // Since (x == 10) is TRUE, the second part (++x) is NOT executed
        assert (x == 10) : ++x;
        System.out.println(x);
    }
}
/*
PS E:\Java-FullStack-Notes\Core Java Notes> javac Main.java
PS E:\Java-FullStack-Notes\Core Java Notes> java Main    
10
PS E:\Java-FullStack-Notes\Core Java Notes> java -ea Main  
10
*/
```
## Conclusion2
```java
assert (b) : e;
//For the second argument we can take method call but void return type method call is not allowed. Otherwise we will get compile time error.
```
```java
class Main {
    public static void main(String[] args) {
        int x = 10;
        //Some code...
        assert (x > 10) : m1();
        //Some code...
        System.out.println(x);
    }
    public static int m1() {
        return 777;
    }
}
/*
PS E:\Java-FullStack-Notes\Core Java Notes> javac Main.java
PS E:\Java-FullStack-Notes\Core Java Notes> java Main    
10
PS E:\Java-FullStack-Notes\Core Java Notes> java -ea Main  
Exception in thread "main" java.lang.AssertionError: 777
*/
```
* If m1() method return type is void then we will get compile time error saying "'void' type not allowed here".

NOTE:
* Among 2 versions of assertions, it is recommended to use augmented version because it provides more information for debugging.

# Various possible runtime flags
1. -ea | -enableassertions
    * To enable assertions in every non-system class (our own classes).
2. -da | -disableassertions
    * To disable assertions in every non-system class.

3. -esa | -enablesystemassertions
    * To enable assertions in every system class (predefined classes).

4. -dsa | -disablesystemassertions
    * To disable assertions in every system class.

Note: We can use the above flags simultaneously, then JVM will consider these flags from left to right.
```
java -ea -esa -ea -dsa -da -esa -ea -dsa Main
```

|System|Non-System|
|---|---|
|-ea|-esa|
|-ea|-dsa|
|-da|-esa|
|-ea|-dsa|

* At the end, assertions will be enabled in every non-system class and disabled in every system class.
## Case Study
```
pack1
  |--A.class
  |--B.class
  |--pack2
       |--C.class
       |--D.class
```
* To enable assertions only in B class:
```
java -ea:pack1.B
```
* To enable assertions on both B and D classes:
```
java -ea:pack1.B -ea:pack1.pack2.D
```
* To enable assertions in every class of pack1:
```
java -ea:pack1...
```
* To enable assertions in every class of pack1 except B class:
```
java -ea:pack1... -da:pack1.B
```
* To enable assertions in every class of pack1 except pack2 classes:
```
java -ea:pack1... -da:pack1.pack2...
```
Note: We can enable and disable assertions either class wise or package wise also.

# Appropriate and Inappropriate use of assertions
* It is always inappropriate to mix programming logic with assert statements, because there is no guarantee for the execution of assert statements always at runtime.
```java
//Appropriate way to use
public void withdraw(double amount) {
    if (amount < 100)
        throw new IllegalArgumentException();
    else {
        // process request
    }
}
```
```java
//Inappropriate way
public void withdraw(double amount) {
    assert (amount >= 100);
    // process request
}
```
* While performing debugging in our program, if there is any place where the control is not allowed to reach, i.e. the best place to use assertions.
```java
class Main {
    public static void main(String[] args) {
        int x = 0;
        switch (x){ // x should be a valid month number
            case 1:
                System.out.println("JAN");
                break;
            case 2:
                System.out.println("FEB");
                break;
            // ...
            case 12:
                System.out.println("DEC");
                break;
            default:
                assert (false);
        }
    }
    /*
    PS E:\Java-FullStack-Notes\Core Java Notes> javac Main.java
    PS E:\Java-FullStack-Notes\Core Java Notes> java -ea Main
    Exception in thread "main" java.lang.AssertionError
    */
}
```
* It is always inappropriate for validating Public method arguments by using assertions because an outside person doesn't know whether assertions are enabled or disabled in our system.
* It is always appropriate for validating private method arguments by using assertions because a local person can be aware whether assertions are enabled or disabled in our system.
* It is always inappropriate for validating command-line arguments by using assertions because these are arguments to the main() method, which is public.
```java
class Main {
    int z = 5;
    public void m1(int x) {
        assert (x > 10); // —> (1) Inappropriate (Public method argument validation)
        switch (x) {
            case 10:
                System.out.println(10);
                break;
            case 11:
                System.out.println(11);
                break;
            default:
                assert (false); // —> (2) Appropriate (Unreachable code)
        }
    }
    private void m2(int x) {
        assert (x <= 10); // —> (3) Appropriate (Private method argument validation)
    }
    private void m3() {
        assert (m4()); // —> (4) Inappropriate (Mixing programming logic/side effects)
    }
    private boolean m4() {
        z = 6; // Side effect: changes the value of z
        return true;
    }
}
```

Case1
```java
class One{
    public static void main(String[] args) {
        int assert = 10;
        System.out.println(assert);
    }
}
/*
javac -source 1.3 One.java
Result: Compiles fine but with warning.
Note: In 1.3, assert was not a keyword, so it could be used as an identifier/variable name.

javac -source 1.4 One.java
Result: Compile-time Error.
Note: In 1.4, assert became a reserved keyword.
*/
```
```java
class Two{
    public static void main(String[] args) {
        int x = 10;
        assert(x>10);
    }
}
/*
javac -source 1.3 Two.java
Result: Compile-time Error.
Note: 1.3 does not recognize the assert statement syntax.

javac -source 1.4 Two.java
Result: Compiles fine without warning.
*/

Case2
```java
class Test {
    public static void main(String[] args) {
        boolean assertOn = false;
        assert (assertOn) : assertOn = true;
        if (assertOn) {
            System.out.println("assertOn");
        }
    }
    /*
    PS E:\Java-FullStack-Notes\Core Java Notes> java Main
    PS E:\Java-FullStack-Notes\Core Java Notes> java -ea Main
    Exception in thread "main" java.lang.AssertionError: true
    */
}
/*
If assertions are not enabled:
O/P: No output

If assertions are enabled:
RE: AssertionError : true
```

Case3:
```java
class Main {
    public static void main(String[] args) {
        boolean assertOn = true;
        assert (assertOn) : assertOn = false;
        if (assertOn) {
            System.out.println("assertOn");
        }
    }
    /*
    PS E:\Java-FullStack-Notes\Core Java Notes> java Main      
    assertOn
    PS E:\Java-FullStack-Notes\Core Java Notes> java -ea Main  
    assertOn
    */
}
/*
If assertions are not enabled:
O/P: assertOn

If assertions are enabled:
O/P: assertOn
*/
```

# AssertionError
* It is the child class of Error and hence it is unchecked.
* If an assert statement fails(i.e., the argument is false) then we will get AssertionError.
* Even though it is legal to catch AssertionError, it is not a good programming practice (because the debugging concept is spoiled here).
```java
class Main {
    public static void main(String[] args) {
        int x = 10;
        try {
            assert (x > 10);
        } catch (AssertionError e) {
            System.out.println("I am stupid b'z i am catching AssertionError");
        }
        System.out.println(x);
    }
}
```
Note: In the case of web applications, if we run a Java program in debug mode, assert statements will be executed automatically.


