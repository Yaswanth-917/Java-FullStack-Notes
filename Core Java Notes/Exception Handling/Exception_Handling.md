1. Introduction
2. Runtime Stack Mechanism
3. Default Exception Handling In Java
4. Exception Hierarchy
5. Customized Exception Handling By Using try catch
6. Control Flow In try catch
7. Methods To Print Exception Information
8. try With Multiple catch Blocks
9. finally Block
10. Difference Between final, finally, finalize
11. Control Flow In try-catch-finally
12. Control Flow In Nested try-catch-finally
13. Various Possible Combinations Of try catch finally
14. throw Keyword
15. throws Keyword
16. Exception Handling Keywords Summary
17. Various Possible Compile Time Errors In Exception Handling
18. Customized or User Defined Exceptions
19. Top-10 Exceptions
20. 1.7 Version Enhancements
21. Exception Propagation
22. Rethrowing an Exception

# Introduction
* An unexpected unwanted event that disturbs normal flow of the program is called Exception.  
Ex: TyrePuncturedException, SleepingException, FileNotFoundException, etc.
* It is highly recommended to handle exceptions
* The main objective of Exception Handling is graceful termination of the program.
* Exception Handling does not mean repairing an exception. We have to provide alternative way to continue rest of the program normally is the concept of exception handling.
* For example, our programming requirement is to read data from remote file locating at london. At runtime, if london file is not available, our program should not be terminated abnormally. We have to provide some local file to continue rest of the program normally. This way of defining alternative is nothing but exception handling.
```java
try{
    //Read data from remote file locating in london
}
catch (FileNotFoundException e){
    //Use local file & continue rest of the program normally
}
```
# Runtime Stack Mechanism
* For every thread JVM will create a runtime stack.
* Each and every method call performed by the thread will be stored in the corresponding stack.
* Each entry in the stack is called Stack Frame/ Activation Record.
* After completing every method call, the corresponding entry from the stack will be removed.
* After completing all method calls, the stack will become empty and that empty stack will be destroyed by JVm just before terminating the thread.
```java
class Main{
    public static void main(String[] args){
        doStuff();
    }
    public static void doStuff(){
        domoreStuff();
    }
    public static void domoreStuff(){
        System.out.println("Hello World");
    }
}
```
![alt text](image.png)
# Default Exception Handler
* Inside a method, if any exception occurs the method in which it is raised is responsible to create exception object by including the following information.
1. Name of Exception
2. Description of Exception
3. Location at which exception occurs (Stack Trace)
* After creating exception object, method hand overs the object to the JVM.
* JVM will check whether the method contains any exception handling code or not. If the method does not contain exception handling code then JVM terminates that method abnormally and remove the corresponding entry from the stack.
* Then JVM identifies caller method and checks whether caller method contains any handling code or not.
* If the caller method does not contain handling code then JVM terminates that caller method also abnormally and removes corresponding entry from the stack. This process will be continued until main method and if the main method also does not contain handling code then JVM terminates main method also abnormally and removes corresponding entry from the stack.
* Then JVM handovers responsibility of the exception handling to default exception handler which is the part of the JVM.
* Default Exception Handler prints exception information in the following format and terminates program abnormally.
```java
Exception in thread "xxx" Name of Exception: Description
                   Stack Trace
```
```java
class Main{
    public static void main(String[] args){
        doStuff();
    }
    public static void doStuff(){
        domoreStuff();
    }
    public static void domoreStuff(){
        System.out.println(10/0);
    }
    /*
    Exception in thread "main" java.lang.ArithmeticException: / by zero
	at Main.domoreStuff(Main.java:9)
	at Main.doStuff(Main.java:6)
	at Main.main(Main.java:3)
     */
}
```
```java
class Main{
    public static void main(String[] args){
        doStuff();
        System.out.println(10/0);
    }
    public static void doStuff(){
        domoreStuff();
        System.out.println("Hi World");
    }
    public static void domoreStuff(){
        System.out.println("Hello World");
    }
    /*
    Hello World
    Hi World
    Exception in thread "main" java.lang.ArithmeticException: / by zero
    	at Main.main(Main.java:4)
     */
}
```
Note:
* In a program, if atleast one method terminates abnormally then the program termination is abnormal termination. If all methods terminated normally then only program termination is normal termination.
* Default exception handler can handle only one exception at a time and that is the most recently raised exception.
```java
class Main {
    public static void main(String[] args) {
        try{
            System.out.println(10/0);
        }
        catch(ArithmeticException e){
            System.out.println(10/0);
        }
        finally{
            String s=null;
            System.out.println(s.length());
        }
        /*
        Exception in thread "main" java.lang.NullPointerException: Cannot invoke "String.length()" because "s" is null
	at Main.main(Main.java:11)
         */
    }
}
```
# Exception Hierarchy
* Throwable class acts as a root for java exception hierarchy.
* Throwable class defines 2 child classes:
1. Exception
2. Error
## Exception
* Most of the cases exceptions are caused by our program and these are recoverable.
* For example, if our program requirement is to read data from remote file locating at london. At runtime, if remote file is not available, then we will get runtime exception saying FileNotFoundException. If FileNotFoundException occurs, we can provide local file and continue rest of the program normally.
```java
try{
    Read data from remote file locating at london.
}
catch(FileNotFoundException e){
    Use local file and continue rest of the program normally.
}
```
## Error
* Most of the cases errors are not caused by our program and these are due to lack of system resources and these are non-recoverable.
* If OutOfMemoryError occurs being a programmer we can't do anything and the program will be terminated abnormally.System Admin or Server Admin is responsible to raise/increase heap memory.
![alt text](image-1.png)

