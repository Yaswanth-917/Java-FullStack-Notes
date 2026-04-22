# Generics
1. Introduction
2. Generic classes
3. Bounded Types
4. Generic Methods & Wild-card character(?)
5. Communication with Non-Generic Code
6. Conclusions

# Introduction
* The main objectives of Generics are to provide type-safety and to resolve type-casting problems.

Case1: Type-Safety
* Arrays are Type-Safe i.e., we can give the guarantee for the type of elements present inside Array.
* For example, if our programming requirement is to hold only String type of objects, we can choose String[].
* By mistake, if we are trying to add any other type of objects we will get compile time error.
```java
class Main{
    public static void main(String[] args) {
        String[] s = new String[10000];
        s[0]="Rudra";
        s[1]="VYR";
        // s[2]=new Integer(10);   //error: incompatible types: Integer cannot be converted to String
        s[2]="Vasudev";
    }
}
```
* Hence, String[] can contain only String type of objects.
* Due to this, we can give the guarantee for the type of elements present inside Array.
* Hence, Arrays are safe to use with respect to type i.e., Arrays are Type-Safe.
* But Collections are not Type-Safe i.e., we can not give the guarantee for the type of elements present inside Collection.
* For example, if our programming requirement is to hold only String type of objects and if we choose ArrayList, by mistake, if we are trying to add any other type of objects, then we won't get compile time error, but the program may fail at run time.
```java
import java.util.ArrayList;
class Main{
    public static void main(String[] args) {
        ArrayList l = new ArrayList();
        l.add("Rudra");
        l.add("VYR");
        l.add(new Integer(10));
        String name1 = (String)l.get(0);
        String name2 = (String)l.get(1);
        String name3 = (String)l.get(2);
    }
    /*
    Exception in thread "main" java.lang.ClassCastException: class java.lang.Integer cannot be cast to class java.lang.String
    */
}
```
* Hence, we can't give the guarantee for the type of elemets present inside Collection.
* Due to this, Collections are not safe to use with respect to type i.e., Collections are not Type-Safe.

Case2: Trype-Casting
* In the case of Arrays, at the time of retrieval, it is not required to perform Type-Casting because, there is a guarantee for the type of elements present inside Array.
```java
class Main{
    public static void main(String[] args) {
        String[] s = new String[10000];
        s[0]="Rudra";
        s[1]="VYR";
        String name1 = s[0];    //Type-Casting not required
    }
}
```
* But in the case of Collections, at the time of retrieval compulsory we should perform Type-Casting.
* Because there is no guarantee for the type of elements present inside Collection.
```java
import java.util.ArrayList;
class Main{
    public static void main(String[] args) {
        ArrayList l = new ArrayList();
        l.add("Rudra");
        l.add("VYR");
        l.add(new Integer(10));
        String name1 = l.get(0);    //Type-Casting is mandatory
        String name2 = l.get(1);    //Type-Casting is mandatory
        String name3 = l.get(2);    //Type-Casting is mandatory
    }
    /*
    error: incompatible types: Object cannot be converted to String
    */
}
```
* Hence, Type-Casting is a bigger headache in Collections.
* To overcome above problems of Collections, SUN people introduced Generic concept in 1.5 Version.
* Hence, the main objectives of Generics are to provide type-safety and to resolve type-casting problems.
* For example, to hold only String type of objects, we can create Generic version of ArrayList Object as follows
```java
ArrayList l = new ArrayList();
```
* For this ArrayList, we can add only String type of objects.
* By mistake, if we are trying to add any other type then we will get compile time error.
```java
l.add("Rudra");
l.add("VYR");
l.add(new Integer(10)); //error: incompatible types: Integer cannot be converted to String
l.add("Vasudev");
```
* Hence, through Generics we are getting Type-Safety.
* At the time of retrieval, we are not required to perform Type-Casting.
```java
import java.util.ArrayList;
class Main{
    public static void main(String[] args) {
        ArrayList<String> l = new ArrayList<String>();
        l.add("Rudra");
        String name1 = l.get(0);    //Type-Casting is not required
        
    }
}
```
* Hence through Generics, we can solve Type-Casting problem.

|ArrayList l = new ArrayList();|ArrayList<String> l = new ArrayList<String>();|
|---|---|
|It is a Non Generic Version of ArrayList Object|It is a Generic Version of ArrayList Object|
|For this ArrayList, we can add anytype of Object and hence it is not Type-Safe|For this ArrayList, we can add only String type of objects and hence it is Type-Safe|
|At the time of retrieval, compulsory we have to perform Type-Casting|At the time of retrieval, we are not required to perform Type-Casting|

