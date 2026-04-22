# javac
* We can use javac command to compile a single or group of java source files.
```
javac [options] Test.java
javac [options] A.java B.java C.java
javac [options] *.java

[options] --> -version, -d, -source, -verbose, -cp/-classpath
```
# java
* We can use java command to run a single .class file.
```
java [options] Test A B C

[options] --> -version, -D, -cp/-classpath, -ea/-esa/-dsa/-da
A B C --> Command Line Arguments
```
Note: We can compile any number of source files at a time but we can run only one .class file at a time.

## classpath
* classpath describes the location where required .class files are available.
* java compiler and JVM will use classpath to locate required .class file.
* By default, JVM will always searches in Current working directory for the required .class file.
* If we set classpath explicitly then JVM will search in our specified classpath location and JVM won't search in Current working directory.
* We can set the classpath in the following 3 ways.
    1. By using enviroment variable classpath
    2. At Command Prompt Level By Using Set Command
    3. At Command Level By Using -cp Option

### By Using Enviroment Variable classpath
* This way of setting classpath is permanent and will be preserved across system restarts.
* Whenever we are installing permanent software in our system, then this approach is recommended.
### At Command Prompt Level By Using Set Command
```java
set classpath = "E:\Java\Notes"
```
* This way of setting classpath will be preserved only for particular command prompt.
* Once command prompt closes automatically, classpath will be lost.
### At Command Level By Using -cp Option
```
java -cp E:\Java\Notes Main
```
* This way of setting classpath will be preserved only for particular particular command.
* Once command execution completes automatically, classpath will be lost.

Note: Among 3 ways of setting classpath, setting classpath at command level is recommended. Because, dependent classes are varied from command to command.

* Once we set the classpath, we can run our program from any location.
* Once we set the classpath, JVM won't search in current working directory and it will always search in the specified classpath location only.

```java
class Main{
    public static void main(String[] args) {
        System.out.println("Code is Running");
    }
    /*
    PS E:\Java-FullStack-Notes\Core Java Notes> java Main                                                    
    Code is Running
    PS E:\Java-FullStack-Notes\Core Java Notes> C:                                                           
    PS C:\> java -cp "E:\Java-FullStack-Notes\Core Java Notes" Main  
    Code is Running
    PS C:\> java -cp "C:" Main                                       
    Error: Could not find or load main class Main
    Caused by: java.lang.ClassNotFoundException: Main
    PS C:\> java -cp ".;E:\Java-FullStack-Notes\Core Java Notes" Main
    Code is Running
    */
}
```

```java
//D:\AStudent.java
public class AStudent {
    public void m1(){
        System.out.println("How Are You?");
    }
}

//E:\Java-FullStack-Notes\Core Java Notes\ItIndustry.java
public class ItIndustry{
    public static void main(String[] args) {
        AStudent a1 = new AStudent();
        a1.m1();
        System.out.println("Good");
    }
}
/*
PS D:\> javac AStudent.java
PS D:\> cd "E:\Java-FullStack-Notes\Core Java Notes"
PS E:\Java-FullStack-Notes\Core Java Notes> javac ItIndustry.java
ItIndustry.java:4: error: cannot find symbol
PS E:\Java-FullStack-Notes\Core Java Notes> javac -cp "d:" ItIndustry.java
PS E:\Java-FullStack-Notes\Core Java Notes> java ItIndustry
Exception in thread "main" java.lang.NoClassDefFoundError: AStudent
PS E:\Java-FullStack-Notes\Core Java Notes> java -cp "d:" ItIndustry
Error: Could not find or load main class ItIndustry
Caused by: java.lang.ClassNotFoundException: ItIndustry
PS E:\Java-FullStack-Notes\Core Java Notes> java -cp ".;d:" ItIndustry
How Are You?
Good
PS E:\Java-FullStack-Notes\Core Java Notes> java -cp "e:;d:" ItIndustry
How Are You?
Good
*/
```

