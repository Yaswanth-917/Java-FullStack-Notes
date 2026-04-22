1. Introduction
2. Object class
3. String class
4. StringBuffer class
5. StringBuilder class
6. Wrapper classes
7. Autoboxing & Autounboxing

# Introduction
* For writing any java program whether it is simple or complex the most commonly required classes and interfaces are grouped into a separate package which is nothing but java.lang package.
* We are not required to import java.lang package explicitly because all classes and interfaces present in lang package by default available to every java program.
# java.lang.Object
* The most commonly required methods for every java class(whether it is predefined class or customized class) are defined in a separate class which is nothing but Object class.
* Every class in java is the child class of Object either directly or indirectly so that Object class methods by default available to every java class.
* Hence Object class is considered as root of all java classes.

Note:
* If our class does not extend any other class then only our class is the direct child class of Object.
```java
class A{
}
```
![alt text](img1.png)
* If our class extends any other class then our class is indirect child class of Object which is known as multi-level inheritance but not multiple inheritance.

![alt text](image.png)

Conclusion: Either directly or indirectly, java won't provide support for multiple inheritance with respect to classes.

* Object class defines following 11 methods:
    1. public String toString();
    2. public native int hashCode();
    3. public boolean equals(Object o);
    4. protected native Object clone()throws CloneNotSupportedException;
    5. public final Class getClass();
    6. protected void finalize() throws Throwable;
    7. public final void wait() throws InterruptedException;
    8. public final native void wait(long ms)throws InterruptedException;
    9. public final void wait(long ms,int ns)throws InterruptedException;
    10. public final native void notify();
    11. public final native void notifyAll();

Note: Strictly speaking Object class contains 12 methods. The extra method is registerNatives.
```java
private static native void registerNatives();
```
* This method internally required for Object class and not available to the child classes. Hence, we are not required to consider this method.
## public String toString();
* We can use toString() to get String representation of an Object.
```java
String s = Obj.toString();
```
* Whenever we are trying are to print Object reference, internally toString() will be called.
```java
Student s = new Student();
System.out.println(s);  //System.out.println(s.toString());
```
* If our class does not contain toString() then Object class toString() will be executed.
```java
class Student {
    String name;
    int rollno;
    Student(String name, int rollno) {
        this.name = name;
        this.rollno = rollno;
    }
    public static void main(String args[]) {
        Student s1 = new Student("saicharan", 101);
        Student s2 = new Student("Rudra", 102);
        System.out.println(s1);
        System.out.println(s1.toString());
        System.out.println(s2);
    }
    /*
    Student@251a69d7
    Student@251a69d7
    Student@7344699f
    */
}
```
* In the above example, Object class toString() got executed which is implemented as follows
```java
public String toString(){
    return getClass().getName()+"@"+Integer.toHexString(hashCode());
}   //classname@hashcode_in_hexadecimal_form
```
* Based on our requirement, we can override toString() to provide our own string representation.
* For example, whenever we are trying to print Student Object reference to print his name and rollno, we have to override toString() as follows
```java
class Student {
    String name;
    int rollno;
    Student(String name, int rollno) {
        this.name = name;
        this.rollno = rollno;
    }
    public String toString(){
        return name+"@"+rollno;
    }
    public static void main(String args[]) {
        Student s1 = new Student("saicharan", 101);
        Student s2 = new Student("Rudra", 102);
        System.out.println(s1.toString());
        System.out.println(s2);
    }
    /*
    saicharan@101
    Rudra@102
    */
}
```
* In all Wrapper classes, in all Collection clsses, String class, StringBuffer & StringBuilder Classes toString() is overriden for meaningful String representation.
Hence, it is highly recommended to override toString() in our class also.
```java
class Main{
    public static void main(String[] args) {
        String s = new String("Rudra");
        System.out.println(s);
        Integer I = new Integer(10);
        System.out.println(I);
        ArrayList l = new ArrayList<>();
        l.add("A");
        l.add("B");
        System.out.println(l);
        Main m = new Main();
        System.out.println(m);
    }
    /*
    Rudra
    10
    [A, B]
    Main@251a69d7
    */
}
```
```java
class Main{
    public String toString(){
        return "Main";
    }
    public static void main(String[] args) {
        String s = new String("Rudra");
        System.out.println(s);
        Integer I = new Integer(10);
        System.out.println(I);
        ArrayList l = new ArrayList<>();
        l.add("A");
        l.add("B");
        System.out.println(l);
        Main m = new Main();
        System.out.println(m);
    }
    /*
    Rudra
    10
    [A, B]
    Main
    */
}
```
## public native int hashCode();
* For every Object, a unique number generated by JVM which is nothing but hashCode().
* hashCode() won't represent address of Object.
* JVM will use hashCode() while saving objects into hashing related data structures like hash table, hash map, hash set, etc.
* The main advantage of saving Objects based on hashCode() is search operation will become easy(The most powerful search algorithm upto today is hashing).
* If we are giving the chance to Object class hashCode(), it will generates hashCode() based on address of the Object.
* It does not mean hashCode() represents address of the Object.
* Based on our requirement, we can override hashCode() in our class to generate our own hashCode().
* Overriding hashCode() is said to be proper if and only if for every Object we have to generate a Unique number as hashCode().
```java
class Student{
    //Few Lines Of Code
    public int hashCode(){
        return 100;
        /*Improper Way
        This is improper way of overriding hashCode() because for all student Objects we are generating same number as hashCode().
        */
    }
}
```
```java
class Student{
    //Few Lines Of Code
    public int hashCode(){
        return rollno;
        /*Proper Way
        This is proper way of overriding hashCode() because we are generating a different hashCode() for every Object.
        */
    }
}
```
### toString() Vs hashCode()
* If we are giving the chance to Object class toString(), it will internally calls hashCode().
* If we are overriding toString() then out toString() may not call hashCode().
```java
class Main{
    int i;
    Main(int i){
        this.i = i;
    }
    public static void main(String[] args) {
        Main m1 = new Main(10);
        Main m2 = new Main(100);
        System.out.println(m1);
        System.out.println(m2);
    }
    /*
    Main@251a69d7
    Main@7344699f
    */
}
/*
Object - toString()
Object - hashCode()
*/
```
```java
class Main{
    int i;
    Main(int i){
        this.i = i;
    }
    public int hashCode(){
        return i;
    }
    public static void main(String[] args) {
        Main m1 = new Main(10);
        Main m2 = new Main(100);
        System.out.println(m1);
        System.out.println(m2);
    }
    /*
    Main@a
    Main@64
    */
}
/*
Object - toString()
Main - hashCode()
*/
```
```java
class Main{
    int i;
    Main(int i){
        this.i = i;
    }
    public String toString(){
        return i+"";
    }
    public int hashCode(){
        return i;
    }
    public static void main(String[] args) {
        Main m1 = new Main(10);
        Main m2 = new Main(100);
        System.out.println(m1);
        System.out.println(m2);
    }
    /*
    10
    100
    */
}
/*
Main - toString()
*/
```

## public boolean equals(Object o);
* We can use equals() to check equality of 2 Objects.
```java
obj1.equals(obj2)
```
* If our class does not contain equals() then Object class equals() will be executed.
```java
class Student {
    String name;
    int roll;
    Student(String name, int roll) {
        this.name = name;
        this.roll = roll;
    }
    public static void main(String[] args) {
        Student s1 = new Student("Rudra", 101);
        Student s2 = new Student("Vasudev", 102);
        Student s3 = new Student("Rudra", 101);
        Student s4 = s1;
        System.out.println(s1.equals(s2));
        System.out.println(s1.equals(s3));
        System.out.println(s1.equals(s4));
    }
    /*
    false
    false
    true
    */
}
```
* In the above example, Object class equals() got executed which is meant for reference comparison (Address Comparison) i.e., if 2 references pointing to the same Object then only .equals() returns true.
* Based on our requirement, we can override equals() for content comparison.
* While overriding equals() for content comparison, we have to take care about the following.
    * What is the meaning of equality i.e., whether we have to check only names or only roll numbers or both.
    * If we are passing different type of Object, our equals() should not raise ClassCastException that is we have to handle ClassCastException to return false.
    * If we are passing null argument then our equals() should not raise NullPointerException i.e., we have to handle NullPointerException to return false.
    * The following is the proper way of overriding equals() for Student class content comparsion.