## Conclusion
* Polymorphism concept is applicable only for the base type but not for parameter type(usage of parent reference to hold child object is called polymorphism).
```java
import java.util.*;
class Main {
    public static void main(String[] args) {
        ArrayList<String> l1 = new ArrayList<String>();
        List<String> l2 = new ArrayList<String>();
        Collection<String> l3 = new ArrayList<String>();
        ArrayList<Object> l4 = new ArrayList<String>(); //error: incompatible types: ArrayList<String> cannot be converted to ArrayList<Object> 
    }
}
```
* For the type parameter, we can provide any class or interface name but not primitives. If we are trying to provide primitive then we will get compile time error.
```java
import java.util.*;
class Main {
    public static void main(String[] args) {
        ArrayList<int> l4 = new ArrayList<int>();
    }
    /*
    error: unexpected type
    required: reference
    found:    int
    */
}
```

# Generic classes
* until 1.4 Version, a Non Generic Version of ArrayList class is declared as follows
```java
class ArrayList
{
    add(Object o);
    Object get(int index);
}
```
* The argument to add() is Object and hence, we can add any type of Object to the ArrayList.
* Due to this we are missing Type-Safety.
* The return type of get() is Object and hence at the time of retrieval, we have to perform Type-Casting.
* But in 1.5 Version, a Generic Version of ArrayList class is declared as follows
```java
class ArrayList<T>{ //T - Type parameter
    add(T t);
    T get(int index);
}
```
* Based on our runtime requirement, T will be replaced with our provided type.
* For example, to hold only String type of objects, a Generic version of ArrayList Object can be created as follows
```java
ArrayList<String> l=new ArrayList<String>();
```
* For this requirement, compiler considered version of ArrayList class is as follows
```java
class ArrayList<String>{
    add(String s);
    String get(int index);
}
```
* The argument to add() is String type.
* Hence, we can add only String type of objects.
* By mistake, if we are trying to add any other type we will get compile time error.
```java
import java.util.*;
class Main {
    public static void main(String[] args) {
        ArrayList<String> l=new ArrayList<String>();
        l.add("A");
        l.add(new Integer(10));  //error: incompatible types: int cannot be converted to String
    }
}
```
* Hence, through Generics we are getting Type-Safety.
* The return type of get() is String and hence, at the time of retrieval, we are not required to perform Type-Casting.
```java
import java.util.*;
class Main {
    public static void main(String[] args) {
        ArrayList<String> l = new ArrayList<String>();
        l.add("A");
        l.add("10");
        String name1 = l.get(0); // Type-Casting is not required
    }
}
```
* In Generics, we are associating a type parameter to the class. Such type of parameterized classes are nothing but Generic classes or Template classes.
* Based on our requirement, we can define our own Generic classes also.
```java
class Account<T>{}
Account<Gold> a1=new Account<Gold>();
Account<Silver> a2=new Account<Silver>();
```
```java
class Gen<T> {
    T obj;
    Gen(T obj) {
        this.obj = obj;
    }
    public void show() {
        System.out.println("The type of object is:" + obj.getClass().getName());
    }
    public T getObject() {
        return obj;
    }
}
class GenericsDemo {
    public static void main(String[] args) {
        Gen<Integer> g1 = new Gen<Integer>(10);
        g1.show();
        System.out.println(g1.getObject());
        Gen<String> g2 = new Gen<String>("Rudra");
        g2.show();
        System.out.println(g2.getObject());
        Gen<Double> g3 = new Gen<Double>(10.5);
        g3.show();
        System.out.println(g3.getObject());
    }
    /*
    The type of object is:java.lang.Integer
    10
    The type of object is:java.lang.String
    Rudra
    The type of object is:java.lang.Double
    10.5
    */
}
```