```java
//C:\Vasudev.java
package pack1.pack2;
public class Vasudev {
    public void m1() {
        System.out.println("Can you clear my doubt");
    }
}

//D:\Yaswanth.java
package pack3.pack4;
import pack1.pack2.Vasudev;
public class Yaswanth {
    public void m2() {
        Vasudev v = new Vasudev();
        v.m1();
        System.out.println("I don't know this question");
    }
}


//E:\Rudra.java
import pack3.pack4.Yaswanth;
public class Rudra {
    public static void main(String[] args) {
        Yaswanth y = new Yaswanth();
        y.m2();
        System.out.println("I can clear");
    }
}
/*
PS C:\> javac -d . Vasudev.java
PS D:\> javac -d . Yaswanth.java
error: package pack1.pack2 does not exist
error: cannot find symbol
PS D:\> javac -d . -cp  "c:" Yaswanth.java
PS E:\> javac -cp "D:" Rudra.java
PS E:\> java Rudra
Exception in thread "main" java.lang.NoClassDefFoundError: pack3/pack4/Yaswanth
PS E:\> java -cp ".;D:" Rudra
Exception in thread "main" java.lang.NoClassDefFoundError: pack1/pack2/Vasudev
PS E:\> java -cp "E:;D:;C:" Rudra
Can you clear my doubt
I don't know this question
I can clear
*/
```
* If any location created because of package statement, that location should be resolved by using import statement and base package location we have to update in classpath.
* Compiler will check only 1 level depedency whereas JVM will check all levels of depedency.
* In classpath, the order of locations is important and JVM will always consider from left to right until required match available.
```java
//E:\pack1\pack2
public class Rudra {
    public static void main(String[] args) {
        System.out.println("Pack2 data");
    }
}

//E:\pack1\pack3
public class Rudra {
    public static void main(String[] args) {
        System.out.println("Pack3 data");
    }
}

//E:\pack1\pack4
public class Rudra {
    public static void main(String[] args) {
        System.out.println("Pack4 data");
    }
}

/*
PS E:\pack1\pack4> java -cp "E:\pack1\pack2;E:\pack1\pack3;E:\pack1\pack4" Rudra
Pack2 data
PS E:\pack1\pack4> java -cp "E:\pack1\pack3;E:\pack1\pack2;E:\pack1\pack4" Rudra
Pack3 data
PS E:\pack1\pack4> java -cp "E:\pack1\pack4;E:\pack1\pack2;E:\pack1\pack3" Rudra
Pack4 data
*/
```

# JAR Files
* If several dependent files are available then it is never recommended to set class file individually in classpath.
* We have to group all those class file into a single zip file and we have to make that zip file available in the classpath.
* This zip file is nothing but jar file.
* All third party software plugins are by default available in the form of jar file only.

Example:
1. To develop a servlet all dependent classes are available in servlet-api.jar. We have to place this jar file in classpath to compile a servlet program.
2. To run JDBC program, all dependent classes are available in ojdbc14.jar. To run JDBC program, we have to place this jar file in classpath.
3. To use Log4j in our application, dependent classes are available in Log4j.jar. We have to place this jar file in the classpath then only Log4j based application can run.

## Various Commands
### To Create A JAR File (ZIP File)
```
jar -cvf Rudra.jar Test.class
jar -cvf Rudra.jar A.class B.class C.class
jar -cvf Rudra.jar *.class
jar -cvf Rudra.jar *.*

cvf --> c - create, v - verbose, f - namedfile
```
### To Extract A JAR File (UNZIP File)
```
jar -xvf Rudra.jar
xvf -> x - Extract
```
### To Display Table Of Contents Of A JAR File
```
jar -tvf Rudra.jar
```

