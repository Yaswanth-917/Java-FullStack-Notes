# Serialization
1. Serialization
2. Object graph in serialization
3. customized serialization
4. Serialization with respect inheritance
5. Externalization
6. SerialVersionUID
# Serialization
* The process of writing state of an Object to a File is called Serialization.
* But strictly speaking, it is the process of converting an Object from java supported form into either File supported form or Network supported form.
* By using FileOutputStream and ObjectOutputStream classes we can achieve Serialization process.
![alt text](image.png)
## De-Serialization
* The process of reading state of an Object from the File is called De-Serialization.
* but strictly speaking it is the process of converting an Object from either File supported form or Network supported form into java supported form.
* By using FileInputStream and ObjectInputStream classes we can achieve De-Serialization.
![alt text](image-1.png)
```java
import java.io.*;
class Dog implements Serializable {
    int i = 10;
    int j = 20;
}
class SerializableDemo {
    public static void main(String args[]) throws Exception {
        Dog d1 = new Dog();
        System.out.println("Serialization started");
        FileOutputStream fos = new FileOutputStream("abc.txt");
        ObjectOutputStream oos = new ObjectOutputStream(fos);
        oos.writeObject(d1);
        System.out.println("Serialization ended");
        System.out.println("Deserialization started");
        FileInputStream fis = new FileInputStream("abc.ser");
        ObjectInputStream ois = new ObjectInputStream(fis);
        Dog d2 = (Dog) ois.readObject();
        System.out.println("Deserialization ended");
        System.out.println(d2.i + "..." + d2.j);
        ois.close();
        oos.close();
    }
    /*
    Serialization started
    Serialization ended
    Deserialization started
    Deserialization ended
    10...20
    */
}
```
![alt text](image-2.png)
* We can Serialize only Serializable Objects.
* An Object is said to be Serializable if and only if the corresponding class implements Serializable interface.
* Serializable(I) present in java.io package and it does not contain any methods. It is a marker interface.
* If we are trying to Serialize a non Serializable Object then we will get runtime exception saying NotSerializableException.
##  transient Keyword
* transient modifier applicable only for variables but not for methods and classes.
* At the time of Serialization if we don't want to save the value of a particular variable to meet security constraints then we should declare that variable as transient.
* While performing Serialization, JVM ignores original value of transient variable and save default value to the File.
* transient means "not to Serialize".
### transient Vs static
* static variable is not part of Object state and hence it won't participate in Serialization.
* Due to this declaring static variable as transient there is no use.
### final Vs transient
* final variables will be participated in Serialization directly by the value.
* Hence, declaring a final variable as transient, there is no impact.

|declaration|output|
|---|---|
|int i = 10; <br> int j = 20;|10...20|
|transient int i = 10; <br> int j = 20;|0...20|
|transient int i = 10; <br> transient static int j = 20;|0...20|
|transient final int i = 10; <br> transient int j = 20;|10...0 |

Note: We can Serialize any number of Objects to the File. But in which order we serialized, in the same order only we have to deserialize i.e., order of Objects is important in Serialization.
```java
import java.io.*;
class Dog implements Serializable {
    int i = 10;
    int j = 20;
}
class Cat implements Serializable {
    int i = 10;
    int j = 20;
}
class Rat implements Serializable {
    int i = 10;
    int j = 20;
}
class SerializableDemo {
    public static void main(String args[]) throws Exception {
        Dog d1 = new Dog();
        Cat c1 = new Cat();
        Rat r1 = new Rat();
        FileOutputStream fos = new FileOutputStream("abc.ser");
        ObjectOutputStream oos = new ObjectOutputStream(fos);
        oos.writeObject(d1);
        oos.writeObject(c1);
        oos.writeObject(r1);
        FileInputStream fis = new FileInputStream("abc.ser");
        ObjectInputStream ois = new ObjectInputStream(fis);
        Dog d2 = (Dog) ois.readObject();
        Cat c2 = (Cat) ois.readObject();
        Rat r2 = (Rat) ois.readObject();
    }
}
```
![alt text](image-3.png)
### If We Don't Know Order of Objects in Serialization
```java
import java.io.*;
class Dog implements Serializable {
    int i = 10;
    int j = 20;
}
class Cat implements Serializable {
    int i = 10;
    int j = 20;
}
class Rat implements Serializable {
    int i = 10;
    int j = 20;
}
class SerializableDemo {
    public static void main(String args[]) throws Exception {
        FileInputStream fis = new FileInputStream("abc.ser");
        ObjectInputStream ois = new ObjectInputStream(fis);
        Object o = ois.readObject();
        while (o != null) {

            if (o instanceof Dog) {
                Dog d2 = (Dog) o;
                // perform Dog specific functionality
            } else if (o instanceof Cat) {
                Cat c2 = (Cat) o;
                // perform Cat specific functionality
            } else if (o instanceof Rat) {
                Rat r2 = (Rat) o;
            }
            o = ois.readObject();
        }
    }
}
```