# Checked Exception Vs Unchecked Exception
* The exceptions which are checked by the compiler for smooth execution of the program at runtime, are called checked exceptions.
* Ex: HallTicketMissingException, PenNotWorkingException, FileNotFoundException.
* In our program, if there is a chance of rising checked exception then compulsory we should handle that checked exception (Either by try-catch or by throws keyword), otherwise we will get compile time error.
* The exceptions which are not checked by the compiler whether programmer handling or not are called unchecked exceptions.
* Ex: BombBlastException, ArithmeticException, NullPointerException
Note:
* RuntimeException and its child classes, Error and its child classes are unchecked and all the remaining are considered as checked exceptions.
* Whether exception is checked or unchecked compulsory it should occurs at runtime only and there is no chance of occurring any exception at compile time.
# Fully Checked Vs Partially Checked
* A checked exception is said to be fully checked if and only if all its child classes are also checked.
* Ex: IOException, InterruptedException
* A checked exception is said to be partially checked if and only if some of its child classes are unchecked.
* Ex: Exception, Throwable
Note: The only possible partially checked exceptions in java are Throwable, Exception.

Q1. Describe behavior of following exceptions.
1. RuntimeException-----unchecked
2. Error-----unchecked
3. IOException-----fully checked
4. Exception-----partially checked
5. InterruptedException-----fully checked
6. Throwable------partially checked
7. ArithmeticException ----- unchecked
8. NullPointerException ------ unchecked
9. FileNotFoundException ----- fully checked

# Customized Exception Handling By Using try-catch
* It is highly recommended to handle exceptions.
* The code which may raise exception is called risky code and we have to define that code inside try block and corresponding handling code we have to define inside catch block.
```java
try{
    Risky code
}
catch(Exception e){
    Handling code
}
```
```java
/*Without try-catch*/
class Main{
    public static void main(String[] args){
        System.out.println("Stmt1");
        System.out.println(10/0);
        System.out.println("Stmt3");
    }
    /*
    Stmt1
    Exception in thread "main" java.lang.ArithmeticException: / by zero
    	at Main.main(Main.java:4)
     */
}
```
```java
/*With try-catch*/
class Main{
    public static void main(String[] args){
        System.out.println("Stmt1");
        try{
            System.out.println(10/0);
        }
        catch(ArithmeticException e){
            System.out.println(10/2);
        }
        System.out.println("Stmt3");
    }
    /*
    Stmt1
    5
    Stmt3
     */
}
```
# Control Flow In try-catch
```java
try{
    statement1;
    statement2;
    statement3;
}
catch(X e) {
    statement4;
}
statement5;
```
* Case 1: If there is no exception, then execution will be 1, 2, 3, 5 normal termination.
* Case 2: If an exception raised at statement 2 and corresponding catch block matched, then execution will be 1, 4, 5 normal termination.
* Case 3: If an exception raised at statement 2 but the corresponding catch block not matched, then execution will be 1 followed by abnormal termination.
* Case 4: If an exception raised at statement 4 or statement 5 then it's always abnormal termination of the program.
Note:
* Within the try block if anywhere an exception raised then rest of the try block won't be executed even though we handled that exception. Hence we have to place/take only risk code inside try block and length of the try block should be as less as possible.
* There may be a chance of raising an exception inside catch and finally blocks also in addition to try block.
* If any statement which raises an exception and it is not part of any try block then it is always abnormal termination of the program.
# Methods To Print Exception Information
* Throwable class defines the following methods to print exception information to the console.

