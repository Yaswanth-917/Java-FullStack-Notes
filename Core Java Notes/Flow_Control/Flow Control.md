# Flow Control
* *Flow control describes the order in which the statements will be executed* at runtime.

![alt text](image.png)

---
# Selection Statements
## if-else
```java
if(b) { //b should be boolean type
    Action if b is true
}
else {
    Action if b is false
}
```
* The *argument to* the *if statement should be boolean* type. By mistake, *if* we are *trying to provide any other type* then, we *will get compile time error*.
```java
public class Test {
    public static void main(String[] args) {
        int x = 10;
        if (x) {
            System.out.println("Hello");
        }
        else{
            System.out.println("Hi");
        }
        /*
        error: incompatible types: int cannot be converted to boolean
        if (x) {
            ^
        */
    }
}
```
```java
public class Test {
    public static void main(String[] args) {
        int x = 10;
        if (x = 20) {
            System.out.println("Hello");
        }
        else{
            System.out.println("Hi");
        }
        /*
       error: incompatible types: int cannot be converted to boolean
        if (x = 20) {
              ^
        */
    }
}

```
```java
public class Test {
    public static void main(String[] args) {
        int x = 10;
        if (x == 20) {
            System.out.println("Hello");
        }
        else{
            System.out.println("Hi");   //Hi
        }
    }
}

```
```java
public class Test {
    public static void main(String[] args) {
        boolean b = true;
        if (b = false) {
            System.out.println("Hello");
        }
        else{
            System.out.println("Hi");   //Hi
        }
    }
}
```
```java
public class Test {
    public static void main(String[] args) {
        boolean b = false;
        if (b == false) {
            System.out.println("Hello");    //Hello
        }
        else{
            System.out.println("Hi");
        }
    }
}
```
* "*else*" part and *curly braces*({}) are *optional*. *Without curly braces*{}, *only one statement* is *allowed* under if *which should not be declarative statement*.
```java
public class Test {
    public static void main(String[] args) {
        if(true)
            System.out.println("Hello");    //Hello
    }
}
```
```java
public class Test {
    public static void main(String[] args) {
        if(true);
    }
}
```
```java
public class Test {
    public static void main(String[] args) {
        if(true)
            int x = 10;
        /*
        error: variable declaration not allowed here
            int x = 10;
                ^
        */
    }
}
```
```java
public class Test {
    public static void main(String[] args) {
        if(true)
        {
            int x = 10;
        }
    }
}
```
* *Semicolon*(;) is a *valid java statement* which is also *known as empty statement*.
* There is *no dangling else problem in java*. *Every else* is *mapped to the nearest if statment*.
```java
public class Test {
    public static void main(String[] args) {
        if(true)
            if (false) 
                System.out.println("Hello");
        else
            System.out.println("Hi");   //Hi
    }
}
```
## switch
* If several options are available, then it is not recommended to use nested if-else. Because, it reduces readability.
* To handle this requirement, we should go for switch statement.
```java
switch(x){
    case 1:
        Action-1;
        break;
    case 2:
        Action-2;
        break;
    .
    .
    .
    case n:
        Action-n;
        break;
    default:
        default Action
}
```
* The allowed argument types for the switch statement are byte, short, char, int until 1.4 version. But, from 1.5 version onwards, corresponding wrapper classes and enum type also allowed. From 1.7 version onwards, String type also allowed.