```java
class Student {
    String name;
    int roll;
    Student(String name, int roll) {
        this.name = name;
        this.roll = roll;
    }
    public boolean equals(Object obj) {
        try {
            String name1 = this.name;
            int roll1 = this.roll;
            Student s2 = (Student) obj;
            String name2 = s2.name;
            int roll2 = s2.roll;
            if (name1.equals(name2) && roll1 == roll2) {
                return true;
            } else
                return false;
        } catch (ClassCastException e) {
            return false;
        } catch (NullPointerException e) {
            return false;
        }
    }
    public static void main(String[] args) {
        Student s1 = new Student("Rudra", 101);
        Student s2 = new Student("Vasudev", 102);
        Student s3 = new Student("Rudra", 101);
        Student s4 = s1;
        System.out.println(s1.equals(s2));
        System.out.println(s1.equals(s3));
        System.out.println(s1.equals(s4));
        System.out.println(s1.equals("Rudra"));
        //This line will raise ClassCastException without catch block
        System.out.println(s1.equals(null));
        //This line will raise NullPointerException without catch block
    }
    /*
    false
    true
    true
    false
    false
     */
}
```
### Simplified version of equals() method
```java
public boolean equals(Object obj) {
    try {
        Student s = (Student)obj;
        if (name.equals(s.name) && roll == s.roll) {
            return true;
        } else
            return false;
    } catch (ClassCastException e) {
        return false;
    } catch (NullPointerException e) {
        return false;
    }
}
```
### More simplified version of equals() method
```java
public boolean equals(Object obj) {
    try {
        if(obj instanceof Student){
            Student s = (Student)obj;
            if (name.equals(s.name) && roll == s.roll) {
                return true;
            } else{
                return false;
            }
        }
        return false;   
    } catch (ClassCastException e) {
        return false;
    } catch (NullPointerException e) {
        return false;
    }
}
```
Note: To make above equals() more efficient, we have to write the following code at the beginning inside equals().
```java
if(obj==this)
    return true;
```
* According to this, if both references pointing to the same Object then without performing any comparison equals() returns true directly.
```java
String s1 = new String("Rudra");
String s2 = new String("Rudra");
System.out.println(s1==s2); //false
System.out.println(s1.equals(s2)); //true
```
* In String class, equals() is overriden for content comparison. Hence, even though Objects are different, if content is same then equals() returns true.
```java
StringBuffer sb1 = new StringBuffer("Rudra");
StringBuffer sb2 = new StringBuffer("Rudra");
System.out.println(s1==s2); //false
System.out.println(s1.equals(s2));//false
```
* In StringBuffer, equals() is not overriden for content comparison. Hence, if objects are different equals() returns false even though content is same.
### Relationship between == and equals()
* If 2 objects are equal by == then these objects are always equal by equals() i.e., if r1==r2 is true then r1.equals(r2) is always true.
* If 2 objects are not equal by == then we can not conclude anything about equals(). It may returns true or false i.e., if r1==r2 is false, then r1.equals(r2) may return true or false and we can not expect exactly.
* If 2 objects are equal by equals() then we can not conclude anything about ==. It may returns true or false i.e., if r1.equals(r2) is true then we can not conclude anything about r1==r2. It may returns true or false.
* If 2 objects are not equal by equals() then these objects are always not equal by == operator i.e., if r1.equals(r2) is false then r1==r2 is always false.
### Differences between == and equals()
* To use ==, compulsory there should be some relation between argument types (either child to parent or parent to child or same type). Otherwise, we will get compile time error saying incomparable types.
* If there is no relation between argument types then equals() method won't raise any compile time or run time errors. Simply it returns false.
```java
class Main{
    public static void main(String[] args) {
        String s1 = new String("Rudra");
        String s2 = new String("Rudra");
        StringBuffer sb1 = new StringBuffer("Rudra");
        StringBuffer sb2 = new StringBuffer("Rudra");
        System.out.println(s1==s2); //false
        System.out.println(s1.equals(s2));  //true
        System.out.println(sb1==sb2);   //false
        System.out.println(sb1.equals(sb2));    //false
        System.out.println(s1==sb1); //error: incomparable types: String and StringBuffer
        System.out.println(s1.equals(sb1)); //false
    }
}
```
|==|equals()|
|---|---|
|It is an operator applicable for both primitives and Object types|It is a method applicable only for Object types but not for primitives|
|In the case of Object references, == meant for reference comparison(address comparison)|By default, equals() present in Object class also meant for reference comparison|
|We can not override == for content comparison|We can override equals() for content comparison|
|To use ==, compulsory there should be relation between argument types(either child to parent or parent to child or same type). Otherwise we will get compile time error saying incomparable types|If there is no relation between argument types then equals() won't raise any compile time or run time errors and simply returns false|

* In general, we can use == for reference comparison and equals() for content comparison.
* For any Object reference r, r==null and r.equals(null) always returns false.
```java
class Main {
    public static void main(String[] args) {
        Thread t = new Thread();
        System.out.println(t==null);
        System.out.println(t.equals(null));
    }
    /*
    false
    false
    */
}
```
Note: Hashing related data structures follow the following fundamental rule. Two equivalent Objects should be placed in same bucket but all Objects present in the same bucket need not be equal.
### Contract between equals() and hashCode()
* If 2 Objects are equal by equals() then their hashcodes must be equal i.e., 2 equivalent Objects should have same hash code i.e., if r1.equals(r2) is true then r1.hashcode()==r2.hashcode() is always true.
* Object class equals() and hashcode() follows above contract hence whenever we are overriding equals(), compulsory we should override hashcode() to satisfy above contract(i.e., 2 equivalent Objects should have same hashcode).
* If 2 Objects are not equal by equals() then there is no restriction on hashcodes. May be equal or may not be equal.
* If hashcodes of 2 Objects are equal then we can not conclude anything about equals(). It may returns true or false.
* If hashcodes of 2 Objects are not equal then these Objects are always not equal by equals().

Note: To satisfy contract between equals() and hashcode(), whenever we are overriding .equals method compulsory we have to override hashcode(). Otherwise we won't get any compile time or run time errors but it is not a good programming practice.
* In String class, equals() is overriden for content comparison and hence hashcode() is also overridden to generate hashcode based on content.
```java
class Main {
    public static void main(String[] args) {
        String s1 = new String("Rudra");
        String s2 = new String("Rudra");
        System.out.println(s1.equals(s2));
        System.out.println(s1.hashCode());
        System.out.println(s2.hashCode());
    }
    /*
    true
    79314000
    79314000
    */
}
```
* In StringBuffer, equals() is not overridden for content comparison and hence hashcode() is also not overridden.
```java
class Main {
    public static void main(String[] args) {
        StringBuffer sb1 = new StringBuffer("Rudra");
        StringBuffer sb2 = new StringBuffer("Rudra");
        System.out.println(sb1.equals(sb2));
        System.out.println(sb1.hashCode());
        System.out.println(sb2.hashCode());
    }
    /*
    false
    622488023
    1933863327
    */
}
```
Q. Consider the following person class.
```java
class Person {
    String name;
    int age;
    Person(String name, int age) {
        this.name = name;
        this.age = age;
    }
    public boolean equals(Object o) {
        if (this == o)
            return true;
        if (o instanceof Person) {
            Person p = (Person) o;
            if (name.equals(p.name) && age == p.age)
                return true;
            else
                return false;
        }
        return false;
    }
    public static void main(String[] args) {
        Person p1 = new Person("vijayabhaskar", 101);
        Person p2 = new Person("vijayabhaskar", 101);
        Integer i = new Integer(102);
        System.out.println(p1.equals(p2));
        System.out.println(p1.equals(i));
    }
}
```
Which of the following is appropriate way of overriding hashCode() method?
```java
public int hashCode(){
    return 100;
}   //Invalid
```
```java
public int hashCode(){
    return age+ssno;
}   //Invalid
```
```java
public int hashCode(){
    return name.hashCode()+age;
}   //Valid
```
```java
No Restrictions //Invalid
```
Note:
* Based on which parameter we override equals(), it is highly recommended to use same parameters while overriding hashCode() also.
* In all Collection classes, in all wrapper classes and in String vlass equals() is overriden for content comparison. Hence it is highly recommended override equals() in our class also for content comparison.