|Method|Printable Format|
|-------|-------|
|printStackTrace()|Name of the Exception: Description of Exception + Stack Trace|
|toString()|Name of the Exception: Description of Exception|
|getMessage()|Description|
```java
class Main{
    public static void main(String[] args){
        try{
            System.out.println(10/0);
        }
        catch(ArithmeticException e){
            e.printStackTrace();
            /*
            java.lang.ArithmeticException: / by zero
	            at Main.main(Main.java:4)
             */
            System.out.println(e.toString());
            /*
            java.lang.ArithmeticException: / by zero
             */
            System.out.println(e.getMessage());
            /*
            / by zero
             */
        }
    }
}
```
Note: Default exception handler internally uses printStackTrace() method to print exception information to the console.
# try With Multiple catch Blocks
* The way of handling an exception is varied from exception to exception. Hence for every exception type it is recommended to take a separate catch block.
* That is try with multiple catch blocks is possible and recommended to use.
```java
/*Worst Programming Practice*/
try{
    //Risky Code
}
catch(Exception e){
    //Default Handler
}
```
```java
/*Best Programming Practice*/
try{
    //Risky Code
}
catch(FileNotFoundException e){
    //use local file
}
catch(ArithmeticException e){
    //perform these Arithmetic operations
}
catch(SQLException e){
    //don't use oracle db, use mysqldb
}
catch(Exception e){
    //default handler
}
```
* If try with multiple catch blocks present then order of catch blocks is very important. It should be from child to parent by mistake if we are taking from parent to child then we will get Compile time error saying "exception xxx has already been caught".
```java
class Main {
    public static void main(String[] args) {
        try {
            System.out.println(10/0);
        }
        catch (Exception e) {
            e.printStackTrace();
        }
        catch (ArithmeticException e) {
            e.printStackTrace();
        }
        /*
        java: exception java.lang.ArithmeticException has already been caught
         */
    }
}
```
```java
class Main {
    public static void main(String[] args) {
        try {
            System.out.println(10/0);
        }
        catch (ArithmeticException e) {
            e.printStackTrace();
        }
        catch (Exception e) {
            e.printStackTrace();
        }
        /*
        java.lang.ArithmeticException: / by zero
	        at Main.main(Main.java:4)
         */
    }
}
```
* We can not declare two catch blocks for the same Exception, otherwise we will get compile time error.
```java
class Main {
    public static void main(String[] args) {
        try {
            System.out.println(10/0);
        }
        catch (ArithmeticException e) {
            e.printStackTrace();
        }
        catch (ArithmeticException e) {
            e.printStackTrace();
        }
        /*
        java: exception java.lang.ArithmeticException has already been caught
         */
    }
}
```
# finally Block
* It is not recommended to take clean up code inside try block because there is no guarantee for the execution of every statement inside a try.
* It is not recommended to place clean up code inside catch block because if there is no exception then catch block won't be executed.
* We require some place to maintain clean up code which should be executed always irrespective of whether exception raised or not raised and whether handled or not handled. Such type of best place is nothing but finally block.
* Hence the main objective of finally block is to maintain cleanup code.
```java
try{
    //risky code
}
catch(x e){
    //handling code
}
finally{
    //cleanup code
}
```
* The speciality of finally block is it will be executed always irrespective of whether the exception raised or not raised and whether handled or not handled.
Case 1: If there is no Exception
```java
class Test{
    public static void main(String[] args){
        try{
            System.out.println("try block executed");
        }
        catch(ArithmeticException e){
            System.out.println("catch block executed");
        }
        finally{
            System.out.println("finally block executed");
        }
        /*
        try block executed
        finally block executed
         */
    }
}
```
Case 2: If an exception raised but the corresponding catch
block matched
```java
class Test{
    public static void main(String[] args){
        try{
            System.out.println("try block executed");
            System.out.println(10/0);
        }
        catch (ArithmeticException e){
            System.out.println("catch block executed");
        }
        finally{
            System.out.println("finally block executed");
        }
        /*
        try block executed
        catch block executed
        finally block executed
         */
    }
}
```
Case 3: If an exception raised but the corresponding catch
block not matched
```java
class Test{
    public static void main(String[] args){
        try{
            System.out.println("try block executed");
            System.out.println(10/0);
        }
        catch (NullPointerException e){
            System.out.println("catch block executed");
        }
        finally{
            System.out.println("finally block executed");
        }
        /*
        try block executed
        finally block executed
        Exception in thread "main" java.lang.ArithmeticException: / by zero
        	at Test.main(Main.java:5)
         */
    }
}
```
## return Vs finally
* Even though return statement present in try or catch blocks first finally will be executed and after that only return statement will be considered. i.e finally block dominates return statement.
```java
class Test{
    public static void main(String[] args){
        try{
            System.out.println("try block executed");
            return;
        }
        catch (ArithmeticException e){
            System.out.println("catch block executed");
        }
        finally{
            System.out.println("finally block executed");
        }
        /*
        try block executed
        finally block executed
         */
    }
}
```
* If return statement present in try, catch and finally blocks then finally block return statement will be considered.
```java
class Main{
    public static void main(String[] args){
        System.out.println(m1());
    }
    public static int m1(){
        try{
            System.out.println(10/0);
            return 777;
        }
        catch (ArithmeticException e){
            return 888;
        }
        finally{
            return 999;
        }
        //999
    }
}
```
## finally vs System.exit(0)
* There is only one situation where the finally block won't be executed is whenever we are using System.exit(0) method.
* When ever we are using System.exit(0) then JVM itself will be shutdown , in this case finally block won't be executed i.e., System.exit(0) dominates finally block.
```java
class Main{
    public static void main(String[] args){
        try{
            System.out.println("try block executed");
            System.exit(0);
        }
        catch (ArithmeticException e){
            System.out.println("catch block executed");
        }
        finally{
            System.out.println("finally block executed");
        }
        //try block executed
    }
}
```
*  System.exit(0) argument acts as status code. Insteadof zero, we can take any integer value.
* zero means normal termination , non-zero means abnormal termination
* This status code internally used by JVM, whether it is zero or non-zero there is no change in the result and effect is same wrt program.
# Difference Between final, finally, finalize
## final
* final is the modifier applicable for classes, methods and variables.
* If a class declared as the final then we can not extend that class that is we can not create child class for that class that is inheritance is not possible for final classes.
* If a method declared as the final then we can not override that method in the child class.
* If a variable declared as the final then reassignment is not possible.
## finally
* finally is a block always associated with try-catch to maintain cleanup code.
```java
try{
    //Risky Code
}
catch(Exception e){
    //Handling Code
}
finally{
    //Cleanup Code
}
```
* The speciality of finally block is it will be executed always irrespective of whether Exception is raised or not and whether handled or not handled.
## finalize()
* finalize is method always invoked by garbage collector just before destroying an object to perform cleanup activites.
* Once, finalize method completed immediately garbage collector destroys that object.