# Object graph in serialization
* Whenever we are serializing an Object, the set of all Objects which are reachable from that Object will be serialized automatically.
* This group of Objects is nothing but Object Graph.
* In Object graph, every Object should be Serializable. If atleast one Object is not Serializable then we will get runtime exception saying NotSerializableException.
```java
import java.io.*;
class Dog implements Serializable {
    Cat c = new Cat();
}
class Cat implements Serializable {
    Rat r = new Rat();
}
class Rat implements Serializable {
    int j = 20;
}
class SerializableDemo {
    public static void main(String args[]) throws Exception {
        Dog d1 = new Dog();
        FileOutputStream fos = new FileOutputStream("abc.ser");
        ObjectOutputStream oos = new ObjectOutputStream(fos);
        oos.writeObject(d1);
        FileInputStream fis = new FileInputStream("abc.ser");
        ObjectInputStream ois = new ObjectInputStream(fis);
        Dog d2 = (Dog) ois.readObject();
        System.out.println(d2.c.r.j);   //20
    }
}
```
![alt text](image-4.png)
* In the above program, Whenever we are serializing Dog Object automatically Cat and Rat Objects got serialized because, these are part of ObjectGraph of Dog.
* Among Dog, Cat and Rat Objects, if atleast 1 Object is not Serializable then we will get runtime exception saying NotSerializableException.

# customized serialization
* During default Serialization, there may be a chance of loss of information because of transient keyword.
```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;
import java.io.Serializable;
class Account implements Serializable {
    String userName = "Rudra";
    transient String pwd = "VYR";
}
class CustomizedSerializeDemo {
    public static void main(String[] args) throws Exception {
        Account a1 = new Account();
        System.out.println(a1.userName + "........." + a1.pwd);
        FileOutputStream fos = new FileOutputStream("abc.ser");
        ObjectOutputStream oos = new ObjectOutputStream(fos);
        oos.writeObject(a1);
        FileInputStream fis = new FileInputStream("abc.ser");
        ObjectInputStream ois = new ObjectInputStream(fis);
        Account a2 = (Account) ois.readObject();
        System.out.println(a2.userName + "........." + a2.pwd);
    }
    /*
    Rudra.........VYR
    Rudra.........null
    */
}
```
![alt text](image-5.png)
* In tha above example, before serialization Account Object can provide proper Username and password.
* But after Deserialization, Account Object can provide only Username but not password.
* This is due to declaring password variable as transient.
* Hence during default serialization there may be a chance of loss of information because of transient keyword.
* To recover this loss of information, we should go for customized serialization.
* We can implement CustomizedSerialization by using the following 2 methods.
```java
private void writeObject(ObjectOutputStream os) throws Exception;
```
* This method will be executed automatically at the tiem of Serialization.
* Hence at the time of Serialization if we want to perform any activity, we have to define that in this method only.
```java
private void readObject(ObjectInputStream is) throws Exception; 
```
* This method will be executed automatically at the time of Deserialization.
* Hence, at the time of Deserialization if we want to perform any activity, we have to define that in this method only.