## protected native Object clone() throws CloneNotSupportedException;
* The process of creating exactly duplicate Object is called cloning.
* The main purpose of cloning is to maintain backup copy and to preserve state of an object.
* We can perform cloning by using clone() of Object class.
```java
protected native Object clone() throws CloneNotSupportedException
```
```java
class Main implements Cloneable{    //->3
    //Exception in thread "main" java.lang.CloneNotSupportedException: Main
    int i = 10;
    int j = 20;
    public static void main(String[] args) throws CloneNotSupportedException{ //->2
        //error: unreported exception CloneNotSupportedException; must be caught or declared to be thrown
        Main t1 = new Main();
        Main t2 = (Main)t1.clone(); //->1
        //incompatible types: Object cannot be converted to Main
        t2.i = 888;
        t2.j = 999;
        System.out.println(t1.i + "---" + t1.j);
        System.out.println(t2.i + "---" + t2.j);
    }
    /*
    10---20
    888---999
    */
}
```
![alt text](image-1.png)

* We can perform cloning only for Cloneable objects.
* An object is said to be Cloneable if and only if the corresponding class implements Cloneable interface.
* Cloneable interface present in java.lang package and does not contain any methods. It is a marker interface where the required ability will be provided automatically by the JVM.
* If we are trying to perform cloning for non-clonable objects then we will get RuntimeException saying CloneNotSupportedException.
### Shallow Cloning vs Deep Cloning
#### Shallow Cloning
![alt text](img-2.png)
Dog d2 = (Dog)d1.clone();

* The process of creating bitwise copy of an object is called Shallow Cloning .
* If the main object contain primitive variables then exactly duplicate copies will be created in cloned object.
* If the main object contain any reference variable then the corresponding object won't be created just duplicate reference variable will be created pointing to old contained object.
* Object class clone() meant for Shallow Cloning
```java
class Cat {
    int j;
    Cat(int j) {
        this.j = j;
    }
}
class Dog implements Cloneable {
    Cat c;
    int i;
    Dog(Cat c, int i) {
        this.c = c;
        this.i = i;
    }
    public Object clone() throws CloneNotSupportedException {
        return super.clone();
    }
}
class Main {
    public static void main(String[] args) throws CloneNotSupportedException{
        Cat c = new Cat(20);
        Dog d1 = new Dog(c, 10);
        System.out.println(d1.i + "......" + d1.c.j); // 10......20

        Dog d2 = (Dog) d1.clone();
        d1.i = 888;
        d1.c.j = 999;
        System.out.println(d2.i + "......" + d2.c.j); // 10......999
    }
    /*
    10......20
    10......999
    */
}
```
![alt text](img-2.png)

* In Shallow Cloning, by using cloned Object reference, if we perform any change to the contained Object then those changes will be reflected to the main Object.
* To overcome this problem, we should go for Deep Cloning.
#### Deep Cloning
![alt text](<Screenshot 2026-04-06 000420.png>)
Dog d2 = (Dog)d1.clone();

* The process of creating exactly independent duplicate object(including contained objects also) is called deep cloning.
* In Deep cloning, if main object contain any primitive variables then in the cloned Object duplicate copies will be created.
* If the main Object contain any reference variable then the corresponding contained objects will be created in the cloned copy.
* By default, Object class clone() meant for shallow cloning. But, we can implement deep cloning explicitly by overriding clone() in our class.
```java
class Cat {
    int j;
    Cat(int j) {
        this.j = j;
    }
}
class Dog implements Cloneable {
    Cat c;
    int i;
    Dog(Cat c, int i) {
        this.c = c;
        this.i = i;
    }
    public Object clone() throws CloneNotSupportedException {
        Cat c1 = new Cat(c.j);
        Dog d1 = new Dog(c1, i);
        return d1;
    }
}
class Main{
    public static void main(String[] args) throws CloneNotSupportedException{
        Cat c = new Cat(20);
        Dog d1 = new Dog(c, 10);
        System.out.println(d1.i + "......" + d1.c.j); // 10......20
        Dog d2 = (Dog)d1.clone();
        d1.i = 888;
        d1.c.j = 999;
        System.out.println(d2.i + "......" + d2.c.j); // 10......20
    }
    /*
    10......20
    10......20
    */
}
```
![alt text](<Screenshot 2026-04-06 000420.png>)

* By using cloned object reference if we perform any change to the contained Object, then those changes won't be reflected to the main Object.

Q. Which cloning is best?
* If the Object contain only primitive variable then Shallow Cloning is the best choice.
* If the Object contain reference variables then Deep cloning is the best choice.

## public final Class getClass();
* We can use getClass() to get runtime class definition of an Object.
```java
public final Class getClass();
```
* By using this class Class Object, we can access class level properties like fully qualified name of the class, methods information, constructors information, etc.
```java
import java.lang.reflect.Method;
class Main{
    public static void main(String[] args) {
        int count = 0;
        Object o = new String("Rudra");
        Class c = o.getClass();
        System.out.println("Fully Qualified Name of Class: "+c.getName());
        Method[] m = c.getDeclaredMethods();
        System.out.println("Methods Information:");
        for (Method m1 : m) {
            count++;
            System.out.println(m1.getName());
        }
        System.out.println("The no.of Methods: "+count);
    }
    /*
    Fully Qualified Name of Class: java.lang.String
    Methods Information:
    value
    equals
    length
    toString
    checkIndex
    hashCode
    getChars
    compareTo
    compareTo
    indexOf
    .
    .
    .
    lambda$indent$2
    lambda$indent$1
    lambda$indent$0
    The no.of Methods: 151
    */
}
```
* To display Database Vendor specific connection interface implemented class name.
```java
Connection con = DriverManager.getConnection("...");
System.out.println(con.getClass().getName());
```
Note: 
* After loading every .class file JVM will create an Object of the type java.lang.Class in the heap area. Programmer can use this class Object to get class level information.
* We can use getClass() very frequently in reflection API.
## finalize()
* Just before destroying an Object, Garbage Collector calls finalize() to perform cleanup activities.
* Once finalize() completes automatically Garbage Collector destroys that Object.

## wait(), notify(), notifyAll()
* We can use these methods for inter thread communication.
* The Thread which is expecting updation, it is responsible to call wait(), then immediately the thread will entered into waiting state.
* The thread which is responsible to perform updation, after performing updation the thread can call notify().
* The waiting thread will get that notification and continue its execution with those updates.

# java.lang.String
Case1:  
```java
class Main{
    public static void main(String[] args) {
        String s = new String("Rudra");
        s.concat("Vasudev");
        System.out.println(s);  //Rudra
    }
}
```
* Once we creates a String Object we cannot perform any changes in the existing Object.
* If we are trying to perform any change with those changes a new Object will be created.
* This non-changable behavior is nothing but immutability of String.
![alt text](image-2.png)

```java
class Main{
    public static void main(String[] args) {
        StringBuffer sb = new StringBuffer("Rudra");
        sb.append("Vasudev");
        System.out.println(sb);  //RudraVasudev
    }
}
```
* Once we creates StringBuffer Object, we can perform any change in the existing Object.
* This changable behavior is nothing but mutability of the StringBuffer Object.
![alt text](image-3.png)

Case2:
```java
class Main{
    public static void main(String[] args) {
        String s1 = new String("Rudra");
        String s2 = new String("Rudra");
        System.out.println(s1==s2);
        System.out.println(s1.equals(s2));
    }
    /*
    false
    true
    */
}
```
![alt text](image-4.png)
* In String class, equals() is overridden for Content comparison.
* Hence, even though Objects are different if content is same equals() returns true.

```java
class Main{
    public static void main(String[] args) {
        StringBuffer sb1 = new StringBuffer("Rudra");
        StringBuffer sb2 = new StringBuffer("Rudra");
        System.out.println(sb1==sb2);
        System.out.println(sb1.equals(sb2));
    }
    /*
    false
    false
    */
}
```
![alt text](image-5.png)
* In StringBuffer class, equals() is not overriden for content comparison.
* Hence, Object class equals() got executed which is meant for reference comparison (address comparison).
* Due to this, if Objects are different, equals() will returns false even though content is same.

Case3:
```java
String s = new String("Rudra");
```
* In this case 2 Objects will be created, 1 in heap area and other in SCP(String Constant Pool) and s is always pointing to heap Object.
![alt text](image-6.png)

```java
String s = "Rudra";
```
* In this case only 1 Object will be created in SCP and s is always pointing to that Object.
![alt text](image-7.png)