Note:
* finally block is responsible to perform cleanup activites related to try block that is whatever resources we opened as part of try block will be closed inside finally block.
* finalize method is responsible to perform clean up activities related to object that is whatever resources associated with object will be deallocated before destroying an object by using finalize method.
# Control Flow In try-catch-finally
```java
try{
    Stmt 1;
    Stmt-2;
    Stmt-3;
}
catch(Exception e){
    Stmt-4;
}
finally{
    stmt-5;
}
Stmt-6;
```
* Case 1: If there is no exception. 1, 2, 3, 5, 6 normal termination
* Case 2: if an exception raised at statement 2 and corresponding catch block matched. 1,4,5,6 normal terminations.
* Case 3: if an exception raised at statement 2 and corresponding catch block is not matched. 1,5 abnormal termination.
* Case 4: if an exception raised at statement 4 then it's always abnormal termination but before the finally block will be executed.
* Case 5: if an exception raised at statement 5 or statement 6 its always abnormal termination.
# Control Flow In Nested try-catch-finally
```java
try{
    stmt-1;
    stmt-2;
    stmt-3;
    try{
        stmt-4;
        stmt-5;
        stmt-6;
    }
    catch (X e){
        stmt-7;
    }
    finally{
        stmt-8;
    }
    stmt-9;
}
catch (Y e){
    stmt-10;
}
finally{
    stmt-11;
}
stmt-12;
```
* Case 1:if there is no exception. 1, 2, 3, 4, 5, 6, 8, 9, 11, 12 normal termination.
* Case 2: if an exception raised at statement 2 and corresponding catch block matched 1,10,11,12 normal terminations.
* Case 3: if an exception raised at statement 2 and corresponding catch block is not matched 1, 11 abnormal termination.
* Case 4: if an exception raised at statement 5 and corresponding inner catch has matched 1, 2, 3, 4, 7, 8, 9, 11, 12 normal termination.
* Case 5: if an exception raised at statement 5 and inner catch has not matched but outer catch block has matched. 1, 2, 3, 4, 8, 10, 11, 12 normal termination.
* Case 6: if an exception raised at statement 5 and both inner and outer catch blocks are not matched. 1, 2, 3, 4, 8, 11 abnormal termination.
* Case 7: if an exception raised at statement 7 and the corresponding catch block matched 1, 2, 3, 4, 5, 6, 8, 10, 11, 12 normal termination.
* Case 8: if an exception raised at statement 7 and the corresponding catch block not matched 1, 2, 3, 4, 5, 6, 8, 11 abnormal terminations.
* Case 9:if an exception raised at statement 8 and the corresponding catch block has matched 1, 2, 3, 4, 5, 6, 7, 10, 11,12 normal termination.
* Case 10: if an exception raised at statement 8 and the corresponding catch block not matched 1, 2, 3, 4, 5, 6, 7, 11 abnormal terminations.
* Case 11: if an exception raised at statement 9 and corresponding catch block matched 1, 2, 3, 4, 5, 6, 7, 8,10,11,12 normal termination.
* Case 12: if an exception raised at statement 9 and corresponding catch block not matched 1, 2, 3, 4, 5, 6, 7, 8, 11 abnormal termination.
* Case 13: if an exception raised at statement 10 is always abnormal termination but before that finally block will be executed.
* Case 14: if an exception raised at statement 11 or 12 is always abnormal termination.
Note:
* If we are not entering into the try block then the finally block won't be executed. Once we entered into the try block without executing finally block we can't come out.
* We can take try-catch inside try i.e., nested try-catch is possible
* The most specific exceptions can be handled by using inner try-catch and generalized exceptions can be handle by using outer try-catch. 

# Various Possible Combinations Of try catch finally
* In try-catch-finally, order is important.
* Whenever we are writing try block compulsory we should write either catch or finally i.e., try without catch or finally is invalid.
* Whenever we are writing catch block compulsory we should write try i.e., catch without try is invalid.
* Whenever we are writing finally block compulsory we should write try i.e., finally without try is invalid.
* Inside try-catch-finally blocks we can declare try-catch-finally blocks i.e., nesting of try-catch-finally is possible.
* For try-catch-finally blocks curly braces are mandatory.
```java
try{
}
catch(x e){
}   //valid
```
```java
try{
}
catch(x e){
}
catch(y e){
}   //valid
```
```java
try{
}
catch(x e){
}
catch(x e){
}   //java: exception java.lang.ArithmeticException has already been caught
```
```java
try{
}
catch(X e){
}
finally{
}   //valid
```
```java
try{
}
finally{
}   //valid
```
```java
try{
}
catch(x e){
}
try{
}
catch(y e){
}   //valid
```
```java
try{
}
catch(x e){
}
try{
}
finally{
}   //valid
```
```java
try{
}   //java: 'try' without 'catch', 'finally' or resource declarations
```
```java
catch(x e){
}   //java: 'catch' without 'try'
```
```java
finally{
}   //java: 'finally' without 'try'
```
```java
try{
}
finally{
}
catch(x e){
}   //java: 'catch' without 'try'
```
```java
try{
}
System.out.println("Hello");
catch(x e){
}   //java: 'try' without 'catch', 'finally' or resource declarations
```
```java
try{
}
catch(x e){
}
System.out.println("Hello");
catch(y e){
}   //java: 'catch' without 'try'
```
```java
try{
}
catch(x e){
}
System.out.println("Hello");
finally{
}   //java: 'finally' without 'try'
```
```java
try{
    try{
    }
    catch(x e){
    }
}
catch(x e){
}   //valid
```
```java
try{
    try{
    }
}
catch(x e){
}   //java: 'try' without 'catch', 'finally' or resource declarations
```
```java
try{
    try{
    }
    finally{
    }
}
catch(x e){
}   //valid
```
```java
try{
}
catch(x e){
    try{
    }
    finally{
    }
}   //valid
```
```java
try{
}
catch(x e){
    finally{
    }
}   //java: 'finally' without 'try'
```
```java
try{
}
catch(x e){
}
finally{
    try{
    }
    catch(x e){
    }
}   //valid
```
```java
try{
}
catch(x e){
}
finally{
    finally{
    }
}   //java: 'finally' without 'try'
```
```java
try{
}
catch(x e){
}
finally{
}
finally{
}   //java: 'finally' without 'try'
```
```java
try
    System.out.println("Hello");
    //java: '{' expected
catch(x e){
}
finally{
}
```
```java
try{
}
catch(x e)
    System.out.println("Hello");
    //java: '{' expected
finally{
}
```
```java
try{
}
catch(x e){
}
finally
    System.out.println("Hello");
//java: '{' expected
```
# throw Keyword
* Sometimes, we can create exception object explicitly and we can handover to the JVM manually. For this we have to use throw keyword.
```java
throw new ArithmeticException("/ by zero")
/*
new ArithmeticException("/ by zero") - creation of ArithmeticException Object explicitly.
throw - Handover our created Exception object to the JVM manually.
*/
```
* Hence, the main objective of throw keyword is to handover our created exception object to the JVM manually.
* Hence, the result of the following two programs is exactly same.
```java
class Main {
    public static void main(String[] args) {
        System.out.println(10/0);
    }
    /*
    Exception in thread "main" java.lang.ArithmeticException: / by zero
	at Main.main(Main.java:3)
     */
}
//In this case main method is responsible to create exception object and handover to tht JVM.
```
```java
class Main {
    public static void main(String[] args) {
        throw new ArithmeticException("/ by zero");
    }
    /*
    Exception in thread "main" java.lang.ArithmeticException: / by zero
	at Main.main(Main.java:3)
     */
}
//In this case programmer creating exception object explicitly and handover to the JVM manually.
```
Note: Best use of throw keyword is for user defined exceptions or customized exceptions.