```java
//Service Providers Role
public class CalciMethods {
    public static void add(int x, int y){
        System.out.println(x+y);
    }
    public static void multiply(int x, int y){
        System.out.println(x*y);
    }
}
/*
PS D:\> javac CalciMethods.java
PS D:\> jar -cvf CalciMethods.jar CalciMethods.class
added manifest
adding: CalciMethods.class(in = 441) (out= 292)(deflated 33%)
*/
```
Note: To place .class file in classpath, just location is enough. But, to make JAR file available in classpath, location is not enough, compulsory we have to include name of the JAR file also.
```java
//Client's Role
//Downloaded JAR file and placed in D: of client machine
public class Calculator{
    public static void main(String[] args) {
        CalciMethods.add(20,30);
        CalciMethods.multiply(20,30);
    }
}
/*
PS E:\Java-FullStack-Notes\Core Java Notes> javac Calculator.java
error: cannot find symbol
PS E:\Java-FullStack-Notes\Core Java Notes> javac -cp "D:" Calculator.java
error: cannot find symbol
PS E:\Java-FullStack-Notes\Core Java Notes> javac -cp "D:\CalciMethods.jar" Calculator.java
PS E:\Java-FullStack-Notes\Core Java Notes> java Calculator
Exception in thread "main" java.lang.NoClassDefFoundError: CalciMethods
PS E:\Java-FullStack-Notes\Core Java Notes> java -cp "D:" Calculator
Error: Could not find or load main class Calculator
Caused by: java.lang.ClassNotFoundException: Calculator
PS E:\Java-FullStack-Notes\Core Java Notes> java -cp ".;D:" Calculator
Exception in thread "main" java.lang.NoClassDefFoundError: CalciMethods
PS E:\Java-FullStack-Notes\Core Java Notes> java -cp ".;D:CalciMethods.jar" Calculator
50
600
*/
```
### Shortcut Way To Place JAR File in classpath
* If we place JAR file in the following location then all classes and interfaces present in the JAR file by default available to java compiler and JVM.
* We are not required to set classpath explicitly.
```
JDK
 |--JRE
     |--lib
         |--ext
             |--*.jar
```

## System Properties
* For every system, some persistent information will be maintained in the form of System properties.
* These include name of the OS, java Version, JVM Vendor, User Country, etc.
```java
//Demo program to print System Properties
import java.util.Properties;
public class Main {
    public static void main(String[] args) {
        Properties p = System.getProperties();
        p.list(System.out);
    }   
}
```
* We can set System Properties explicitly from the command prompt by using -D option.
```
java -DRudra=VYR Main

-D --> To set a System Property
Rudra --> Property Name
VYR --> Property Value
```
* The main advantage of setting System Property is we can customize behavior of java program.
```java
class Main {
    public static void main(String args[]) {
        String Rudra = System.getProperty("Rudra");
        if (Rudra.equals("VYR")) {
            System.out.println("He is Vasudev Rudra");
        } else
            System.out.println("He is Yaswanth");
    }
    /*
    PS E:\Java-FullStack-Notes\Core Java Notes> java -DRudra=Yaswanth Main
    He is Yaswanth
    PS E:\Java-FullStack-Notes\Core Java Notes> java -DRudra=VYR Main     
    He is Vasudev Rudra
    */
}
```

# JAR Vs WAR Vs EAR
## JAR (Java Archive)
* It contains a group of .class files.
## WAR (Web Archive)
* A WAR file represents one web application which contains Servlets, JSPs, HTML pages, Javascript files, etc.
* The main advantage of maintaining web application in the form of WAR file is project deployment, project delivery and project transportation will become easy.
## EAR (Enterprise Archive)
* An EAR file represents one Enterprise application which contains Servlets, JSPs, EJBs, JMS components, etc.

Note: In general, EAR file represents a group of JAR files and WAR files.

# Web Application Vs Enterprise Application
* A web application can be developed by only web related technologies like Servlets, JSPs, HTML, CSS, JS, etc.
* Examples are Online library management system, Online shopping cart.
* An Enterprise application can be developed by any technology from java J2EE like Servlets, JSPs, EJB, JSP components etc.
* Examples are Banking Application, Telecom based project, etc.

Note: J2EE or JEE compatible application is Enterprise Application.

# Web Server Vs Application Server
* Web Server provides environment to run web applications.
* Webserver provides support only for web related technologies like Servlets, JSPs, HTML, etc.
* Example is Tomcat server
* An Application Server provides environment to run enterprise applications.
* Application server provides support for any technology from J2EE like Servlet, JSPs, EJB, JMS components, etc.
* Example is weblogic, websphere , JBoss etc.

Note:
* Every application server contains in-built webserver to provide support for web related technologies.
* J2EE compatible server is application server.