Note:
* Object creation in SCP is optional. First it will check is there any Object already present in SCP with required content. If Object already present then existing Object will be reused. If Object not already available, then only a new Object will be created. But, this rule is applicable only for SCP but not for the Heap.
* Garbage Collector is not allowed to access SCP area. Hence, even though Object does not contain reference variable, it is not eligible for Garbage Collector if it is present in SCP area.
* All SCP Objects will be destroyed automatically at the time of JVM shutdown.

```java
String s1 = new String("Rudra");
String s2 = new String("Rudra");
String s3 = "Rudra";
String s4 = "Rudra";
```
![alt text](image-8.png)
* Whenever we are using "new" operator compulsory a new Object will be created in the Heap area. Hence, there may be a chance of existing 2 objects with same content in the heap area but there is no chance of existing two objects with same content on SCP i.e., duplicate objects possible in the heap but not in SCP.

```java
class Main {
    public static void main(String[] args) {
        String s1 = new String("Rudra");
        s1.concat("Vasudev");
        String s2 = s1.concat("Yaswanth");
        s1 = s1.concat("VYR");
        System.out.println(s1);
        System.out.println(s2);
    }
    /*
    RudraVYR
    RudraYaswanth
    */
}
```
![alt text](<Screenshot 2026-04-06 133141.png>)

* For every String Constant one object will be placed in SCP. * Because of runtime operation if an object is required to create that object will be placed only in the heap but not SCP.

```java
class Main {
    public static void main(String[] args) {
        String s1 = new String("spring");
        s1.concat("fall");
        String s2 = s1.concat("summer");
        s1 = s1.concat("winter");
        System.out.println(s1);
        System.out.println(s2);

    }
    /*
    springwinter
    springsummer
     */
}
```
![alt text](image-9.png)

```java
class Main {
    public static void main(String[] args) {
        String s1 = new String("you cannot change me!");
        String s2 = new String("you cannot change me!");
        System.out.println(s1 == s2);
        String s3 = "you cannot change me!";
        System.out.println(s1 == s3);
        String s4 = "you cannot change me!";
        System.out.println(s3 == s4);
        String s5 = "you cannot " + "change me!";   //->1
        //stmt1 operation will be performed at compile time only because both arguments are compile time constants.
        System.out.println(s3 == s5);
        String s6 = "you cannot ";
        String s7 = s6 + "change me!";  //->2
        //Stmt2 operation will be performed at run time only because atleast one argument is normal variable.
        System.out.println(s3 == s7);
        final String s8 = "you cannot ";
        String s9 = s8 + "change me!";  //->3
        //stmt3 operation will be performed at compile time only because both arguments are compile time constants.
        System.out.println(s3 == s9);
        System.out.println(s6 == s8);
    }
    /*
    false
    false
    true
    true
    false
    true
    true
    */
}
```
![alt text](image-10.png)

## Interning of String Objects
* we can use intern() to get corresponding SCP Object reference by using heap Object reference.
* By using heap object reference, if we want to get corresponding SCP object, then we should go for intern() method. 
```java
class Main {
    public static void main(String[] args) {
        String s1 = new String("Rudra");
        String s2 = s1.intern();
        System.out.println(s1 == s2);
        String s3 = "Rudra";
        System.out.println(s2 == s3);
    }
    /*
    false
    true
    */
}
```
![alt text](<Screenshot 2026-04-06 141042.png>)

* If the corresponding SCP Object is not available then intern() itself will create the corresponding SCP Object.
```java
class Main {
    public static void main(String[] args) {
        String s1 = new String("Rudra");
        String s2 = s1.concat("Vasudev");
        String s3 = s2.intern();
        System.out.println(s2==s3);
        String s4 = "RudraVasudev";
        System.out.println(s3 == s4);
    }
    /*
    true
    true
    */
}
```
![alt text](<Screenshot 2026-04-06 153722.png>)

## Importance of String Constant Pool (SCP)
![alt text](<Screenshot 2026-04-06 154215.png>)

* In our program, if a String Object is repeatedly required then it is not recommended to create separate Object for every requirement because, it creates performance and memory problems.
* Instead of creating a separate Object for every requirement, we have to create only one Object and we can reuse the same Object for every requirement so that performance and memory utilization will be improved.
* This thing is possible of SCP. Hence, the main advantages of SCP are memory utilization and performance will be improved.
* but, the main problem with SCP is has several references pointing to the same Object, by using 1 reference if we are trying to change the content then remaining references will be affected.
* To overcome this problem SUN people implemented String Objects as Immutable i.e., once we creates a String Object, we can not perform any changes in the existing Objects.
* If we are trying to perform any changes with those changes a new Object will be created.
* hence SCP is the only reason for immutability of String Objects.
## Frequently Asked Questions
1. What is the difference between String and StringBuffer?
2. Explain about immutability and mutability with an example.
3. what is the difference between String s=new String("durga"); and String s="durga";
4. Other than immutability and mutability is any other difference b/w String and StringBuffer?
    * equals()
5. What is SCP?
    * It is a specially designed memory area for String Objects.
6. What is the advantage of SCP?
7. What is the disadvantage of SCP?
8. Why SCP like concept is available only for String but not for StringBuffer?
    * String object is the most commonly used object and hence SUN people provided a specially designed memory area like SCP to improve memory utilization and performance.
    * But StringBuffer object is not commonly used object and hence specially designed memory area is not required.
9. Why String objects are immutable where as StringBuffer objects are mutable?
    * In the case of String because of SCP a single Object can be referenced by multiple references. By using 1 reference, if we are allowed to change the content in existing Object then remaining references will be effected. To overcome this problem, SUN people implemented String Objects as immutable.
    * According to this, once we creates a String Object we can not perform any changes in the existing Object. If we are trying to perform any changes, with those changes a new Object will be created.
    * But in StringBuffer there is no concept like SCP. Hence, for every requirement a separate Object will be created by using one reference. If we are trying to change the content then there is no effect on remaining references. Hence, immutability concept not required for the StringBuffer.
10. In addition to String objects any other objects are immutable in java?
    * In addition to String Objects, all Wrapper class Objects also immutable in java.
11. Is it possible to create our own immutable class?
    * Yes
12. How to create our own immutable class? Explain with an example.
13. Immutable means non-changable where as final means also non-changable .Then what is the difference between final and immutable?

## Constructors of String class
```java
String s=new String();
```
* Creates an empty String Object.
```java
String s=new String(String literals);
```
* To create an equivalent String object for the given String literal on the heap.
```java
String s=new String(StringBuffer sb);
```
* Creates an equivalent String object for the given StringBuffer.
```java
String s=new String(char[] ch);
```
* creates an equivalent String object for the given char[ ] array.
```java
class Main {
    public static void main(String[] args) {
        char[] ch = { 'a', 'b', 'c' };
        String s = new String(ch);
        System.out.println(ch);// abc
    }
}
```
```java
String s=new String(byte[] b);
```
* Create an equivalent String object for the given byte[] array.
```java
class Main {
    public static void main(String[] args) {
        byte[] b = { 100, 101, 102, 103 };
        String s = new String(b);
        System.out.println(s);// defg
    }
}
```
## Important Methods of String class
```java
public char charAt(int index); 
```
* Returns the character locating at specified index.
```java
class Main {
    public static void main(String[] args) {
        String s = "Rudra";
        System.out.println(s.charAt(3));
        System.out.println(s.charAt(100));
    }
    /*
    r
    Exception in thread "main" java.lang.StringIndexOutOfBoundsException: Index 100 out of bounds for length 5
    */
}
```
```java
public String concat(String str);
```
* The overloaded "+" and "+=" operators also meant for concatenation purpose only. 
```java
class Main {
    public static void main(String[] args) {
        String s = "Rudra";
        s = s.concat("Vasudev");
        // s=s+"Vasudev";
        // s+="Vasudev";
        System.out.println(s);// RudraVasudev
    }
}
```

```java
public boolean equals(Object o); 
```
* To perform content comparison where case is important.
* This is overriding version of Object class equals().

```java
public boolean equalsIgnoreCase(String s);
```
* To perform content comparison where case is not important.
```java
class Main {
    public static void main(String[] args) {
        String s = "java";
        System.out.println(s.equals("JAVA"));
        System.out.println(s.equalsIgnoreCase("JAVA"));
    }
    /*
    false
    true
    */
}
```
Note: In general, we can use equalsIgonreCase() to validate usernames where case is not important whereas we can use equals() to validate password where case is important.