# Bounded Types
* We can Bound the Type parameter for a particular range by using extends keyword.
* Such types are called Bounded Types.
```java
class Test<T>{}
Test <Integer> t1=new Test< Integer>(); //valid
Test <String> t2=new Test < String>();  //valid
```
* As the Type parameter we can pass any type and there are no restrictions and hence it is Unbounded Type.
## Syntax For Bounded Type
```java
class Test<T extends X>
```
* X can be either class or interface.
* If X is a class then as the Type parameter we can pass either X type or its child classes.
* If X is an interface then as the Type Parameter we can pass either X type or its implementation classes.
```java
class Test<T extends Number> {}
class Main {
    public static void main(String[] args) {
        Test<Integer> t1 = new Test<Integer>();
        Test<String> t2 = new Test<String>();
    }
    /*
    error: type argument String is not within bounds of type-variable T
    */
}
```
```java
class Test<T extends Runnable> {}
class Test1 {
    public static void main(String[] args) {
        Test<Thread> t1 = new Test<Thread>();
        Test<Runnable> t1 = new Test<Runnable>();
        Test<Integer> t2 = new Test<Integer>();
    }
    /*
    error: type argument Integer is not within bounds of type-variable T
    */
}
```
* We can define Bounded types even in combination also.
```java
class Test<T extends Number&Runnable>{}
```
* As the type parameter we can take anything which should be child class of Number and should implements Runnable interface.
```java
class Test<T extends Runnable & Comparable>{} //valid
```
```java
class Test<T extends Number & Runnable & Comparable>{} //valid
```
```java
class Test<T extends Runnable & Number> {}    //invalid
//Because we have to take class 1st followed by interface next
```
```java
class Test<T extends Number & Thread>{} //invalid
//Because we can not extend more than one class simultaneously
```
## Conclusions
* We can define Bounded types only by using extends keyword and we can not use implements and super keywords. But, we can replace implements keyword purpose with extends keyword.
```java
class Main<T extends Number>{}    //valid
```
```java
class Main<T implements Runnable>{}   //invalid
```
```java
class Main<T extends Runnable>{}  //valid
```
```java
class Main<T super String>{}  //invalid
```
* As the Type parameter 'T' we can take any valid java identifier but it is convention to use T.
```java
class Main<T>{}   //valid
```
```java
class Main<X>{}   //valid
```
```java
class Main<A>{}   //valid
```
```java
class Main<Rudra>{}   //valid
```
* Based on our requirement, we can declare any number of Type parameters and all these Type parameters should be separated with ','.
```java
class Main<A,B>{}   //valid
```
```java
class Main<X,Y,Z>{}   //valid
```
```java
class HashMap<K,V>{}    //K - Key Type, V - Value Type
HashMap<Integer,String> h = new HashMap<Integer,String>();  //valid
```

# Generic Methods & Wild-card character(?)
```java
m1(ArrayList<String> l){}
```
* We can call this method by passing ArrayList of only String type.
* But within the method, we can add only String type of objects to the List.
* By mistake, if we are trying to add any other type then we will get compile time error.
```java
import java.util.ArrayList;
class Main{
    public static void m1(ArrayList<String> l){
        l.add("A");
        l.add(null);
        l.add(0);
    }
    /*
    error: incompatible types: int cannot be converted to String
    */
}
```
```java
m1(ArrayList<?> l){}
```
* We can call this method by passing ArrayList of any type.
* But within the method, we can not add anything to the List except null.
* Because, we don't know the type exactly.
* null is allowed because it is valid value for any type.
```java
import java.util.ArrayList;
class Main{
    public static void m1(ArrayList<?> l){
        l.add(10.5);    //invalid
        l.add("A"); //invalid
        l.add(10);  //invalid
        l.add(null);    //valid
    }
    /*
    error: incompatible types: double cannot be converted to CAP#1
        l.add(10.5);
              ^
    error: incompatible types: String cannot be converted to CAP#1
        l.add("A");
              ^
    error: incompatible types: int cannot be converted to CAP#1
        l.add(10);
              ^
    */
}
```
* This type of methods are best suitable for read only operation.
```java
m1(ArrayList<? Extends x> l){}
```
* x can be either class or interface.
* If x is a class then we can call these method by passing ArrayList of either x type or its child classes.
* If x is an interface then we can call these method by passing ArrayListof either x type or its implementation classes.
* But within the method, we can not add anything to the List except null.
* Because, we don't know the type of x exactly.
* This type of methods also best suitable for read only operation.
```java
m1(ArrayList<? super x> l){}
```
* x can be either class or interface.
* If x is a class, then we can call these method by passing ArrayList of either x type or its super classes.
* If x is an interface, then we can call this method by passing ArrayList of either x type or super class of implementation class of x.
![alt text](image.png)
* But within the method we can add x type of objects and null to the List.
```java
import java.util.ArrayList;
class Main{
    public static void m1(ArrayList<? super Runnable> l){
        Thread t = new Thread();
        l.add(t);   //valid
        l.add(null);    //valid
        l.add("A");
    }
    /*
    error: incompatible types: String cannot be converted to CAP#1
        l.add("A");
              ^
    */
}
```

