# enum(Enumeration)
* If we want to represent a group of named constants then we should go for enum.
```java
enum Month{
    JAN,FEB,MAR,APR,MAY,JUN,JUL,AUG,SEP,OCT,NOV,DEC;
}
```
```java
enum Icecream{
    Butterscotch, Chocolate, Vanilla, KesarPista;
}
```
* In enum, ";" is optional.
* The main objective of enum is to define our own data types(Enumerated data types).
* enum concept introduced in 1.5 Version.
* When compared with old languages enum, java enum is more powerful.
# Internal implementation Of enum
* every enum is Internally implemented by using class concept.
* Every enum constant is always public static final.
* Every enum constant represents an Object of the type enum.
![alt text](image.png)
# Declaration and Usage Of enum
* Every enum constant is always public static final and hence we can access enum constant in enum name.
```java
enum Icecream{
    Butterscotch, Chocolate, Vanilla, KesarPista;
}
class Main{
    public static void main(String[] args) {
        Icecream i = Icecream.Butterscotch;
        System.out.println(i);  //Butterscotch
    }
}
```
Note:
* Inside enum toString() is internally implemented to return name of the constant.
* We can declare enum either within the class or outside of the class but not inside a method.
* If we are trying to declare inside a method then we will get compile time error saying "enum types must not be local".
```java
enum Icecream{} //valid
class Main{}
```
```java
class Main{
    enum Icecream{} //valid
}
```
```java
class Main {
    public void m1() {
        enum Icecream {}
    }
    /*Upto Version 15
    Invalid
    */
   /*From Version 16
   valid
   */
}
```
* But from java 16 version it is valid to take enum inside a method.
* If we declare enum outside of the class, the applicable modifiers are public, default, strictfp.
* If we declare enum inside a class, the applicable modifiers are public, default, strictfp and private, protected, static.
* If we declare enum inside a method can not have access modifiers like public or private.

# enum vs switch()
* Until 1.4 Version, the allowed argument types for the switch statement are byte, short, char, int.
* But, from 1.5 Version onwards, corresponding wrapper classes and enum types are allowed.
* From 1.7 Version onwards String type also allowed.

|1.4 Version|1.5 Version|1.7 Version|
|---|---|---|
|byte|Byte||
|short|Short||
|char|Character|String|
|int|Integer||
||enum||

* Hence from 1.5 Version onwards, we can pass enum type as argument to switch statement.
```java
enum Icecream{
    Butterscotch, Chocolate, Vanilla, KesarPista;
}
class Main{
    public static void main(String[] args) {
        Icecream i = Icecream.KesarPista;
        switch (i) {
            case Butterscotch:
                System.out.println("It is soft and crunchy");
                break;
            case Chocolate:
                System.out.println("It is sweet and bitter");
                break;
            case Vanilla:
                System.out.println("It is plain");
                break;
            case KesarPista:
                System.out.println("It is dry fruit type");
                break;
            default:
                System.out.println("Other flavors are there");
                break;
        }
        /*
        It is dry fruit type
        */
    }
}
```
* If we pass enum type as argument to switch statement then every case label should valid enum constant.
* Otherwise we will get compile time error.
```java
enum Icecream{
    Butterscotch, Chocolate, Vanilla, KesarPista;
}
class Main{
    public static void main(String[] args) {
        Icecream i = Icecream.KesarPista;
        switch (i) {
            case Butterscotch:
            case Chocolate:
            case Vanilla:
            case Mango:
            default:
        }
        /*
        error: cannot find symbol
            case Mango:
                 ^
  symbol:   variable Mango
  location: class Main
        */
    }
}
```