Note:
* The above methods are call back methods because these are executed automatically by the JVM.
* While performing which Object Serialization, we have to do extra work, in the corresponding class we have to define above methods.
* For example, while performing Account Object Serialization, if we required to do extra work, in the account class we have to define above methods.
```java
import java.io.*;
class Account implements Serializable {
    String userName = "Rudra";
    transient String pwd = "VYR";
    private void writeObject(ObjectOutputStream os) throws Exception {
        os.defaultWriteObject();
        String epwd = "123" + pwd;
        os.writeObject(epwd);
    }
    private void readObject(ObjectInputStream is) throws Exception {
        is.defaultReadObject();
        String epwd = (String) is.readObject();
        pwd = epwd.substring(3);
    }
}
class CustomizedSerializeDemo {
    public static void main(String[] args) throws Exception {
        Account a1 = new Account();
        System.out.println(a1.userName + "........." + a1.pwd);
        FileOutputStream fos = new FileOutputStream("abc.ser");
        ObjectOutputStream oos = new ObjectOutputStream(fos);
        oos.writeObject(a1);
        FileInputStream fis = new FileInputStream("abc.ser");
        ObjectInputStream ois = new ObjectInputStream(fis);
        Account a2 = (Account) ois.readObject();
        System.out.println(a2.userName + "........." + a2.pwd);
    }/*
    Rudra.........VYR
    Rudra.........VYR
    */
}
```
![alt text](image-6.png)
* In the above program, before Serialization and after serialization Account Object can provide proper userName and password.

Note: Programmer can not call private methods directly from outside of the class. But JVM can call private methods directly from outside of the class.
```java
import java.io.*;
class Account implements Serializable {
    String username = "Rudra";
    transient String pwd = "VYR";
    transient int pin = 9177;
    private void writeObject(ObjectOutputStream os) throws Exception {
        os.defaultWriteObject();
        String epwd = "123" + pwd;
        int epin = 4444 + pin;
        os.writeObject(epwd);
        os.writeInt(epin);
    }
    private void readObject(ObjectInputStream is) throws Exception {
        is.defaultReadObject();
        String epwd = (String) is.readObject();
        pwd = epwd.substring(3);
        int epin = is.readInt();
        pin = epin - 4444;
    }
}
class CustSerializeDemo {
    public static void main(String[] args) throws Exception {
        Account a1 = new Account();
        System.out.println(a1.username + " ... " + a1.pwd + " ... " + a1.pin);
        FileOutputStream fos = new FileOutputStream("abc.ser");
        ObjectOutputStream oos = new ObjectOutputStream(fos);
        oos.writeObject(a1);
        FileInputStream fis = new FileInputStream("abc.ser");
        ObjectInputStream ois = new ObjectInputStream(fis);
        Account a2 = (Account) ois.readObject();
        System.out.println(a2.username + "..." + a2.pwd + " ... " + a2.pin);
    }
    /*
    Rudra ... VYR ... 9177
    Rudra...VYR ... 9177
    */
}
```

# Serialization with respect inheritance
Case1
* Even though child class does not implement Serializable, we can Serialize child class Object if parent class implements Serializable interface i.e., Serializable nature is inheriting from parent to child.
* Hence, if parent is Serializable then by default every child is Serializable.
```java
import java.io.*;
class Animal implements Serializable {
    int i = 10;
}
class Dog extends Animal {
    int j = 20;
}
class SerializableWRTInheritance {
    public static void main(String[] args) throws Exception {
        Dog d1 = new Dog();
        System.out.println(d1.i + "........" + d1.j);
        FileOutputStream fos = new FileOutputStream("abc.ser");
        ObjectOutputStream oos = new ObjectOutputStream(fos);
        oos.writeObject(d1);
        FileInputStream fis = new FileInputStream("abc.ser");
        ObjectInputStream ois = new ObjectInputStream(fis);
        Dog d2 = (Dog) ois.readObject();
        System.out.println(d2.i + "........" + d2.j);
    }
    /*
    10........20
    10........20
    */
}
```
* In the above example, even though the Dog class does not implement Serializable, we can serialize Dog Object because its parent Animal class implements Serializable.

Note: Object class doesn't implement Serializable interface.