```java
public String substring(int begin);
```
* Return substring from begin index to end of the string.

```java
public String substring(int begin, int end);
```
* Returns the substring from begin index to end-1 index.
```java
class Main {
    public static void main(String[] args) {
        String s = "VasudevRudra";
        System.out.println(s.substring(3));
        System.out.println(s.substring(2,6));
    }
    /*
    udevRudra
    sude
    */
}
```

```java
public int length();
```
* Returns the number of characters present in the string.
```java
class Main {
    public static void main(String[] args) {
        String s = "VasudevRudra";
        System.out.println(s.length()); //12
        System.out.println(s.length);
        /*
        error: cannot find symbol
        System.out.println(s.length);
                            ^
  symbol:   variable length
  location: variable s of type String
        */
    }
}
```
Note: length is the variable applicable for arrays but not for String Objects where as length() method is applicable for String objects but not for arrays. 

```java
public String replace(char old, char new);
```
* To replace every old character with a new character.
```java
class Main {
    public static void main(String[] args) {
        String s = "ababab";
        System.out.println(s.replace('a', 'b'));
    }
    //bbbbbb
}
```

```java
public String toLowerCase();
```
* Converts the all characters of the string to lowercase.
```java
class Main {
    public static void main(String[] args) {
        String s = "VasudevRudra";
        System.out.println(s.toLowerCase());
    }
    //vasudevrudra
}
```

```java
public String toUpperCase();
```
* Converts the all characters of the string to uppercase.
```java
class Main {
    public static void main(String[] args) {
        String s = "VasudevRudra";
        System.out.println(s.toUpperCase());
    }
    //VASUDEVRUDRA
}
```

```java
public String trim();
```
* To remove the blank space present at beginning and end of the String but not middle blank spaces.
```java
class Main {
    public static void main(String[] args) {
        String s = "          Vasudev Rudra              ";
        System.out.println(s.trim());
    }
    //Vasudev Rudra
}
```

```java
public int indexOf(char ch); 
```
* It returns index of 1st occurrence of the specified character if the specified character is not available then return -1.
```java
class Main {
    public static void main(String[] args) {
        String s = "Vasudev Rudra";
        System.out.println(s.indexOf("a"));
        System.out.println(s.indexOf("z"));
    }
    /*
    1
    -1
    */
}
```

```java
public int lastIndexOf(Char ch);
```
* It returns index of last occurrence of the specified character if the specified character is not available then return -1.
```java
class Main {
    public static void main(String[] args) {
        String s = "Vasudev Rudra";
        System.out.println(s.lastIndexOf("a"));
        System.out.println(s.lastIndexOf("z"));
    }
    /*
    12
    -1
    */
}
```
Note:
* Because of runtime operation if there is a change in content, then with those changes a new object will be created only on the heap but not in SCP.
* If there is no change in content, then existing Object will be reused and new Object won't be created.
* This rule is same whether object present on the Heap or SCP.
```java
class Main {
    public static void main(String[] args) {
        String s1 = "rudra";
        String s2 = s1.toUpperCase();
        String s3 = s1.toLowerCase();
        System.out.println(s1 == s2);
        System.out.println(s1 == s3);
    }
    /*
    false
    true
    */
}
```
![alt text](<Screenshot 2026-04-06 172844.png>)

```java
class Main {
    public static void main(String[] args) {
        String s1 = "rudra";
        String s2 = s1.toUpperCase();
        String s3 = s1.toLowerCase();
        String s4 = s2.toLowerCase();
        String s5 = s4.toUpperCase();
        System.out.println(s1 == s2);
        System.out.println(s1 == s3);
        System.out.println(s1 == s4);
        System.out.println(s2 == s5);
    }
    /*
    false
    true
    false
    false
    */
}
```
![alt text](<Screenshot 2026-04-06 172844(1).png>)

```java
class Main {
    public static void main(String[] args) {
        String s1 = "rudra";
        String s2 = s1.toString();
        System.out.println(s1==s2);
        String s3 = s1.toLowerCase();
        String s4 = s1.toUpperCase();
        String s5 = s4.toLowerCase();
        System.out.println(s3==s4);
        System.out.println(s2==s5);
    }
    /*
    true
    false
    false
    */
}
```
![alt text](<Screenshot 2026-04-06 175329.png>)

## How to Create Our Own Immutable Class
* Once we created an object we can't perform any changes in the existing object.
* If we are trying to perform any changes with those changes a new object will be created.
* If there is no change in the content then existing object will be reused. This behavior is called immutability. 
```java
String s1 = new String("rudra");
String s2 = s1.toUpperCase();
String s3 = s1.toLowerCase();
```
* We can create our own immutable class.
```java
final public class Main {
    private int i;
    Main(int i) {
        this.i = i;
    }
    public Main modify(int i) {
        if (this.i == i)
            return this;
        else
            return (new Main(i));
    }
    public static void main(String[] args) {
        Main c1 = new Main(10);
        Main c2 = c1.modify(100);
        Main c3 = c1.modify(10);
        System.out.println(c1 == c2);
        System.out.println(c1 == c3);
    }
    /*
    false
    true
    */
}
```
![alt text](image-11.png)

* Once we creates a Main object we can't perform any changes in the existing object, if we are trying to perform any changes and if there is a change in content then with those changes a new object will be created.
* If there is no change in the content then existing object will be reused.
## final vs immutability
* final applicable for variables but not for Objects whereas immutability applicable for Objects but not for variables.
* by declaring a reference variable as final, we won't get any immutability nature.
* Even though reference variable is final, we can perform any type of change in the corresponding Object.
* But we can't perform reassignment for that variable.
* Hence, final and immutable, both are different concepts.
```java
class Main {
    public static void main(String[] args) {
        final StringBuffer sb = new StringBuffer("Vasudev");
        sb.append("Rudra");
        System.out.println(sb); //VasudevRudra
        sb = new StringBuffer("VYR");
        //error: cannot assign a value to final variable sb
    }
}
```
Q. Which of the following are meaningful ?
1. final variable (valid)
2. final object (invalid)
3. immutable variable (invalid)
4. immutable object (valid) 

# StringBuffer
* If the content is fixed and won't change frequently then it is recommended to go for String.
* If the content is not fixed and keep on changing then it is not recommended to use String because, for every change a new Object will be created which effects performance of the system.
* To handle this requirement we should go for StringBuffer.
* The main advantage of StringBuffer over String is all required changes will be performed in the existing Object only.

## Constructors
```java
StringBuffer sb=new StringBuffer();
```
* Creates an empty StringBuffer object with default initialcapacity "16".
* Once StringBuffer object reaches its maximum capacity a new StringBuffer object will be created with newcapacity=(currentcapacity+1)*2.
```java
class Main {
    public static void main(String[] args) {
        StringBuffer sb = new StringBuffer();
        System.out.println(sb.capacity());
        sb.append("abcdefghijklmnop");
        System.out.println(sb.capacity());
        sb.append("q");
        System.out.println(sb.capacity());
    }
    /*
    16
    16
    34
    */
}
```

```java
StringBuffer sb=new StringBuffer(int initialcapacity);
```
* Creates an empty StringBuffer object with the specified initial capacity.
```java
class Main {
    public static void main(String[] args) {
        StringBuffer sb = new StringBuffer(19);
        System.out.println(sb.capacity());  //19
    }
}
```

```java
StringBuffer sb=new StringBuffer(String s);
```
* Creates an equivalent StringBuffer object for the given String with capacity=s.length()+16;
```java
class Main {
    public static void main(String[] args) {
        StringBuffer sb = new StringBuffer("rudra");
        System.out.println(sb.capacity());  //21
    }
}
```

## Important Methods of StringBuffer
```java
public int length(); 
```
* Return the no of characters present in the StringBuffer.
```java
class Main {
    public static void main(String[] args) {
        StringBuffer sb = new StringBuffer("rudra");
        System.out.println(sb.length());    //5
    }
}
```
```java
public int capacity();
```
* Returns the total no of characters StringBuffer can accommodate(hold).
```java
class Main {
    public static void main(String[] args) {
        StringBuffer sb = new StringBuffer("rudra");
        System.out.println(sb.capacity());  //21
    }
}
```

```java
public char charAt(int index);
```
* It returns the character located at specified index. 
```java
class Main {
    public static void main(String[] args) {
        StringBuffer sb = new StringBuffer("rudra");
        System.out.println(sb.charAt(3));   //r
        System.out.println(sb.charAt(30));
        //Exception in thread "main" java.lang.StringIndexOutOfBoundsException: Index 30 out of bounds for length 5
    }
}
```