# enum Vs inheritance
* Every enum is always direct child class of java.lang.enum and hence our enum can not extend any other enum(because, java won't provide support for multiple inheritance).
* Every enum is always final implicitly and hence for our enum, we can not create child enum.
* Because of above reasons, we can conclude inheritance concept not applicable for enum explicitly and we can not use extends keyword for enum.
```java
enum X{}
enum Y extends X{}  //Invalid
```
```java
enum X extends java.lang.Enum{} //Invalid
```
```java
class X{}
enum Y extends X{}  //Invalid
```
```java
enum X{}
class Y extends X{}
/*
error: cannot inherit from final X
error: enum classes are not extensible
*/
```
* Anyway an enum can implement any number of interfaces.
```java
interface X{}
enum Y implements X{}
```
# java.lang.Enum
* Every enum in java is direct child class of java.lang.Enum and hence this class acts as base class for all java enums.
* It is an abstract class and it is the direct child class of Object.
* It implements Serializable and Comparable interfaces.
## values()
* Every enum implicitly contains values() to listout all values present inside enum.
```java
Chocolate[] c = Chocolate.values();
```
Note: values() not present in java.lang.Enum and Object classes. enum keyword implicitly provides this method.
## ordinal()
* Inside enum, order of constants is important and we can represent this order by using ordinal value.
* We can find ordinal value of enum constant by using ordinal().
```java
public final int ordinal();
```
* ordinal value is 0 based like Array index.
```java
enum Icecream {
    Butterscotch, Chocolate, Vanilla, KesarPista;
}
class Main {
    public static void main(String args[]) {
        Icecream[] i = Icecream.values();
        for (Icecream i1 : i)
        {
            System.out.println(i1 + "-->" + i1.ordinal());
        }
    }
    /*
    Butterscotch-->0
    Chocolate-->1
    Vanilla-->2
    KesarPista-->3
    */
}
```
## Speciality of Java enum
* In old languages enum, we can take only constants.
* But in java enum, in addition to constants, we can take methods, constructors, normal variables, etc.
* Hence, java enum is more powerful than old languages enum.
* Even inside java enum, we can declare main() and we can run enum class directly from the command prompt.
```java
enum Icecream {
    Butterscotch, Chocolate, Vanilla, KesarPista;
    public static void main(String[] args) {
        System.out.println("main() called");
    }
    //main() called
}
```
Note:
* In addition to constants, if we are taking any extra member like a method then list of constants should be in the first line and should ends with ";".
```java
enum Icecream {
    Butterscotch, Chocolate, Vanilla, KesarPista;   //valid
    public static void m1() {}
}
```
```java
enum Icecream {
    Butterscotch, Chocolate, Vanilla, KesarPista   //invalid
    public static void m1() {}
}
```
```java
enum Icecream {
    public static void m1() {}
    Butterscotch, Chocolate, Vanilla, KesarPista;   //invalid
}
```
* Inside enum, if we are taking any extra member like a method, compulsory first line should contains atleast ";".
```java
enum Icecream {
    public static void m1() {}  //invalid
}
```
```java
enum Icecream {
    ;
    public static void m1() {}  //valid
}
```
* Anyway, an empty enum is a valid java syntax.
```java
enum Icecream{} //valid
```
```java
enum Icecream{
    ;   //valid
}
```
# Enum vs Constructor
* An enum can contain constructor.
* enum constructor will be executed separately for every enum constant at the time of enum class loading automatically.
```java
enum Icecream {
    Butterscotch, Chocolate, Vanilla, KesarPista;   //valid
    Icecream(){
        System.out.println("Constructor");
    }
}
class Main{
    public static void main(String[] args) {
        Icecream i = Icecream.Butterscotch; //Stmt1
        System.out.println("Hello");
    }
    /*
    Constructor
    Constructor
    Constructor
    Constructor
    Hello
    */
}
```
* If we comment stmt1 then output will be "Hello".
* We can not create enum Object directly and hence we can not invoke enum constructor directly.
```java
Icecream i = new Icecream();
//error: enum classes may not be instantiated 
```
```java
enum Icecream {
    Butterscotch(60), Chocolate(55), Vanilla(40), KesarPista;   //valid
    int price;
    Icecream(int price){
        this.price = price;
    }
    Icecream(){
        this.price = 50;
    }
    public int getPrice(){
        return price;
    }
}
class Main{
    public static void main(String[] args) {
        Icecream[] i = Icecream.values();
        for (Icecream i1 : i) {
            System.out.println(i1+"-->"+i1.getPrice());
        }
    }
    /*
    Butterscotch-->60
    Chocolate-->55
    Vanilla-->40
    KesarPista-->50
    */
}
```
```java
public static final Icecream Butterscotch = new Butterscotch(); //Butterscotch
```
```java
public static final Icecream Butterscotch = new Butterscotch(60); //Butterscotch(60)
```
Note: Inside enum, we can declare methods but should be concrete methods only and we can not declare abstract methods.

Case1:
* Every enum constant represents an Object of the type enum.
* Hence, whatever methods we can apply on normal java objects, can be applicable on enum constants also.
```java
Icecream.Butterscotch.equal(Icecream.Chocolate) //valid
Icecream.Butterscotch.hashCode()>Icecream.Chocolate.hashCode()  //valid
Icecream.Butterscotch<Icecream.Chocolate    //invalid
Icecream.Butterscotch.ordinal()<Icecream.Chocolate.ordinal()    //valid
```
Case2:
* If we want to use any class or interface directly from outside package, then the required import is normal import.
* If we want to access static members without class name, then the required import is static import.
```java
import java.util.ArrayList;
import static java.lang.Math.sqrt;
class Main{
    public static void main(String[] args) {
        ArrayList l = new ArrayList<>();
        System.out.println(sqrt(4));
    }
}
```

```java
//pack1/Icecream.java
package pack1;
public enum Icecream {
    Butterscotch, Chocolate, Vanilla, KesarPista;
}
```
```java
//pack2/Main1.java
package pack2;
// import pack1.*; (or)
import pack1.Butterscotch;
public class Main1 {
    public static void main(String[] args) {
        Icecream i = Icecream.Butterscotch;
        System.out.println(i);
    }
    //Butterscotch
}
```
```java
//pack3/Main2.java
package pack3;
// import static pack1.Icecream.Chocolate; (or)
import static pack1.Icecream.*;
public class Main2 {
    public static void main(String[] args) {
        System.out.println(Chocolate);
    }
    //Chocolate
}
```
```java
package pack4;
// For static import
// import static pack1.Icecream.Chocolate; (or)
import static pack1.Icecream.*;

//For normal import
// import pack1.Icecream; (or)
import pack1.*;

public class Main3 {
    public static void main(String[] args) {
        Icecream i = Icecream.Butterscotch;
        System.out.println(Chocolate);
    }
    //Chocolate
}
```
Case3:
```java
enum Color {
    BLUE,RED,GREEN;
    public void info() {
        System.out.println("Universal color");
    }
}
class Main {
    public static void main(String args[]) {
        Color[] c = Color.values();
        for (Color c1 : c) {
            c1.info();
        }
    }
    /*
    Universal color
    Universal color
    Universal color
    */
}
```
```java
enum Color {
    BLUE, RED {
        public void info() {
            System.out.println("Dangerous color");
        }
    },
    GREEN;
    public void info() {
        System.out.println("Universal color");
    }
}
class Main {
    public static void main(String args[]) {
        Color[] c = Color.values();
        for (Color c1 : c) {
            c1.info();
        }
    }
    /*
    Universal color
    Dangerous color
    Universal color
    */
}
```

# enum Vs Enum Vs Enumeration
## enum
* enum is a keyword in java which can be used to define a group of named constants.
## Enum
* Enum is a class in java present in java.lang package.
* Every enum in java should be direct child class of Enum class.
* Hence, this class acts as base class for all java enums.
## Enumeration
* Enumeration is an interface present in java.util package.
* We can use Enumeration Object to get objects one by one from the collection.