# How To Create Executable Jar File
```java
//JarDemo.java
import java.awt.*;
import java.awt.event.*;
public class JarDemo {
    public static void main(String args[]) {
        Frame f = new Frame();
        f.addWindowListener(new WindowAdapter() {
            public void windowClosing(WindowEvent e) {
                for (int i = 1; i <= 10; i++)
                    System.out.println("Window Closing Number: "+i);
                System.exit(0);
            }
        });
        f.add(new Label("Created Executable JAR"));
        f.setSize(500, 500);
        f.setVisible(true);
    }
}

//Mainfest.mf
Main-Class: JarDemo

/*
PS E:\Java-FullStack-Notes\Core Java Notes> javac JarDemo.java
PS E:\Java-FullStack-Notes\Core Java Notes> jar -cvfm Demo8.jar manifest.mf JarDemo.class 'JarDemo$1.class'
added manifest
adding: JarDemo.class(in = 695) (out= 466)(deflated 32%)
adding: JarDemo$1.class(in = 1081) (out= 624)(deflated 42%)
PS E:\Java-FullStack-Notes\Core Java Notes> jar -tf Demo8.jar
META-INF/
META-INF/MANIFEST.MF
JarDemo.class
JarDemo$1.class
PS E:\Java-FullStack-Notes\Core Java Notes> java -jar Demo8.jar                                            
Window Closing Number: 1
Window Closing Number: 2
Window Closing Number: 3
Window Closing Number: 4
Window Closing Number: 5
Window Closing Number: 6
Window Closing Number: 7
Window Closing Number: 8
Window Closing Number: 9
Window Closing Number: 10
*/
```
![alt text](image.png)

# How Many Ways We Can Run A Java Program
* We can run a java program in the following ways.
    1. From command prompt we can run .class file with java command.
        ```
        java JarDemo
        ```
    2. From command prompt we can run .jar file with java command.
    ```
    java -jar demo.jar
    ```
    3. By double clicking a jar file.
    4. By double clicking a batch file.

# Batch File
* A Batch File contains a group of commands.
* Whenever we double click a Batch File the all commands will be executed one by one in the sequence.
```
//abc.bat
java -cp "E:\Java-FullStack-Notes\Core Java Notes" JarDemo 
```

# Difference Between path and classpath
## classpath
* classpath describes the location where required .class files are available.
* java compiler and JVM will use classpath to locate required class files.
* If we are not setting classpath, then our program may not compile and may not run.

## path
* path describes the location where required binary executables are available.
* If we are not setting path, then javac and java commands won't work.
```
set path="D:\Program Files\Java\jdk-25\bin"
```

# Difference Between JDK, JRE And JVM.
## JDK(Java Development Kit)
* JDK provides environment to develop and run java applications.

## JRE(Java Runtime Enviroment)
* JRE provides enviroment to run java applications.

## JVM(Java Virtual Machine)
* JVM is an interpreter which is responsible to run java program line by line.
* Modern JVM use JIT(Just-In-Time) compiler as well.
* The main role is to load, verify and execute java bytecode.
![alt text](<Screenshot 2026-04-20 173920.png>)

* JDK=JRE+Development Tools
* JRE=JVM+Library Classes
* JVM is the part of JRE whereas JRE is the part of JDK.

Note: On the developers machine, we have to install JDK whereas on the client machine we have to install JRE.

# Difference Between java, javaw, javaws
## java
* We can use java command to run java class file where System.out.print() will be executed and corresponding output will be displayed to the console.

## javaw(java without console output)
* We can use javaw command to run a java class file where System.out.print() will be executed but the corresponding output won't be displayed to the console.
* In general javaw command to run GUI based applications.

## javaws(java Web Start utility)
* We can use javaws to download a java application from the web and to start its execution.
* We can use javaws command as follows
```
javaws jnlp-url
```
* It downloads the application from specified URL and starts execution.
* The main advantage of this approach is every end-user will get updated version and enhancement will become easy because of centralized control.
* But javaws is deprecated in java 9 and removed in java 11.
* Because, Oracle decided to move away from "Deployment Technologies" (like Applets and Web Start) because they were becoming major security risks and most modern browsers had stopped supporting the necessary plugins