Q. Which of the following declarations are allowed?
```java
ArrayList<String> l1=new ArrayList<String>();   //valid
```
```java
ArrayList<?> l2=new ArrayList<String>();    //valid
```
```java
ArrayList<?> l3=new ArrayList<Integer>();   //valid
```
```java
ArrayList<? extends Number> l4=new ArrayList<Integer>();    //valid
```
```java
ArrayList<? extends Number> l5 = new ArrayList<String>();
//error: incompatible types: ArrayList<String> cannot be converted to ArrayList<? extends Number>
```
```java
ArrayList<? super String> l6 = new ArrayList<Object>(); //valid
ArrayList<?> l7=new ArrayList<?>();
        /*
        error: unexpected type
         ArrayList<?> l7=new ArrayList<?>();
                                      ^
  required: class or interface without bounds
  found:    ?
        */
```
```java
ArrayList<?> l8=new ArrayList<? extends Number>();
        /*
        error: unexpected type
        ArrayList<?> l8=new ArrayList<? extends Number>();
                                     ^
  required: class or interface without bounds
  found:    ? extends Number
        */
```
* We can declare Type parameter either at class level or at method level.
## Declaring Type Parameter at class level
```java
class Test<T>
{
    //We can use 'T' within the class based on our requirement
}
```
## Declaring Type Parameter at method level
* We have to declare Type parameter just before return type.
```java
class Test{
    public <T> void m1(T obj){
        //We can use 'T' anywhere in the method based on our requirement
    }
}
```
* We can define Bounded types even at method level also.
```java
public <T extends Number> void m1(){}   //valid
```
```java
public <T extends Runnable> void m1(){}   //valid
```
```java
public <T extends Number & Runnable> void m1(){}   //valid
```
```java
public <T extends Comparable & Runnable> void m1(){}   //valid
```
```java
public <T extends Number & Comparable & Runnable> void m1(){}   //valid
```
```java
public <T extends Runnable & Number> void m1(){}    //invalid
//Because we have to take class 1st followed by interface next
```
```java
public <T extends Number & Thread> void m1(){}  //invalid
//Because we can not extend more than one class simultaneously
```

# Communication with Non-Generic Code
* If we send Generic Object to Non Generic area then it starts behaving like Non Generic Object.
* Similarly, if we send Non Generic Object to Generic area then it starts behaving like Generic Object i.e., location in which Object present based on that behavior will be defined.
```java
import java.util.ArrayList;
class Main {
    public static void main(String[] args) {
        //Generic Area
        ArrayList<String> l = new ArrayList<String>();
        l.add("Rudra");
        // l.add(10);  //error: incompatible types: int cannot be converted to String
        m1(l);
        System.out.println(l);  //[Rudra, 10, 10.5, true]
        // l.add(10.5);    //error: incompatible types: double cannot be converted to String
    }
    public static void m1(ArrayList l) {
        //Non Generic Area
        l.add(10);
        l.add(10.5);
        l.add(true);
    }
}
```

# Conclusions
* The main purpose of Generics is to provide Type-Safety and to resolve Type-Casting problems.
* Type-Safety and Type-Casting both are applicable at compile time.
* Hence, Generics concept also applicable only at compile time but not at runtime.
* At the time of compilation, as last step, Generics syntax will be removed and hence for the JVM, Generic syntax won't be available.
* Hence, the following declarations are equal.
```java
ArrayList l=new ArrayList<String>();
ArrayList l=new ArrayList<Integer>();
ArrayList l=new ArrayList<Double>();
ArrayList l=new ArrayList();
```
```java
import java.util.ArrayList;
class Test {
    public static void main(String[] args) {
        ArrayList l = new ArrayList<String>();
        l.add(10);
        l.add(10.5);
        l.add(true);
        System.out.println(l);  //[10, 10.5, true]
    }
}
```
* The followed declarations are equal.
```java
ArrayList<String> l1=new ArrayList();
ArrayList<String> l2=new ArrayList<String>();
```
* For these ArrayList objects, we can add only String type of objects.
```java
import java.util.ArrayList;

class Main {
    public void m1(ArrayList<String> l) {}
    public void m1(ArrayList<Integer> l) {}
    // /error: name clash: m1(ArrayList<Integer>) and m1(ArrayList<String>) have the same erasure 
}
```
## At Compile time
* Compile code normally by considering Generic syntax.
* Remove Generic syntax.
* Compile once again resultant code.