Case2
* Even though parent class does not implement Serializable, we can Serialize child class Object if child class implements Serializable interface i.e., to serialize child class Object, parent class need not be Serializable.
* At the time of Serialization JVM will check is any variable inheriting from non-Serializable parent or not. If any variable inheriting from non-Serializable parent then JVM ignores original value and save default value to the File.
* At the time of Deserialization, JVM will check is any parent class is non-Serializable or not. If any parent class is non-Serializable then JVM will execute instance control flow in every non-Serializable parent and share its instance variables to the current Object.
* While executing instance control flow of non-Serializable parent JVM will always call no argument constructor. Hence, every non-Serializable class should compulsory contain no argument constructor. It may be default constructor generated by compiler or customized constructor explictly provided by the programmer. Otherwise we will get runtime exception saying InvalidClassException.
```java
import java.io.*;
class Animal {
    int i = 10;
    Animal() {
        System.out.println("Animal constructor called");
    }
}
class Dog extends Animal implements Serializable {
    int j = 20;
    Dog() {
        System.out.println("Dog constructor called");
    }
}
class SerializableWRTInheritance {
    public static void main(String[] args) throws Exception {
        Dog d1 = new Dog();
        d1.i = 888;
        d1.j = 999;
        FileOutputStream fos = new FileOutputStream("abc.ser");
        ObjectOutputStream oos = new ObjectOutputStream(fos);
        oos.writeObject(d1);
        System.out.println("Deserialization started");
        FileInputStream fis = new FileInputStream("abc.ser");
        ObjectInputStream ois = new ObjectInputStream(fis);
        Dog d2 = (Dog) ois.readObject();
        System.out.println(d2.i + "........." + d2.j);
    }
    /*
    Animal constructor called
    Dog constructor called
    Deserialization started
    Animal constructor called
    10.........999
    */
}
```
![alt text](image-7.png)

# Externalization
* In Serialization, every thing takes care by JVM and programmer does not have any control.
* In serialization, it is always possible to save total Object to the File and it is not possible to save part of the Object, which may creates performance problems.
* To overcome these problems, we should go for Externalization.
* The main advantage of Externalization over Serialization is everything takes care by programmer and JVM does not have any control.
* Based on our requirement, we can save either total Object or part of the Object, which improves performance of the system.
* To provide Externalizable ability for any java Object, compulsorythe corresponding class should implement externalizable interface.
* Externalizable interface defines 2 methods.
    * writeExternal()
    * readExternal()
* Externalizable(I) is the child interface of Serializable(I).
![alt text](image-8.png)

```java
public void writeExternal(ObjectOutput out) throws IOException
```
* This method will be executed automatically at the time of Serialization.
* Within this method, we have to write code to save required variables to the File.
```java
public void readExternal(ObjectInput in) throws IOException, ClassNotFoundException
```
* This method wiil be executed automatically at the time of Deserialization.
* Within this method, we have to write code to read required variables from the File and assigned to current Object.
* But strictly speaking at the time of Deserialization, JVM will create a separate new Object by executing public no-argument constructor.
* On that Object, JVM will call readExternal().
* Hence, every externalizable implemented class should compulsory contain public no argument constructor. Otherwise, we will get runtime exception saying InvalidClassException.
```java
import java.io.*;
class ExternalDemo implements Externalizable {
    String s;
    int i;
    int j;
    public ExternalDemo() {
        System.out.println("public no-arg constructor");
    }
    public ExternalDemo(String s, int i, int j) {
        this.s = s;
        this.i = i;
        this.j = j;
    }
    public void writeExternal(ObjectOutput out) throws IOException {
        out.writeObject(s);
        out.writeInt(i);
    }
    public void readExternal(ObjectInput in) throws IOException, ClassNotFoundException {
        s = (String) in.readObject();
        i = in.readInt();
    }
}
public class Externalizable1 {
    public static void main(String[] args) throws Exception {
        ExternalDemo t1 = new ExternalDemo("Rudra", 10, 20);
        FileOutputStream fos = new FileOutputStream("abc.ser");
        ObjectOutputStream oos = new ObjectOutputStream(fos);
        oos.writeObject(t1);
        FileInputStream fis = new FileInputStream("abc.ser");
        ObjectInputStream ois = new ObjectInputStream(fis);
        ExternalDemo t2 = (ExternalDemo) ois.readObject();
        System.out.println(t2.s + "-------" + t2.i + "--------" + t2.j);
    }
    /*
    public no-arg constructor
    Rudra-------10--------0
    */
}
```
![alt text](image-9.png)
* If the class implements Serializable, then total Object will be saved to the File. In this case output is "Rudra-------10--------20".
* If the class implements Externalizable, the only required variables will be saved to the File. In this case output is "Rudra-------10--------0"