|Version 1.4|Version 1.5|Version 1.7|
|-----------|-----------|-----------|
|byte|Byte|
|short|Short|
|char|Character|String|
|int|Integer|
||enum||
* Curly braces({}) are mandatory. Except switch, everywhere curly braces({}) are optional.
* Both case and default are optional i.r., an empty switch statement is a valid java syntax.
```java
public class Temp {
    public static void main(String[] args) {
        int x = 10;
        switch (x) {
            //valid
        }
    }
}
```
* Inside switch, every statement should be under some case or default i.e., independent statements are not allowed inside switch. Otherwise, we will get compile time error.
```java
public class Temp {
    public static void main(String[] args) {
        int x = 10;
        switch (x) {
            System.out.println("Hello");
            /*
            error: case, default, or '}' expected
            System.out.println("Hello");
            */
        }
    }
}
```
* Every case label should be compile time constant i.e., constant expression.
```java
public class Temp {
    public static void main(String[] args) {
        int x = 10;
        int y = 20;
        switch (x) {
            case 10: System.out.println(10);
            break;
            case y:System.out.println(20);
            break;
            /*
            error: constant expression required
            case y:System.out.println(20);
                 ^
            */
        }
    }
}
```
* If we declare y as final, then we won't get any compile time error.
```java
public class Temp {
    public static void main(String[] args) {
        int x = 10;
        final int y = 20;
        switch (x) {
            case 10: System.out.println(10);
            break;
            case y:System.out.println(20);
            break;
        }
    }
}
```
* Both switch argument and case label can be expressions. But, case label should be constant expression.
```java
public class Temp {
    public static void main(String[] args) {
        int x = 10;
        switch (x+1) {
            case 10: System.out.println(10);
            break;
            case 10+20+30:System.out.println(60);
            break;
        }
    }
}
```
* Every case label should be in the range of switch argument type. Otherwise, we will get compile time error.
```java
public class Temp {
    public static void main(String[] args) {
        byte b = 10;
        switch (b) {
            case 10: System.out.println(10);
            break;
            case 100: System.out.println(100);
            break;
            case 1000: System.out.println(1000);
            /*
            error: incompatible types: possible lossy conversion from int to byte
            case 1000: System.out.println(1000);
                 ^
            */
        }
    }
}
```
```java
public class Temp {
    public static void main(String[] args) {
        byte b = 10;
        switch (b+1) {  //int
            case 10: System.out.println(10);
            break;
            case 100: System.out.println(100);
            break;
            case 1000: System.out.println(1000);
        }
    }
}
```
* Duplicate case labels are not allowed. Otherwise, we will get compile time error.
```java
public class Temp {
    public static void main(String[] args) {
        int x = 10;
        switch (x) {
            case 97: System.out.println(97);
            break;
            case 98:System.out.println(98);
            break;
            case 99: System.out.println(99);
            break;
            case 'a':System.out.println('a');
            /*
            error: duplicate case label
            case 'a':System.out.println('a');
            ^
            */
        }
    }
}
```
* Case label should be constant expression, the value should be in the range of switch argument type and duplicate case labels are not allowed.
### Fall-Through inside the switch
* Within the switch, if any case is matched from that case onwards, all statements will be executed until break or end of the switch. This is called fall-through inside the switch.
* The main advantage of fall through inside the switch is we can define common action for multiple cases (code reusability).
```java
public class Temp {
    public static void main(String[] args) {
        int x = 2;
        switch (x) {
            case 1:
            case 2:
            case 3: System.out.println("Q4");
            break;
            case 4:
            case 5:
            case 6: System.out.println("Q1");
            break;
            case 7:
            case 8:
            case 9: System.out.println("Q2");
            break;
            case 10:
            case 11:
            case 12: System.out.println("Q3");
            break;
        }
    }
}
```
```java
public class Temp {
    public static void main(String[] args) {
        switch (x) {
            case 0:System.out.println(0);
            /*
            if(x=0)
            0
            1
            */
            case 1:System.out.println(1);
            break;
            /*
            if(x=1)
            1
            */
            case 2:System.out.println(2);
            /*
            if(x=2)
            2
            def
            */
            default:System.out.println("def");
            /*
            if(x=3)
            def
            */
        }
    }
}
```
### default case
* Within the switch, we can take default case atmost once.
* Default case will be executed if and only if there is no case matched.
* Within the switch, we can write default case anywhere but it is recommended to write as last case.
```java
public class Temp {
    public static void main(String[] args) {
        switch (x) {
            default:System.out.println("def");
            /*
            if(x=3)
            def
            0
            */
            case 0:System.out.println(0);
            break;
            /*
            if(x=0)
            0
            */
            case 1:System.out.println(1);
            break;
            /*
            if(x=1)
            1
            2
            */
            case 2:System.out.println(2);
            /*
            if(x=2)
            2
            */
            
        }
    }
}
```