```java
public void setCharAt(int index, char ch);
```
* To replace the character locating at specified index with the provided character.
```java
class Main {
    public static void main(String[] args) {
        StringBuffer sb = new StringBuffer("rudra");
        sb.setCharAt(0, 'R');
        System.out.println(sb); //Rudra
    }
}
```

```java
public StringBuffer append(String s);
public StringBuffer append(int i);
public StringBuffer append(long l);
public StringBuffer append(boolean b);
public StringBuffer append(double d);
public StringBuffer append(float f);
public StringBuffer append(int index, Object o);
```
* append() is an overloaded method.
```java
class Main {
    public static void main(String[] args) {
        StringBuffer sb=new StringBuffer();
        sb.append("PI value is :");
        sb.append(3.14);
        sb.append(" it is exactly ");
        sb.append(true);
        System.out.println(sb);
    }
    //PI value is :3.14 it is exactly true
}
```

```java
public StringBuffer insert(int index,String s);
public StringBuffer insert(int index,int i);
public StringBuffer insert(int index,long l);
public StringBuffer insert(int index,double d);
public StringBuffer insert(int index,boolean b);
public StringBuffer insert(int index,float f);
public StringBuffer insert(int index, Object o);
```
* insert() is an overloaded method.
* To insert at the specified location.
```java
class Main {
    public static void main(String[] args) {
        StringBuffer sb = new StringBuffer("abcdefgh");
        sb.insert(2, "xyz");
        sb.insert(11, "9");
        System.out.println(sb);
    }
    // abxyzcdefgh9
}
```

```java
public StringBuffer delete(int begin,int end); 
```
* To delete characters from begin index to end n-1 index.
```java
class Main {
    public static void main(String[] args) {
        StringBuffer sb = new StringBuffer("VasudevYaswanthRudra");
        sb.delete(7, 15);
        System.out.println(sb);
    }
    // VasudevRudra
}
```

```java
public StringBuffer deleteCharAt(int index);
```
* To delete the character locating at specified index. 
```java
class Main {
    public static void main(String[] args) {
        StringBuffer sb = new StringBuffer("VasudevYaswanthRudra");
        sb.deleteCharAt(6);
        System.out.println(sb);
    }
    // VasudeYaswanthRudra
}
```

```java
public StringBuffer reverse();
```
```java
class Main {
    public static void main(String[] args) {
        StringBuffer sb = new StringBuffer("VasudevYaswanthRudra");
        System.out.println(sb.reverse());

    }
    // arduRhtnawsaYvedusaV
}
```

```java
public void setLength(int length);
```
* Consider only specified no of characters and remove all the remaining characters.
```java
class Main {
    public static void main(String[] args) {
        StringBuffer sb = new StringBuffer("VasudevYaswanthRudra");
        sb.setLength(7);
        System.out.println(sb);
    }
    // Vasudev
}
```

```java
public void ensureCapacity(int initialcapacity); 
```
* To increase the capacity dynamically(fly) based on our requirement.
```java
class Main {
    public static void main(String[] args) {
        StringBuffer sb = new StringBuffer();
        System.out.println(sb.capacity());
        sb.ensureCapacity(1000);
        System.out.println(sb.capacity());
    }
    /*
    16
    1000
    */
}
```

```java
public void trimToSize(); 
```
* To deallocate the extra allocated free memory such that capacity and size are equal.
```java
class Main {
    public static void main(String[] args) {
        StringBuffer sb = new StringBuffer(1000);
        sb.append("Rudra");
        System.out.println(sb.capacity());// 1000
        sb.trimToSize();
        System.out.println(sb.capacity());// 5
    }
    /*
    1000
    5
     */
}
```

# StringBuilder (1.5v)
* Every method present in StringBuffer is synchronized and hence only one thread is allowed to operate on the StringBuffer object at a time which may created performance problems.
* To handle this problem SUN people introduced StringBuilder concept in 1.5v.
* StringBuilder is exactly same as StringBuffer(includung constructors and methods) except the following differences:

|StringBuffer|StringBuilder|
|---|---|
|Every method present in StringBuffer is synchronized|Every method present in StringBuilder is non-synchronized|
|At a time, only one Thread is allowed to operate on StringBuffer Object and hence StringBuffer Object is Thread-safe|At a time, multiple Threads are allowed to operate on StringBuilder Object and hence StringBuilder is Thread-safe|
|Threads are required to wait to operate on StringBuffer Object and hence relatively performance is low|Threads are not required to wait to operate on StringBuilder Object and hence relatively performance is high|
|Introduced in 1.0 Version|Introduced in 1.5 Version|

Note: Except above differences everything is same in StringBuffer and StringBuilder(Including Methods and Constructors).
## String Vs StringBuffer Vs StringBuilder
* If the content is fixed and won't change frequently then we should go for String.
* If the content is not fixed and keep on changing but Thread safety is required then we should go for StringBuffer.
* If the content is not fixed and keep on changing and Thread safety is not required then we should go for StringBuilder.

## Method Chaining
* For most of the methods in String, StringBuffer and StringBuilder the return types are same type. Hence after applying method on the result we can call another method which forms method chaining.
```java
sb.m1().m2().m3(). ...
```
* In method chaining, method calls will be executed from left to right.
```java
class Main {
    public static void main(String[] args) {
        StringBuffer sb = new StringBuffer();
        sb.append("Vasudev").append("Yaswanth").append("Rudra").delete(7,15);
        System.out.println(sb); //VasudevRudra
    }
}
```

# Wrapper Class
* The main objectives of wrapper classes are:
    * To wrap primitives into object form so that we can handle primitives also just like objects.
    * To define several utility methods which are required for the primitives.
## Constructors
* Almost all wrapper classes contains 2 constructors, one can take corresponding primitive as argument and the other can take String as argument.
```java
Integer I = new Integer(10);
Integer I = new Integer("10");
```
```java
Double D = new Double(10.5);
Double D = new Double("10.5");
```
* If String argument is not representing number then we will get runtime exception saying "NumberFormatException".
```java
class Main {
    public static void main(String[] args) {
        Integer i = Integer.valueOf("ten");
    }
    //Exception in thread "main" java.lang.NumberFormatException: For input string: "ten"
}
```
* Float class contains 3 constructors with float, String and double arguments.
```java
Float f=new Float (10.5f);
Float f=new Float ("10.5f");
Float f=new Float(10.5);
Float f=new Float ("10.5");
```
* Character class contains only one constructor which can take char primitive as argument and there is no String argument constructor.
```java
Character ch=new Character('a');    //valid
Character ch=new Character("a");    //invalid
```
* Boolean class contains 2 constructors, one can take boolean primitive and other can take String arguments. If we want to pass boolean primitive the only allowed values are true, false where case and content are important.
```java
class Main {
    public static void main(String[] args) {
        Boolean b = new Boolean(true);
        Boolean B = new Boolean(false);
        Boolean b1 = new Boolean(True);
        Boolean b2 = new Boolean(False);
        Boolean b3 = new Boolean(TRUE);
    }
    /*
    error: cannot find symbol
        Boolean b1 = new Boolean(True);
                                 ^
  symbol:   variable True
  location: class Main
    Boolean b2 = new Boolean(False);
                                 ^
  symbol:   variable False
  location: class Main
    error: cannot find symbol
        Boolean b3 = new Boolean(TRUE);
                                 ^
  symbol:   variable TRUE
  location: class Main
    */
}
```
* If we are passing String argument then case and content both are not important. If the content is case insensitive String of "true" then it is treated as true. Otherwise, it is treated as false.
```java
class Main {
    public static void main(String[] args) {
        Boolean b1 = new Boolean("true");
        Boolean b2 = new Boolean("True");
        Boolean b3 = new Boolean("TRUE");
        Boolean b4 = new Boolean("Rudra");
        Boolean b5 = new Boolean("Vasudev");
        System.out.println(b1);
        System.out.println(b2);
        System.out.println(b3);
        System.out.println(b4);
        System.out.println(b5);
    }
    /*
    true
    true
    true
    false
    false
    */
}
```
```java
class Main {
    public static void main(String[] args) {
        Boolean x = new Boolean("yes");
        Boolean y = new Boolean("no");
        System.out.println(x.equals(y));    //true
    }
}
```