Note: In Serialization, transient keyword will play role. But in Externalization, transient keyword won't play any role. Ofcourse, transient not required in Externalization.
## Difference between Serialization & Externalization
|Serialization|Externalization|
|---|---|
|It is meant for default Serialization|It is meant for Customized Serialization|
|Here everything takes care by JVM and programmer doesn't have any control|Here everything takes care by programmer and JVM doesn't have any control|
|Here total object will be saved always and it is not possible to save part of the object|Here based on our requirement we can save either total object or part of the object|
|Serialization is the best choice if we want to save total object to the file|Externalization is the best choice if we want to save part of the object to the File|
|relatively performence is low|relatively performence is high|
|Serializable interface doesn't contain any method and it is marker interface|Externalizable interface contains 2 methods i.e., writeExternal(), readExternal(). It is not a marker interface|
|Serializable implemented class not required to contains public no-arg constructor|Externalizable implemented class should compulsory contains public no-arg constructor. Otherwise we will get RuntimeException saying "InvalidClassException"|
|transient keyword play role in serialization|transient keyword don't play any role in Externalization|

# SerialVersionUID
* In serialization both sender and receiver need not be same person, need not to use same machine, and need not to be from the same location.
* The persons may be different, the machines may be different, the locations may be different.
* In Serialization, both sender and receiver should have .class File at the beginning only.
* Just state of Object is travelling from sender to receiver.
![alt text](image-10.png)
* At the time of Serialization with every Object Sender side JVM will save a Unique Identifier.
* JVM is responsible to generate this Unique Identifier based on .class file.
* At the time of Deserialization, receiver side JVM will compare Unique Identifier associated with Object with local class Unique Identifier.
* If both are matched then only Deserialization will be performed.
* Otherwise we will get RuntimeException saying InvalidClassException.
* This Unique Identifier is nothing but SerialVersionUID.

## Problems Of Depending On Default SerialVersionUID Generated By JVM
* Both sender and receiver should use same JVM with respect to vendor, platform and version. Otherwise, receiver unable to deserialize because of different SerialVersionUIDs.
* Both sender and receiver should use same .class file version. After Serialization if there is any change in .class File at receiver side then receiver will unable to deserialize.
* To generate SerialVersionUID internally JVM may use complex algorithm which may create performance problems.
* We can solve above problems by configuring our own serialVersionUID.
* we can configure serialVersionUID as follows
```java
private static final long serialVersionUID = 1L;
```
```java
import java.io.*;

class Dog implements Serializable {
    private static final long serialVersionUID = 1L;
    int i = 10;
    int j = 20;
}
class Sender {
    public static void main(String[] args) throws Exception {
        Dog d1 = new Dog();
        FileOutputStream fos = new FileOutputStream("abc.ser");
        ObjectOutputStream oos = new ObjectOutputStream(fos);
        oos.writeObject(d1);
    }
}
class Receiver {
    public static void main(String[] args) throws Exception {
        FileInputStream fis = new FileInputStream("abc.ser");
        ObjectInputStream ois = new ObjectInputStream(fis);
        Dog d2 = (Dog) ois.readObject();
        System.out.println(d2.i + "-----" + d2.j);
    }
    /*
    java Sender
    java Receiver
    10-----20
    */
}
```
* In the above program, after serialization if we perform any change to the .class file at receiver side we won't get any problem at the time of Deserialization.
* In this case, Sender and receiver not required to maintain same JVM versions.

Note:
* Some IDE's prompt programmer to enter SerialVersionUID explictly.
* Some IDE's generate serialVersionUID automatically.