# Iterative Statements
## while()
* If we don't know number of iterations in advance then we should go for while loop.
```java
while (rs.next()) {
...
}
```
```java
while (e.hasMoreElements()) {
...
}
```
```java
while (itr.hasNext()) {
...
}
```
Syntax:
```java
while (b) { //should be boolean type
action
}
```
* The argument should be boolean type, if we are trying to provide any other type then we will get compile time error.
```java
public class Temp {
    public static void main(String[] args) {
        while (1) {
            System.out.println("Hello");
            /*
            error: incompatible types: int cannot be converted to boolean
                while (1) {
                       ^
            */
        }
    }
}
```
* Curly braces are optional and without curly braces, we can take only one statement under while which should not be declarative statement.
```java
public class Temp {
    public static void main(String[] args) {
        while (true)
            System.out.println("Hello");    //valid
    }
}
```
```java
public class Temp {
    public static void main(String[] args) {
        while (true);    //valid
    }
}
```
```java
public class Temp {
    public static void main(String[] args) {
        while (true){
            int x = 10; //valid
        }
    }
}
```
```java
public class Temp {
    public static void main(String[] args) {
        while (true)
            int x = 10; //invalid
    }
}
```

```java
public class Temp {
    public static void main(String[] args) {
        while (true){
            System.out.println("Hello");
        }
        System.out.println("Hi");
        /*
        error: unreachable statement
        System.out.println("Hi");
        ^
        */
    }
}
```
```java
public class Temp {
    public static void main(String[] args) {
        while (false){
            System.out.println("Hello");
            /*
            error: unreachable statement
            while (false){
                         ^
            */
        }
        System.out.println("Hi");
    }
}
```
```java
public class Temp {
    public static void main(String[] args) {
        int a = 10, b = 20;
        while (a<b){
            System.out.println("Hello");
            /*
            Hello
            Hello
            Hello
            ....
            */
        }
        System.out.println("Hi");
    }
}
```
```java
public class Temp {
    public static void main(String[] args) {
        int a = 10, b = 20;
        while (a>b){
            System.out.println("Hello");
        }
        System.out.println("Hi");   //Hi
    }
}
```
```java
public class Temp {
    public static void main(String[] args) {
        final int a = 10, b = 20;
        while (a<b){
            System.out.println("Hello");
        }
        System.out.println("Hi");
        /*
        error: unreachable statement
        System.out.println("Hi");
        ^
        */
    }
}
```
```java
public class Temp {
    public static void main(String[] args) {
        final int a = 10, b = 20;
        while (a>b){
            System.out.println("Hello");
            /*
            error: unreachable statement
            while (a>b){
                       ^
            */
        }
        System.out.println("Hi");
    }
}
```
Note:
* Every final variable will be replaced by the value at compile time only.
```java
public class Temp {
    public static void main(String[] args) {
        final int a = 10;
        int b = 20;
        System.out.println(a);
        System.out.println(b);
        /*
        After compilation
        System.out.println(10);
        System.out.println(b);
        */
    }
}
```
* If every argument is a final variable (compile time constant) then that operation should be performed at compile time only.
```java
public class Temp {
    public static void main(String[] args) {
        final int a = 10, b = 20;
        int c = 20;
        System.out.println(a+b);
        System.out.println(a+c);
        System.out.println(a<b);
        System.out.println(a<c);
        /*
        After compilation
        System.out.println(30);
        System.out.println(10+c);
        System.out.println(true);
        System.out.println(10<c);
        */
    }
}
```
## do-while()
* If we want to execute loop body atleast once, then we should go for do while.
Syntax:
```java
public class Temp {
    public static void main(String[] args) {
        do {
            body
        } while (condition);    //condition should be boolean and ";" should be mandatory
    }
}
```
* Curly braces are optional and without curly braces, we can take only one statement between do and while which should not be declarative statement.
```java
public class Temp {
    public static void main(String[] args) {
        do
            System.out.println("Hello");
        while (true);   //valid
    }
}
```
```java
public class Temp {
    public static void main(String[] args) {
        do;
        while (true); //valid
    }   
}
```
```java
public class Temp {
    public static void main(String[] args) {
        do
            int x = 10;
        while (true); //invalid
    }   
}
```
```java
public class Temp {
    public static void main(String[] args) {
        do {
            int x = 10;
        } while (true); // valid
    }
}
```
```java
public class Temp {
    public static void main(String[] args) {
        do
        while (true); //invalid
    }   
}
```
```java
public class Temp {
    public static void main(String[] args) {
        do while (true) 
            System.out.println("Hello");
        while (false);
        /*
        Hello
        Hello
        Hello
        ...
        */
    }   
}
```
```java
public class Temp {
    public static void main(String[] args) {
        do {
            System.out.println("Hello");
        } while (true);
        System.out.println("Hi");
        /*
        error: unreachable statement
        System.out.println("Hi");
        ^
        */
    }
}
```
```java
public class Temp {
    public static void main(String[] args) {
        do {
            System.out.println("Hello");
        } while (false);
        System.out.println("Hi");
        /*
        Hello
        Hi
        */
    }
}
```
```java
public class Temp {
    public static void main(String[] args) {
        int a = 10, b = 20;
        do {
            System.out.println("Hello");
        } while (a<b);
        System.out.println("Hi");
        /*
        Hello
        Hello
        Hello
        ...
        */
    }
}
```
```java
public class Temp {
    public static void main(String[] args) {
        int a = 10, b = 20;
        do {
            System.out.println("Hello");
        } while (a>b);
        System.out.println("Hi");
        /*
        Hello
        Hi
        ...
        */
    }
}
```
```java
public class Temp {
    public static void main(String[] args) {
        final int a = 10, b = 20;
        do {
            System.out.println("Hello");
        } while (a<b);
        System.out.println("Hi");
        /*
        error: unreachable statement
        System.out.println("Hi");
        ^
        */
    }
}
```
```java
public class Temp {
    public static void main(String[] args) {
        final int a = 10, b = 20;
        do {
            System.out.println("Hello");
        } while (a>b);
        System.out.println("Hi");
        /*
        Hello
        Hi
        */
    }
}
```
## for loop
* for loop is the most commonly used loop in java.
* If we know number of iterations in advance then for loop is the best choice.