|Wrapper Class|Corresponding Constructor Arguments|
|---|---|
|Byte|byte, String|
|Short|short, String|
|Integer|int, String|
|Long|long, String|
|Float|float, String, double|
|Double|double, String|
|Character|char, ~~String~~|
|Boolean|boolean, String|

Note:
*  In all wrapper classes toString() method is overridden to return content directly.
* In all wrapper classes .equals() method is overridden for content comparison.

# Utility Methods
* valueOf()
* XXXValue()
* parseXxx()
* toString()
## valueOf()
* We can use valueOf() to create wrapper Object for the given primitive or String.

Form1:
* Every wrapper class except Character class contains a static valueOf() to create wrapper object for the given String.
```java
public static wrapper valueOf(String s);
```
```java
Integer I = Integer.valueOf("10");
Double D = Double.valueOf("10.5");
Boolean B = Boolean.valueOf("true");
```
Form2:
* Every integral type wrapper class (Byte, Short, Integer, and Long) contains the following valueOf() method to convert specified radix string to wrapper object.
```java
public static wrapper valueOf(String s, int radix)
//radix - base value
```
* The allowed radix range is 2 to 36.

|Base|Values|
|---|---|
|Base-2|0, 1|
|Base-3|0 to 2|
|Base-8|0 to 7|
|Base-10|0 to 9|
|Base-11|0 to 9, a|
|Base-16|0 to 9, a-f|
|Base-36|0 to 9, a-z|

```java
class Main {
    public static void main(String[] args) {
        Integer i = Integer.valueOf("100", 2);
        System.out.println(i);  //4
        Integer I = Integer.valueOf("101",4);
        System.out.println(I);  //17
    }
}
```
Form3:
* Every wrapper class including Character class contains a static valueOf() method to create wrapper object for the given primitive.
```java
public static wrapper valueOf(primitive p);
```
```java
class Main {
    public static void main(String[] args) {
        Integer i = Integer.valueOf(10);
        Double d = Double.valueOf(10.5);
        Boolean b = Boolean.valueOf(true);
        Character ch = Character.valueOf('a');
        System.out.println(ch);
        System.out.println(i);
        System.out.println(d);
        System.out.println(b);
    }
    /*
    a
    10
    10.5
    true
    */
}
```
![alt text](image-12.png)

## XXXValue()
* We can use XXXValue() to get primitive for the given wrapper Object.
* Every number type wrapper class (Byte, Short, Integer, Long, Float, Double) contains the following 6 xxxValue() methods to get primitives for the given wrapper Object.
    1. public byte byteValue();
    2. public short shortValue();
    3. public int intValue();
    4. public long longValue();
    5. public float floatValue();
    6. public double doubleValue();
```java
class Main {
    public static void main(String[] args) {
        Integer I = new Integer(130);
        System.out.println(I.byteValue());
        System.out.println(I.shortValue());
        System.out.println(I.intValue());
        System.out.println(I.longValue());
        System.out.println(I.floatValue());
        System.out.println(I.doubleValue());
    }
    /*
    -126
    130
    130
    130
    130.0
    130.0
    */
}
```
### charValue() method
* Character class contains charValue() method to get char primitive for the given Character Object.
```java
public char charValue(); 
```
```java
class Main {
    public static void main(String[] args) {
        Character ch = new Character('a');
        char c = ch.charValue();
        System.out.println(c); // a
    }
}
```
### booleanValue() method
* Boolean class contains booleanValue() method to get boolean primitive for the given Boolean Object.
```java
public boolean booleanValue()
```
```java
class Main {
    public static void main(String[] args) {
        Boolean b = new Boolean("Rudra");
        boolean B = b.booleanValue();
        System.out.println(B);  // false
    }
}
```
* In total, there are 38(6*6+1+1) xxxValue() methods are possible.
![alt text](image-13.png)

## parseXxx() method
* We can use parseXX() method to convert String to primitive.

Form1:
* Every wrapper class except Character class contains a static parseXxx() method to find primitive for the given String Object.
```java
public static primitive parseXxx(String s);
```
```java
class Main {
    public static void main(String[] args) {
        int i = Integer.parseInt("10");
        boolean b = Boolean.parseBoolean("Rudra");
        double d = Double.parseDouble("10.5");
        System.out.println(i);
        System.out.println(b);
        System.out.println(d);
    }
    /*
    10
    false
    10.5
    */
}
```
Form2:
* Every integral type wrapper class (Byte, Short, Integer, Long) contains the following parseXxx() to convert specified radix String to primitive.
```java
public static primitive parseXxx(String s,int radix);
```
* The allowed range of radix is 2 to 36
```java
class Main {
    public static void main(String[] args) {
        int i = Integer.parseInt("1111",2);
        System.out.println(i);  //15
    }
}
```
![alt text](image-14.png)

## toString() method
* We can use toString() method to convert wrapper object (or) primitive to String.

Form1:
* Every Wrapper class contains the following toString() to convert wrapper Object to String type.
```java
public String toString()
```
* It is the overriding version of Object class toString().
* Whenever we are trying to print wrapper Object reference, internally this toString() will be called.
```java
class Main {
    public static void main(String[] args) {
        Integer I = new Integer(10);
        String s = I.toString();
        System.out.println(s);  //10
        System.out.println(I.toString());  //10
    }
}
```
Form2:
* Every wrapper class including Character class contains the following static toString() to convert primitive to String.
```java
public static String toString(primitive p); 
```
```java
class Main {
    public static void main(String[] args) {
        String s1 = Integer.toString(10);
        String s2 = Boolean.toString(true);
        String s3 = Character.toString('a');
        System.out.println(s1);
        System.out.println(s2);
        System.out.println(s3);
    }
    /*
    10
    true
    a
    */
}
```
Form3:
* Integer and Long classes contains the following static toString() to convert primitive to specified radix String.
```java
public static String toString(primitive p, int radix); 
```
* The allowed range of radix is 2 to 36
```java
class Main {
    public static void main(String[] args) {
        String s1 = Integer.toString(7, 2);
        String s2 = Integer.toString(17, 2);
        System.out.println(s1);
        System.out.println(s2);
    }
    /*
    111
    10001
    */
}
```
Form4(toXxxString()):
* Integer and Long classes contains the following toXxxString() methods.
```java
public static String toBinaryString(primitive p);
public static String toOctalString(primitive p);
public static String toHexString(primitive p);
```
```java
class Main {
    public static void main(String[] args) {
        String s1 = Integer.toBinaryString(10);
        String s2 = Integer.toOctalString(10);
        String s3 = Integer.toHexString(10);
        System.out.println(s1);
        System.out.println(s2);
        System.out.println(s3);
    }
    /*
    1010
    12
    a
    */
}
```
![alt text](image-15.png)

## Dancing Between String, Wrapper Object and Primitive
![alt text](image-16.png)

## Partial Hirerachy of java.lang Package

![alt text](image-17.png)

### Conclusions
* The wrapper classes which are not child class of Number are Boolean and Character.
* The wrapper classes which are not direct child class of Object are Byte, Short, Integer, Long, Float, Double.
* String, StringBuffer, StringBuilder and all wrapper classes are final classes.
* In addition to String objects, all wrapper class objects also immutable in java.
* Sometimes Void class is also considered as wrapper class.

## Void
* It is a final class and it is the direct child class of Object.
* It does not contain any methods and it contain only one variable Void.TYPE
* In general, we can use Void class in reflections to check whether the method return type is Void or not.
```java
if(getMethod(m1).getReturnType()==Void.TYPE){
    //code
}
```
* Void is the class representation of void keyword in java.

# Autoboxing and Autounboxing
* Until 1.4 version, we can not provide primitive in the place of wrapper Object and wrapper Object in the place of primitive.
* All required conversions should be performed explicitly by the programmer.
```java
import java.util.ArrayList;
class Main{
    public static void main(String[] args) {
        ArrayList l = new ArrayList<>();
        l.add(10);
    }
    /*
    error: cannot find symbol
    l.add(10);
          ^
  symbol:   method add(int)
  location: class java.util.ArrayList
    */
}
```

## Autoboxing
* Automatic conversion of primitive to wrapper Object by compiler is called autoboxing.
```java
Integer i=10;
//compiler converts "int" to "Integer" automatically by Autoboxing
```
* After compilation the above line will become.
```java
Integer i=Integer.valueOf(10);
```
* That is internally Autoboxing concept is implemented by using valueOf() method. 