Case1: "throw e" if e refers null then we will get NullPointerException.
```java
class Main {
    static ArithmeticException e = new  ArithmeticException();
    public static void main(String[] args) {
        throw e;
    }
    /*
    Exception in thread "main" java.lang.ArithmeticException
	at Main.<clinit>(Main.java:2)
     */
}
```
```java
class Main {
    static ArithmeticException e;
    public static void main(String[] args) {
        throw e;
    }
    /*
    Exception in thread "main" java.lang.NullPointerException: Cannot throw exception because "Main.e" is null
	at Main.main(Main.java:4)
     */
}
```
Case2: After throw statement, we are not allowed to write any statement directly. Otherwise, we will get compile time error saying unreachable statement.
```java
class Main {
    public static void main(String[] args) {
        System.out.println(10/0);
        System.out.println("Hello World");
    }
    /*
    Exception in thread "main" java.lang.ArithmeticException: / by zero
	at Main.main(Main.java:3)
     */
}
```
```java
class Main {
    public static void main(String[] args) {
        throw new ArithmeticException("/ by zero");
        System.out.println("Hello World");
    }
    //java: unreachable statement
}
```
Case 3: We can use throw keyword only for throwable types. If we are trying to use for normal java objects we will get compile time error saying incompatible types.
```java
class Main {
    public static void main(String[] args) {
        throw new Main();
    }
    /*
    error: incompatible types: Main cannot be converted to Throwable
        throw new Main();
        ^
     */
}
```
```java
class Main extends RuntimeException {
    public static void main(String[] args) {
        throw new Main();
    }
    /*
    Exception in thread "main" Main
	at Main.main(Main.java:3)
     */
}
```
# throws Keyword
* In our program if there is any chance of raising checked exception then compulsory we should handle either by try catch or by throws keyword otherwise the code won't compile saying untrported exception XXX must be caught or declared to be thrown.
```java
import java.io.PrintWriter;

class Main {
    public static void main(String[] args){
        PrintWriter pw=new PrintWriter("abc.txt");
        pw.println("hello");
    }
    //java: unreported exception java.io.FileNotFoundException; must be caught or declared to be thrown
}
```
```java
class Main {
    public static void main(String[] args){
        Thread.sleep(10000);
    }
    //java: unreported exception java.lang.InterruptedException; must be caught or declared to be thrown
}
```
* We can handle this compile time error by using the following 2 ways:
1. By using try-catch
2. By using throws keyword
## By Using try-catch
```java
class Main {
    public static void main(String[] args){
        try {
            Thread.sleep(10000);
        }
        catch (InterruptedException e) {
        }
    }
}
```
## By Using throws Keyword
* We can use throws keyword to delegate responsibility of exception handling to the caller(it may be another method or JVM). Then caller method is responsible to handle that exception.
```java
class Main {
    public static void main(String[] args) throws InterruptedException {
            Thread.sleep(10000);
    }
}
```
* throws keyword required only for checked exceptions and usage of throws keyword for unchecked exceptions there is no use or no impact.
* throws keyword require only to convince compiler and usage of throws keyowrd does not prevent abnormal termination of the program.
```java
class Main {
    public static void main(String[] args) throws InterruptedException {
        doStuff();
        /*
        error: unreported exception InterruptedException; must be caught or declared to be thrown
        doStuff();
               ^
         */
    }
    public static void doStuff() throws InterruptedException{
        doMoreStuff();
        /*
        error: unreported exception InterruptedException; must be caught or declared to be thrown
        doMoreStuff();
                   ^
         */
    }
    public static void doMoreStuff() throws InterruptedException {
        Thread.sleep(10000);
        /*
        error: unreported exception InterruptedException; must be caught or declared to be thrown
        Thread.sleep(10000);
                    ^
         */
    }
}
```
```java
class Main {
    public static void main(String[] args) throws InterruptedException {
        doStuff();
    }
    public static void doStuff() throws InterruptedException {
        doMoreStuff();
    }
    public static void doMoreStuff() throws InterruptedException {
        Thread.sleep(10000);
    }
}
```
* In the above program if we remove atleast 1 throws statement then the code won't compile.