Syntax:
```java
for (initialization_section(1);conditional_check(2)(5)(8);increment_decrement_section(4)(7)) {
    loop body; (3)(6)(9)
}
```
* Curly braces are optional and without curly braces, we can take only one statement under for loop, which should not be declarative statement.
```java
public class Temp {
    public static void main(String[] args) {
        for (int i = 0; true; i++) {
            System.out.println("Hello");    //valid
        }
    }
}
```
```java
public class Temp {
    public static void main(String[] args) {
        for (int i = 0; i<10; i++); //valid
    }
}
```
```java
public class Temp {
    public static void main(String[] args) {
        for (int i = 0; i<10; i++)
            int x = 10; //invalid
    }
}
```
### Intialization Section
* This part will be executed only once in loop life cycle.
* Here, we can declare and initialize local variables of for loop.
* Here, we can declare any number of variables but should be of the same type. By mistake, if we are trying to declare different data type variables, then we will get compile time error.
```java
int i = 0, j = 0;               //valid
int i = 0, String s = "rudra";  //invalid
int i = 0, int j = 0;           //invalid
```
* In the initialization section, we can take any valid java statement including System.out.println().
```java
public class Temp {
    public static void main(String[] args) {
        int i = 0;
        for (System.out.println("R u Sleeping"); i<3; i++) {
            System.out.println("No U r sleeping");
            /*
            R u Sleeping
            No U r sleeping
            No U r sleeping
            No U r sleeping
            */
        }
    }
}
```