## Autounboxing
* Automatic conversion of wrapper object to primitive by compiler is called Autounboxing.
```java
Integer I=new Integer(10);
Int i=I;
//compiler converts "Integer" to "int" automatically by Autounboxing
```
* After compilation the above line will become.
```java
Int i=I.intValue();
```
* That is Autounboxing concept is internally implemented by using xxxValue() method.

![alt text](Untitled.png)

```java
class Main{
    static Integer I=10;    //1-Autoboxing
    public static void main(String[] args) {
        int i = I;  //2-Autounboxing
        m1(i);
    }
    public static void m1(Integer K) {  //3-Autoboxing
        int m = K;  //4-Autounboxing
        System.out.println(m);
    }
    /*Until Version 1.4
    Main.java:2: incompatible types
    found: int
    required: java.lang.Integer

    Main.java:4: incompatible types
    found: java.lang.Integer
    required: int

    Main.java:7: m1(java.lang.Integer) in Main cannot be applied to (int)

    Main.java:8: incompatible types
    found: java.lang.Integer
    required: int
    */
   /*From Version 1.5
   10
   */
}
```
* It is valid in 1.5 version but invalid in 1.4 version.

Note: Just because of Autoboxing and Autounboxing, we can use primitives and wrapper objects interchangably from version 1.5 onwards.
```java
class Main {
    static Integer I = 0;
    public static void main(String[] args) {
        int i = I;
        System.out.println(i);  //0
    }
}
```
```java
class Main {
    static Integer I;
    public static void main(String[] args) {
        int i = I;
        //int i = I.intvalue(); //I is null because of Object type
        System.out.println(i);
        //Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.lang.Integer.intValue()" because "Main.I" is null
    }
}
```
* On null reference, if we are trying to perform autounboxing then we will get runtime exception saying NullPointerException.

```java
class Main {
    public static void main(String[] args) {
        Integer x = 10;
        Integer y = x;
        ++x;
        System.out.println(x);
        System.out.println(y);
        System.out.println(x == y);
    }
    /*
    11
    10
    false
    */
}
```
![alt text](<Screenshot 2026-04-07 120732.png>)

* All wrapper classes are immutable i.e., once we create wrapper class objects, we can not perform any changes in that Object. If we are trying to perform any changes with those changes a new Object will be created.

```java
class Main {
    public static void main(String[] args) {
        Integer x = new Integer(10);
        Integer y = new Integer(10);
        System.out.println(x==y);   //false
    }
}
```
![alt text](image-18.png)


```java
class Main {
    public static void main(String[] args) {
        Integer x = new Integer(10);
        Integer y = 10;
        System.out.println(x==y);   //false
    }
}
```
![alt text](image-19.png)

```java
class Main {
    public static void main(String[] args) {
        Integer x = 10;
        Integer y = 10;
        System.out.println(x==y);   //true
    }
}
```
![alt text](image-20.png)

```java
class Main {
    public static void main(String[] args) {
        Integer x = 100;
        Integer y = 100;
        System.out.println(x==y);   //true
    }
}
```
![alt text](image-21.png)

```java
class Main {
    public static void main(String[] args) {
        Integer x = 1000;
        Integer y = 1000;
        System.out.println(x==y);   //false
    }
}
```
![alt text](image-22.png)

### Conclusion
* Internally to provide support for autoboxing, a buffer of wrapper objects will be created at the time of wrapper class loading.
* By autoboxing, if an Object is required to create, first JVM will check whether this object already present in Buffer or not.
* If it is already present in Buffer then existing Buffer Object will be used.
* If it not already available in the Buffer then JVM will create a new Object.
```java
class Integer{
    static{
        //Image is below
    }
}
```
![alt text](<Screenshot 2026-04-07 124030-1.png>)

* But this buffer concept is available only in the following range.

|Wrapper Class|Range|
|---|---|
|Byte|Always|
|Short|-128 To 127|
|Integer|-128 To 127|
|Long|-128 To 127|
|Character|0 To 127|
|Boolean|Always|

* Except this range, in all remaining cases a new Object will be created.
* Instead of above range, if we try to create a larger Buffer with 2crore capacity at the loading time, then the memory will be waste.
* To reduce this problem, SUN people used the commonly used range and if we are trying to use any Object which is greater than range, a new Object will be created.
```java
class Main {
    public static void main(String[] args) {
        Integer x = 127;
        Integer y = 127;
        System.out.println(x==y);   //true
        Integer x1 = 128;
        Integer y1 = 128;
        System.out.println(x1==y1); //false
        Boolean X = false;
        Boolean Y = false;
        System.out.println(X==Y); //true
        Double D1 = 10.0;
        Double D2 = 10.0;
        System.out.println(D1==D2); //false
    }
}
```
* Internally autoboxing concept is implemented by using valueOf(). Hence, Buffer concept is applicable for valueOf() also.
```java
class Main {
    public static void main(String[] args) {
        Integer x = new Integer(10);
        Integer y = new Integer(10);
        System.out.println(x == y);
        Integer x1 = 10;
        Integer y1 = 10;
        System.out.println(x1 == y1);
        Integer x2 = Integer.valueOf(10);
        Integer y2 = Integer.valueOf(10);
        System.out.println(x2 == y2);
        Integer x3 = 10;
        Integer y3 = Integer.valueOf(10);
        System.out.println(x3 == y3);
    }
    /*
    false
    true
    true
    true
    */
}
```

# Overloading W.R.T Widening, Autoboxing & var-arg Methods
## Case 1: Autoboxing Vs Widening
* Converting a lower data type into a higher data type is called widening.
```java
class Main {
    public static void m1(long l) {
        System.out.println("Widening");
    }
    public static void m1(Integer i) {
        System.out.println("Autoboxing");
    }
    public static void main(String[] args) {
        int x = 10;
        m1(x);  //Widening
    }
}
```
* Widening dominates Autoboxing. 
## Case 2: Widening Vs var-arg Method
```java
class Main {
    public static void methodOne(long l) {
        System.out.println("Widening");
    }
    public static void methodOne(int... i) {
        System.out.println("var-arg Method");
    }
    public static void main(String[] args) {
        int x = 10;
        methodOne(x);   //Widening
    }
}
```
* Widening dominates var-arg method.
## Case 3: Autoboxing Vs var-arg Method
```java
class Main {
    public static void methodOne(Integer i) {
        System.out.println("Autoboxing");
    }
    public static void methodOne(int... i) {
        System.out.println("var-arg method");
    }
    public static void main(String[] args) {
        int x = 10;
        methodOne(x);   //Autoboxing
    }
}
```
* Autoboxing dominates var-arg method.
* In general var-arg method will get least priority i.e., if no other method matched then only var-arg method will get chance. It is exactly same as "default" case inside a switch.

Note: While resolving overloaded methods compiler will always gives the precedence in the following order.
1. Widening
2. Autoboxing
3. var-arg method.
## Case4
```java
class Main {
    public static void methodOne(Long l) {
        System.out.println("Long");
    }
    public static void main(String[] args) {
        int x = 10;
        methodOne(x);
    }
    /*
    error: incompatible types: int cannot be converted to Long
        methodOne(x);
                  ^
    */
}
```
![alt text](<Screenshot 2026-04-07 132234.png>)

```java
class Main {
    public static void main(String[] args) {
        long l = 10;    //valid
        Long l = 10;
        //error: incompatible types: int cannot be converted to Long
    }
}
```

## Case5
```java
class Main {
    public static void methodOne(Object o) {
        System.out.println("Object");
    }
    public static void main(String[] args) {
        int x = 10;
        methodOne(x);   //Object
    }
}
```
![alt text](image-23.png)

```java
class Main {
    public static void main(String[] args) {
        Object O = 10;  //valid
        Number N = 10;  //valid
    }
}
```

Q. Which of the following declarations are valid ?
```java
int i=10;        //valid
Integer I=10;    //valid(Autoboxing)
int i=10L;       //invalid(Found: long, Required: int)
Long l = 10L;    //valid(AutoBoxing)
Long l = 10;     //invalid(Found: int, Required: Long)
long l = 10;     //valid(Widening)
Object o=10;     //valid(Autoboxing then Widening)
double d=10;     //valid(Widening)
Double d=10;     //invalid(Found: int, Required: Double)
Number n=10;    //valid(Widening)
```