Case 1: We can use throws keyword only for constructors and methods but not for classes.
```java
class Main throws Exception{    //invalid
    Main() throws Exception{    //valid
    }
    public void m1() throws Exception{  //valid
    }
}
```
Case 2:  We can use throw keyword only for throwable types. If we are trying to use for normal java classes we will get compile time error saying incompatible types.
```java
class Main {
    public void m1() throws Main {}
    /*
    error: incompatible types: Main cannot be converted to Throwable
    public void m1() throws Main {}
                            ^
     */
}
```
```java
class Main extends RuntimeException{
    public void m1() throws Main {} //valid
}
```
Case 3: 
```java
class Main {
    public static void main(String[] args) {
        throw new Exception();
    }
    /*
    error: unreported exception Exception; must be caught or declared to be thrown
        throw new Exception();
        ^
     */
}
```
```java
class Main {
    public static void main(String[] args) {
        throw new Error();
    }
    /*
    Exception in thread "main" java.lang.Error
        at Main.main(Main.java:3)
     */
}
```
Case 4: Within the try block, if there is no chance of raising an exception then we can not write catch block for that exception. Otherwise, we will get compile time error saying "Exception xxx is never thrown in body of corresponding try statement".
* But this rule is applicable only for fully checked exceptions.
```java
class Main {
    public static void main(String[] args) {
        try{
            System.out.println("Hello World");
        }
        catch(ArithmeticException e){
            //unchecked
        }
        //Hello World
    }
}
```
```java
class Main {
    public static void main(String[] args) {
        try{
            System.out.println("Hello World");
        }
        catch(Exception e){
            //Partially Checked
        }
        //Hello World
    }
}
```
```java
import java.io.IOException;
class Main {
    public static void main(String[] args) {
        try{
            System.out.println("Hello World");
        }
        catch(IOException e){
            //Fully Checked
        }
        /*
        error: exception IOException is never thrown in body of corresponding try statement
        catch(IOException e){
        ^
         */
    }
}
```
```java
class Main {
    public static void main(String[] args) {
        try{
            System.out.println("Hello World");
        }
        catch(InterruptedException e){
            //Fully Checked
        }
        /*
        error: exception InterruptedException is never thrown in body of corresponding try statement
        catch(InterruptedException e){
        ^
         */
    }
}
```
```java
class Main {
    public static void main(String[] args) {
        try{
            System.out.println("Hello World");
        }
        catch(Error e){
            //Unchecked
        }
        //Hello World
    }
}
```
# Exception Handling Keywords Summary
* try: To maintain risky code.
* catch: To maintain handling code.
* finally: To maintain cleanup code.
* throw: To handover our created exception object to the JVM manually.
* throws: To delegate responsibility of exception handling to the caller method.
# Various Possible Compile Time Errors In Exception Handling
* Exception XXX has already been caught.
* Unreported exception XXX must be caught or declared to be thrown.
* Exception XXX is never thrown in body of corresponding try statement.
* try without catch or finally.
* catch without try.
* finally without try.
* Incompatible types.  
    found: Test  
    requried: java.lang.Throwable;