### Conditional Check
* Here, we can take any valid java expression but should be of the type boolean.
* This part is optional and if we are not taking anything, then compiler will always place true.
### Increment or Decrement Section
* In the increment or decrement section, we can take any valid java statement including System.out.println().
```java
public class Temp {
    public static void main(String[] args) {
        int i = 0;
        for (System.out.println("Hi"); i < 3; System.out.println("Hello")) {
            i++;
            /*
            Hi
            Hello
            Hello
            Hello
            */
        }
    }
}
```
* All three parts of for loop are independent of each other and optional.
```java
public class Temp {
    public static void main(String[] args) {
        for (;;) {
            System.out.println("Hello");
            /*
            Hello
            Hello
            Hello
            ....
            */
        }   //Infinite Loops
    }
}
```
```java
public class Temp {
    public static void main(String[] args) {
        for (;;);
        /*
        ....
        */
    }//Infinite Loops
}
```
```java
public class Temp {
    public static void main(String[] args) {
        for (int i = 0; true; i++) {
            System.out.println("Hello");
        }
        System.out.println("Hi");
        /*
        error: unreachable statement
        System.out.println("Hi");
        ^
        */
    }
}
```
```java
public class Temp {
    public static void main(String[] args) {
        for (int i = 0; false; i++) {
            System.out.println("Hello");
            /*
            error: unreachable statement
            for (int i = 0; false; i++) {
                                        ^
            */
        }
        System.out.println("Hi");
    }
}
```
```java
public class Temp {
    public static void main(String[] args) {
        for (int i = 0; ; i++) {
            System.out.println("Hello");
        }
        System.out.println("Hi");
        /*
        error: unreachable statement
        System.out.println("Hi");
        ^
        */
    }
}
```
```java
public class Temp {
    public static void main(String[] args) {
        int a = 10, b = 20;
        for (int i = 0; a<b; i++) {
            System.out.println("Hello");
            /*
            Hello
            Hello
            Hello
            ...
            */
        }
        System.out.println("Hi");
    }
}
```
```java
public class Temp {
    public static void main(String[] args) {
        int a = 10, b = 20;
        for (int i = 0; a>b; i++) {
            System.out.println("Hello");
        }
        System.out.println("Hi");   //Hi
    }
}
```
```java
public class Temp {
    public static void main(String[] args) {
        final int a = 10, b = 20;
        for (int i = 0; a<b; i++) {
            System.out.println("Hello");
        }
        System.out.println("Hi");
        /*
        error: unreachable statement
        System.out.println("Hi");
        ^
        */
    }
}
```
```java
public class Temp {
    public static void main(String[] args) {
        final int a = 10, b = 20;
        for (int i = 0; a>b; i++) {
            System.out.println("Hello");
            /*
            error: unreachable statement
            for (int i = 0; a>b; i++) {
                                      ^
            */
        }
        System.out.println("Hi");
    }
}
```

## for-each loop (Enhanced for loop)
* Introduced in 1.5 version.
* It is specially designed loop to retrieve elements of arrays and collections.
* To print elements of 1D array
```java
//Normal for loop
public class Temp {
    public static void main(String[] args) {
        for (int i = 0; i < x.length; i++) {
            System.out.println(x[i]);
        }
    }
}
```
```java
//Enhanced for loop
public class Temp {
    public static void main(String[] args) {
        for (int x1 : x) {
            System.out.println(x1);
        }
    }
}
```
* To prints elements of 2D Array
```java
//Normal for loop
public class Temp {
    public static void main(String[] args) {
        for (int i = 0; i < x.length; i++) {
            for (int j = 0; j < x[i].length; j++) {
                System.out.println(x[i][j]);
            }
        }
    }
}
```
```java
//Enhanced for loop
public class Temp {
    public static void main(String[] args) {
        for (int[] x1 : x) {
            for (int x2 : x1) {
                System.out.println(x2);
            }
        }
    }
}
```
* To prints elements of 3D Array
```java
//Enhanced for loop
public class Temp {
    public static void main(String[] args) {
        for (int[][] x1 : x) {
            for (int[] x2 : x1) {
                for (int x3 : x2) {
                    System.out.println(x3);
                }
            }
        }
    }
}
```
* for-each loop is the best choice to retrieve elements of arrays and collections. But, it's limitation is, it is applicable only for arrays and collections and it is not a general purpose loop.
* By using normal for loop, we can print array elements either in original order or in reverse order. But, by using for each-loop, we can print array elements only in original order but not in reverse order.
### Iterable(I)
```java
for(eachitem x:target->(Array/Collection)->(Iterable Object)){
    ...
}
```
* The target element in for-each loop should be iterabel object.
* An object is said to be iterable if and only if corresponding class implements java.lang.iterable.
* Iterable interface introduced in 1.5 version and it contains only one method which is iterator "public Iterator iterator()".
* All array related classes and collection implemented classes already implement iterable interface. Being a programmer, we are not required to do anything. Just, we should aware the point.
### Differences Between Iterator and Iterable