* Unreachable statement.
# Customized or User Defined Exceptions
* Sometimes to meet programming requirements, we can define our own exceptions, such type of exceptions are called customized or use defined exceptions.
* Ex: TooYoungException, TooOldException, InsufficientFundsException.
```java
class TooYoungException extends RuntimeException{
    TooYoungException(String s){
        super(s);
    }
}
class TooOldException extends RuntimeException{
    TooOldException(String s){
        super(s);   //To make description available to default exception handler
    }
}
class CustomizedExceptionDemo{
    public static void main(String[] args){
        int age=Integer.parseInt(args[0]);
        if(age>60){
            throw new TooYoungException("please wait some more time.... u will get best match");
        }
        else if(age<18){
            throw new TooOldException("u r age already crossed....no chance of getting married");
        }
        else{
            System.out.println("you will get match details soon by e-mail");
        }
    }
}
```
Note:
* throw keyword is best suitable for user defined or customized exceptions but not for pre-defined exceptions.
* It is highly recommended to define customized exceptions as unchecked i.e., we have to extends runtime exception but not exception.
# Top 10 Exceptions
* Based on the person who is raising an exception, all exceptions are divided into 2 categories:
1. JVM Exceptions
2. Programmatic Exceptions
## JVM Exceptions
* The exceptions which are raised automatically by JVM whenever a particular event occurs are called JVM Exceptions.
* Ex: ArithmeticException, NullPointerException, etc.
## Programmatic Exceptions
* The exceptions which are raised explicitly either by programmer or by API developer to indicate that something goes wrong are called programmatic exceptions.
* Ex: TooOldException, IllegalArgumentException, etc.
## Top 10 Exceptions
### 1. ArrayIndexOutOfBoundsException
* It is the child class of RuntimeException and hence it is unchecked.
* Raised automatically by the JVM whenever we are trying to access array element with out of range index.
```java
class Main{
    public static void main(String[] args){
        int[] x = new int[4];
        System.out.println(x[0]);   //0
        System.out.println(x[10]);
        /*
        Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 10 out of bounds for length 4
	at Main.main(Main.java:5)
         */
        System.out.println(x[-10]);
        /*
        Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index -10 out of bounds for length 4
	at Main.main(Main.java:10)
         */
    }
}
```
### 2. NullPointerException
* It is the child class of RuntimeException and hence it is unchecked.
* Raised automatically by the JVM, whenever we are trying to call any method on null. 
```java
class Main {
    public static void main(String[] args) {
        String s = null;
        System.out.println(s.length());
        /*
        Exception in thread "main" java.lang.NullPointerException: Cannot invoke "String.length()" because "s" is null
	at Main.main(Main.java:4)
         */
    }
}
```
### 3. ClassCastException
* It is the child class of RuntimeException and hence it is unchecked.
* Raised automatically by the JVM whenever we are trying to type cast parent object to child type.
```java
class Main {
    public static void main(String[] args) {
        String s = new String("Rudra");
        Object o = (Object) s;
    }
}
```
```java
class Main {
    public static void main(String[] args) {
        Object o = new Object();
        String s = (String) o;
    }
    /*
    Exception in thread "main" java.lang.ClassCastException: class java.lang.Object cannot be cast to class java.lang.String (java.lang.Object and java.lang.String are in module java.base of loader 'bootstrap')
	at Main.main(Main.java:4)
     */
}
```
```java
class Main {
    public static void main(String[] args) {
        Object o = new String("Rudra");
        String s = (String) o;
    }
}
```
### 4. StackOverFlowError
* It is the child class of Error and hence it is unchecked.
* Whenever we are trying to invoke recursive method call JVM will raise StackOverFlowError automatically.
```java
class Main {
    public static void m1(){
        m2();
    }
    private static void m2() {
        m1();
    }
    public static void main(String[] args) {
        m1();
    }
    /*
    Exception in thread "main" java.lang.StackOverflowError
     */
}
```
### 5. NoClassDefFoundError
* It is the child class of Error and hence it is unchecked.
* JVM will raise this error automatically whenever it is unable to find required .class file.
```java

/*
java Main
Error: Could not find or load main class Main
Caused by: java.lang.ClassNotFoundException: Main
 */
```
* Ex: java Main If Main.class is not available. Then we will get NoClassDefFound error.
### 6. ExceptionInInitializerError
* It is the child class of Error and it is unchecked.
* Raised automatically by the JVM, if any exception occurs while performing static variable initialization and static block execution.
```java
class Main {
    static int x = 10/0;
    /*
    Exception in thread "main" java.lang.ExceptionInInitializerError
    Caused by: java.lang.ArithmeticException: / by zero
            at Main.<clinit>(Main.java:2)
     */
    static void main(String[] args) {

    }
}
```
```java
class Main {
    static {
        String s = null;
        System.out.println(s.length());
    }
    /*
    Exception in thread "main" java.lang.ExceptionInInitializerError
    Caused by: java.lang.NullPointerException: Cannot invoke "String.length()" because "s" is null
    	at Main.<clinit>(Main.java:4)
     */
    static void main(String[] args) {

    }
}
```
### 7. IllegalArgumentException
* It is the child class of RuntimeException and hence it is unchecked.
* Raised explicitly either by the programmer or by the API developer to indicate that a method has been invoked with inappropriate argument.
* The valid range of Thread priorities is 1 to 10. If we are trying to set the priority with any other value, then we will get RuntimeException saying IllegalArgumentException.
```java
class Main{
    public static void main(String[] args){
        Thread t=new Thread();
        t.setPriority(7);//valid
        t.setPriority(15);//invalid
    }
    /*
    Exception in thread "main" java.lang.IllegalArgumentException
	at java.base/java.lang.Thread.setPriority(Thread.java:1705)
	at Main.main(Main.java:5)
     */
}
```
### 8. NumberFormatException
* It is the child class of IllegalArgumentException which is the child class of RuntimeException and hence is unchecked.
* Raised explicitly either by the programmer or by the API developer to indicate that we are attempting to convert string to the number. But the string is not properly formatted.
```java
class Main{
    public static void main(String[] args){
        int i=Integer.parseInt("10");
        int j=Integer.parseInt("ten");
        //Exception in thread "main" java.lang.NumberFormatException: For input string: "ten"
    }
}
```
### 9. IllegalStateException
* It is the child class of RuntimeException and hence it is unchecked.
* Raised explicitly either by the programmer or by the API developer to indicate that a method has been invoked at wrong time.
* After starting of a Thread, we are not allowed to restart the same thread once again. Otherwise, we will get RuntimeException saying IllegalThreadStateException.
```java
class Main{
    public static void main(String[] args){
        Thread t = new Thread();
        t.start();
        t.start();
    }
    /*
    Exception in thread "main" java.lang.IllegalThreadStateException
	at java.base/java.lang.Thread.start(Thread.java:1416)
	at Main.main(Main.java:5)
     */
}
```
### 10. AssertionError
* It is the child class of Error and hence it is unchecked.
* Raised explicitly by the programmer or by API developer to indicate that Assert statement fails.
```java
class Main{
    public static void main(String[] args){
        int x = 9;
        assert(x>10);
    }
    /*
    java -ea Main.java
    Exception in thread "main" java.lang.AssertionError
            at Main.main(Main.java:4)
     */
}
```
* If assert is false, then we will get RuntimeException saying Assertion Error.

<table>
  <thead>
    <tr>
      <th>Exception / Error</th>
      <th>Category</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>ArrayIndexOutOfBoundsException</code></td>
      <td rowspan="6">Raised automatically by JVM and hence these are <b>JVM Exceptions</b></td>
    </tr>
    <tr><td><code>NullPointerException</code></td></tr>
    <tr><td><code>ClassCastException</code></td></tr>
    <tr><td><code>StackOverflowError</code></td></tr>
    <tr><td><code>NoClassDefFoundError</code></td></tr>
    <tr><td><code>ExceptionInInitializerError</code></td></tr>
    <tr>
      <td><code>IllegalArgumentException</code></td>
      <td rowspan="4">Raised explicitly either by programmer or by API developer and hence these are <b>Programmatic Exceptions</b></td>
    </tr>
    <tr><td><code>NumberFormatException</code></td></tr>
    <tr><td><code>IllegalStateException</code></td></tr>
    <tr><td><code>AssertionError</code></td></tr>
  </tbody>
</table>

# 1.7 Version Enhancements W.R.T Exception Handling
* As part of 1.7 version enhancements in Exception Handling the following 2 concepts introduced
1. try with resources
2. Multi catch block
## try With Resources
* Until 1.6 version, it is highly recommended to write finally block to close resources which are opened as the part of try block.
```java
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

class Main {
    public static void main(String[] args) {
        BufferedReader br = null;
        try{
            br = new BufferedReader(new FileReader("input.txt"));
            //Use br Based on Our Requirement
        }
        catch (IOException e){
            //Handling Code
        }
        finally {
            if (br != null) {
                br.close();
            }
        }
    }
}
```
### The problems in this approach are
* Compulsory programmer is required to close all opened resources inside finally block. It increases complexity of the programming.
* Compulsory we should write finally block explicitly which increases length of the code and reduces readability.
* To overcome these problems Sun People introduced "try with resources" in 1.7 version.
* The main advantage of "try with resources" is whatever resources which are opened as part of try block will be closed automatically once control reached end of try block either normally or abnormally and hence we are not required to close explicitly. So that the complexity of programming will be reduced.
* It is not required to write finally block explicitly and hence length of the code will be reduced and readability will be improved.
```java
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

class Main {
    public static void main(String[] args) {
        try(BufferedReader br = new BufferedReader(new FileReader("input.txt"))){
            //use br based on our requirement
            // br will be closed automatically once control reaches end of try either normally or abnormally and we are not required to close explicitly
        }
        catch (IOException e){
            //Handling Code
        }
    }
}
```
### Conclusions
* We can declare any no of resources but all these resources should be seperated with ;(semicolon).
```java
import java.io.FileReader;
import java.io.FileWriter;

class Main {
    public static void main(String[] args) {
        try(FileWriter fw = new FileWriter("Output.txt"); FileReader fr = new FileReader("input.txt")){
        }
    }
}
```
* All resources should be AutoCloseable resources. A resource is said to be AutoClosable if and only if the corresponding class implements the java.lang.AutoCloseable interface either directly or indirectly. All database related, network related and IO related resources already implemented AutoCloseable interface. Being a programmer we should aware and we are not required to do anything extra. AutoClosable interface came in 1.7 version and it contains only one method "public void close()".
* All resource reference variables are implicitly final and hence within the try block we can't perform reassignment. Otherwise, we will get compile time error.
```java
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.FileWriter;

class Main {
    public static void main(String[] args) throws Exception {
        try(BufferedReader br=new BufferedReader(new FileReader("input.txt")))
        {
            br=new BufferedReader(new FileReader("output.txt"));
            /*
            error: auto-closeable resource br may not be assigned
            br=new BufferedReader(new FileReader("output.txt"));
            ^
             */
        }
    }
}
```
* Until 1.6 version try should be followed by either catch or finally but 1.7 version we can take only try with resource without catch or finally.
```java
try(Resource){
}
```
* The main advantage of "try with resources" is finally block will become dummy because we are not required to finally block explicitly as we are not required to close resources explicitly.

## Multi catch Block
* Until 1.6 version, even though Multiple different Exceptions having same handling code we have to write a separate catch block for every exception, it increases length of the code and reduces readability.
```java
import java.io.IOException;

class Main {
    public static void main(String[] args) throws Exception {
        try{
           //Risky Code
        }
        catch(ArithmeticException e){
            e.printStackTrace();
        }
        catch(IOException e){
            e.printStackTrace();
        }
        catch(NullPointerException e){
            e.getMessage();
        }
        catch(InterruptedException e){
            e.getMessage();
        }
    }
}
```
* To overcome this problem Sun people introduced "Multi catch block" concept in 1.7 version.
* The main advantage of multi catch block is we can write a single catch block, which can handle multiple different type of exceptions.
```java
import java.io.IOException;

class Main {
    public static void main(String[] args) throws Exception {
        try{
           //Risky Code
        }
        catch(ArithmeticException|IOException e){
            e.printStackTrace();
        }
        catch(NullPointerException|InterruptedException e){
            e.getMessage();
        }
    }
}
```
* The main advantage of this approach is length of code will be reduced and readability will be improved.
```java
import java.io.IOException;

class Main {
    public static void main(String[] args) throws Exception {
        try{
            System.out.println(10/0);
            /*
            java Main
            java.lang.ArithmeticException: / by zero
             */
            String s = null;
            System.out.println(s.length());
            /*
            java Main
            java.lang.NullPointerException: Cannot invoke "String.length()" because "s" is null
             */
        }
        catch(ArithmeticException|NullPointerException e){
            System.out.println(e);
        }
    }
}
```
* In the above example, whether raised exception is either ArithmeticException or NullPointerException, the same catch block can respond.
* In multi catch block, there should not be any relation between Exception types (either child to parent or parent to child or same type , otherwise we will get Compile time error).
```java
class Main {
    public static void main(String[] args) throws Exception {
        try{
            System.out.println(10/0);
        }
        catch(ArithmeticException|Exception e){
            System.out.println(e);
        }
        /*
        error: Alternatives in a multi-catch statement cannot be related by subclassing
        catch(ArithmeticException|Exception e){
                                  ^
        Alternative ArithmeticException is a subclass of alternative Exception
         */
    }
}
```
## Exception Propagation
* Inside a method if an exception raised and if that method doesn't handle that exception, then Exception object will be propagated to the caller then caller method is responsible to handle exception. This process is called Exception Propagation. 
## Rethrowing an Exception
* To convert the one exception type to another exception type, we can use rethrowing exception approach.
```java
class Main {
    public static void main(String[] args) {
        try{
            System.out.println(10/0);
        }
        catch(ArithmeticException e){
            throw new NullPointerException();
        }
        /*
        Exception in thread "main" java.lang.NullPointerException
	    at Main.main(Main.java:7)
         */
    }
}
```