|Iterator|Iterable|
|--------|--------|
|It is related to collections.|It is related to for-each loop.|
|We can use to retrieve the elements of collection one by one.|The target element in for-each loop should be iterable.|
|Present in java.util package|Present in java.lang package|
|It contains 3 methods which are hasnext(), next(),remove()|It contain 1 method which is iterator()|

# Transfer Statements
## break
* We can use break statement in the following places:
1. Inside switch to stop fall-through
```java
public class Temp {
    public static void main(String[] args) {
        int x = 0;
        switch (x) {
            case 0:
                System.out.println(0);  //0
            case 1:
                System.out.println(1);  //1
                break;
            case 2:
                System.out.println(2);
            default:
                System.out.println("def");
        }
    }
}
```
2. Inside loops to break execution based on some condition
```java
public class Temp {
    public static void main(String[] args) {
        for (int i = 0; i < 10; i++) {
            if (i==5)
                break;
            System.out.println(i);
            /*
            0
            1
            2
            3
            4
            */
        }
    }
}
```
3. Inside the Labeled blocks to break block execution based on some condition.
```java
public class Temp {
    public static void main(String[] args) {
        int x = 10;
        l1:{
            System.out.println("begin");
            if (x==10) 
                break l1;
            System.out.println("end");
        }
        System.out.println("Hello");
        /*
        begin
        Hello
        */
    }
}
```
* These are the only places where we can use break statement. If we are using anywhere else we will get compile time error saying break outside switch or loop.
```java
public class Temp {
    public static void main(String[] args) {
        int x = 10;
        if (x==10)
            break;
        System.out.println("Hello");
        /*
        error: break outside switch or loop
            break;
            ^
        */
    }
}
```

## continue
* We can use continue statment inside loops to skip current iteration and continue for the next iteration.
```java
public class Temp {
    public static void main(String[] args) {
        for (int i = 0; i < 10; i++) {
            if(i%2==0)
                continue;
            System.out.println(i);
            /*
            1
            3
            5
            7
            9
            */
        }
    }
}
```
* We can use continue statement only inside loops. If we are using anywhere else, we will get compile time error saying continue outside of loop.
```java
public class Temp {
    public static void main(String[] args) {
        int x = 10;
        if (x==10)
            continue;
        System.out.println("Hello");
        /*
        error: continue outside of loop
            continue;
            ^
        */
    }
}
```
## labeled break and continue
* We can use labeled break and continue to break or continue a particular loop in nested loops.
```java
public class Temp {
    public static void main(String[] args) {
        l1: for (int i = 0; i < 3; i++) {
            for (int j = 0; j < 3; j++) {
                if (i == j)
                    continue l1;
                System.out.println(i + "..." + j);
                /*
                break
                1...0
                2...0
                2...1
                */
                /*
                break l1
                */
                /*
                continue
                0...1
                0...2
                1...0
                1...2
                2...0
                2...1
                */
               /*
               continue l1
               1...0
               2...0
               2...1
               */
            }
        }
    }
}
```
## do-while vs continue
```java
public class Temp {
    public static void main(String[] args) {
        int x = 0;
        do {
            x++;
            System.out.println(x);
            if(++x<5)
                continue;
            x++;
            System.out.println(x);
        } while (++x<10);
        /*
        1
        4
        6
        8
        10
        */
    }
}
```