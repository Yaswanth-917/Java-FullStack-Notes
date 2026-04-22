# Need of Concurrent Collections
* Tradition Collection Object (like ArrayList, HashMap, etc) can be accessed by multiple Threads simultaneously and there may be a chance of data inconsistency problems and hence these are not Thread safe.
* Already existing Thread safe Collections (Vector, Hashtable, synchronizedList(), synchronizedSet(), synchronizedMap()) performance is not upto the mark.
* Because for every operation even for read operation also total Collection will be loaded by only one Thread at a time and it increases waiting time of Threads.
```java
import java.util.*;
class MyThread extends Thread {
    static ArrayList l = new ArrayList();
    public void run() {
        try {
            Thread.sleep(2000);
        } catch (InterruptedException e) {}
            System.out.println("Child Thread updating List");
            l.add("D");
    }
    public static void main(String[] args) throws InterruptedException {
        l.add("A");
        l.add("B");
        l.add("C");
        MyThread t = new MyThread();
        t.start();
        Iterator itr = l.iterator();
        while (itr.hasNext()) {
            String s1 = (String) itr.next();
            System.out.println("Main Thread Iterating List and Current Object is:" + s1);
            Thread.sleep(3000);
        }
        System.out.println(l);
    }
    /*
    Main Thread Iterating List and Current Object is:A
    Child Thread updating List
    Exception in thread "main" java.util.ConcurrentModificationException
    */
}
```
* Another big problem with traditional Collections is while one Thread iterating Collection, the other Threads are not allowed to modify Collection Object simultaneously if we are trying to modify then we will get ConcurrentModificationException.
* Hence these traditional Collection Objects are not suitable for scalable multi Threaded applications.
* To overcome these problems SUN people introduced Concurrent Collections in 1.5 Version.
# Differences Between Traditional Collection And Concurrent Collections
* Concurrent Collections are always Thread safe.
* When compared with traditional Thread safe Collections performance is more because of different locking mechanism.
* While one Thread interacting Collection, the other Threads are allowed to modify Collection in safe manner.
* Hence Concurrent Collections never threw ConcurrentModificationException.
# Concurrent Collection Classes
* The important Concurrent Classes are
    1. ConcurrentHashMap
    2. CopyOnWriteArrayList
    3. CopyOnWriteArraySet
## ConcurrentMap(I)
![alt text](image.png)
### Methods
* It defines the following 3 specific methods.
```java
Object putIfAbsent(Object Key, Object Value);
```
* To add Entry to the Map if the specified Key is not already available.
```java
//Normal put()
import java.util.HashMap;
class Main{
    public static void main(String[] args) {
        HashMap m = new HashMap<>();
        m.put(101, "Rudra");
        m.put(101, "VYR");
        System.out.println(m);  //{101=VYR}
    }
}
```
```java
//putIfAbsent()
import java.util.concurrent.ConcurrentHashMap;
class Main{
    public static void main(String[] args) {
        ConcurrentHashMap m = new ConcurrentHashMap<>();
        m.put(101, "Rudra");
        m.putIfAbsent(101, "VYR");
        System.out.println(m);  //{101=Rudra}
    }
}
```

|put()|putIfAbsent()|
|---|---|
|If the Key is already available, old Value will be replaced with new Value and returns old Value|If the Key is already present then Entry won't be added and returns old associated Value. If the Key is not Available then only Entry will be added|

```java
boolean remove(Object key, Object value)
```
* Removes the Entry if the Key associated with specified Value Only.
```java
//Normal remove()
import java.util.HashMap;

class Main{
    public static void main(String[] args) {
        HashMap m = new HashMap<>();
        m.put(101, "Rudra");
        m.remove(101);
        System.out.println(m);  //{}
    }
}
```
```java
//Concurrent remove()
import java.util.concurrent.ConcurrentHashMap;
class Main{
    public static void main(String[] args) {
        ConcurrentHashMap m = new ConcurrentHashMap<>();
        m.put(101, "Rudra");
        m.remove(101,"Vasudev");
        System.out.println(m);  //{101=Rudra}
    }
}
```

```java
boolean replace(Object key, Object oldValue, Object newValue)
```
* If both Key and oldValue are match in Map then only replace OldValue with newValue.
```java
import java.util.concurrent.ConcurrentHashMap;
class Main{
    public static void main(String[] args) {
        ConcurrentHashMap m = new ConcurrentHashMap<>();
        m.put(101, "Rudra");
        m.replace(101,"Vasudev","Yaswanth");
        System.out.println(m);  //{101=Rudra}
        m.replace(101, "Rudra","VYR");
        System.out.println(m);  //{101=VYR}
    }
}
```
* Hashtable locks the entire object so that only one thread can enter at a time.
* Hashtable is slower because threads must queue up for every operation.
* It requires a lock of entire Hashtable for both reading and writing.
* To overcome these ConcurrentHashMap is used.
## ConcurrentHashMap
* Underlying data structure is Hashtable.
* ConcurrentHashMap allows Concurrent read and Thread Safe Update operations.
* To perform Read operation Thread won't require any Lock. But to Perform Update operation Thread requires Lock but it is the Lock of only a particular part of Map (Bucket Level Lock) instead of total Map.
* Concurrent Update achieved by internally dividing Map into smaller portion which is defined by Concurrency Level.
* The default Concurrency Level is 16.
* That is ConcurrentHashMap allows simultaneous Read operation and simultaneously 16 Write (Update) operations.
* null is not allowed for both Keys and Values.
* While one Thread iterating, the other Thread can perform Update operation and ConcurrentHashMap never throw ConcurrentModificationException.
### Constructors
```java
ConcurrentHashMap m = new ConcurrentHashMap();
```
* Creates an empty ConcurrentHashMap with default Initial Capacity 16 and default Fill Ratio 0.75 and default Concurrency Level 16.
```java
ConcurrentHashMap m = new ConcurrentHashMap(int initialCapacity);
```
```java
ConcurrentHashMap m = new ConcurrentHashMap(int initialCapacity, float fillRatio);
```
```java
ConcurrentHashMap m = new ConcurrentHashMap(int initialCapacity, float fillRatio, int concurrencyLevel);
```
```java
ConcurrentHashMap m = new ConcurrentHashMap(Map m);
```
```java
import java.util.concurrent.ConcurrentHashMap;
class Main {
    public static void main(String[] args) {
        ConcurrentHashMap m = new ConcurrentHashMap();
        m.put(101, "A");
        m.put(102, "B");
        m.putIfAbsent(103, "C");
        m.putIfAbsent(101, "D");
        m.remove(101, "D");
        m.replace(102, "B", "E");
        System.out.println(m);  // {101=A, 102=E, 103=C}
    }
}
```

```java
import java.util.concurrent.ConcurrentHashMap;
import java.util.*;
class MyThread extends Thread {
    // static HashMap m = new HashMap();
    /*
    Main Thread iterating and Current Entry is:101...A
    Child Thread updating Map
    Exception in thread "main" java.util.ConcurrentModificationException
    */
    static ConcurrentHashMap m = new ConcurrentHashMap();
    public void run() {
        try {
            Thread.sleep(2000);
        } catch (InterruptedException e) {
        }
        System.out.println("Child Thread updating Map");
        m.put(103, "C");
    }
    public static void main(String[] args) throws InterruptedException {
        m.put(101, "A");
        m.put(102, "B");
        MyThread t = new MyThread();
        t.start();
        Set s = m.keySet();
        Iterator itr = s.iterator();
        while (itr.hasNext()) {
            Integer I1 = (Integer) itr.next();
            System.out.println("Main Thread iterating and Current Entry is:" + I1 + "..." + m.get(I1));
            Thread.sleep(3000);
        }
        System.out.println(m);
    }
    /*
    Main Thread iterating and Current Entry is:101...A
    Child Thread updating Map
    Main Thread iterating and Current Entry is:102...B
    Main Thread iterating and Current Entry is:103...C
    {101=A, 102=B, 103=C}
    */
}
```
* In ConcurrentHashMap, while a child thread is allowed to modify the map during a while loop, there is no guarantee that these updates will be visible to the current iterator because visibility depends on whether the iterator's forward-moving cursor has already passed the bucket where the update occurred.

## Difference Between HashMap and ConcurrentHashMap
|HashMap|ConcurrentHashMap|
|---|---|
|It is not Thread safe|It is Thread safe|
|Relatively performance is high because Threads are not required to wait to operate on HashMap|Relatively performance is low because sometimes Threads are required to wait to operate on ConcurrentHashMap|
|While one Thread iterating HashMap, the other Threads are not allowed to modify Map Objects. Otherwise we will get runtime exception saying ConcurrentModificationException|While one Thread iterating ConcurrentHashMap the other Threads are allowed to modify Map Objects in safe manner and it won't throw ConcurrentModificationException|
|Iterator of HashMap is Fail-Fast and it throws ConcurrentModificationException|Iterator of ConcurrentHashMap is Fail-Safe and it won't throws ConcurrentModificationException|
|null is allowed for both Keys and Values|null is not allowed for both Keys and Values. Otherwise we will get NullPointerException|
|Introduced in 1.2 Version|Introduced in 1.5 Version|

## Difference between ConcurrentHashMap, synchronizedMap() and Hashtable
| ConcurrentHashMap | synchronizedMap() | Hashtable |
|-------------------|------------------|-----------|
| We will get Thread safety without locking total Map Object just with Bucket Level Lock | We will get Thread safety by locking whole Map Object | We will get Thread safety by locking whole Map Object |
| At a time multiple Threads are allowed to operate on Map Object in safe manner | At a time only one Thread is allowed to perform any operation on Map Object | At a time only one Thread is allowed to operate on Map Object |
| Read operation can be performed without Lock but write operation can be performed with Bucket Level Lock | Every Read and Write operations require total Map Object Lock | Every Read and Write operations require total Map Object Lock |
| While one Thread iterating Map Object, the other Threads are allowed to modify Map and we won't get ConcurrentModificationException | While one Thread iterating Map Object, the other Threads are not allowed to modify Map. Otherwise we will get ConcurrentModificationException | While one Thread iterating Map Object, the other Threads are not allowed to modify Map. Otherwise we will get ConcurrentModificationException |
| Iterator of ConcurrentHashMap is Fail-Safe and won't raise ConcurrentModificationException | Iterator of synchronizedMap is Fail-Fast and it will raise ConcurrentModificationException | Iterator of synchronizedMap is Fail-Fast and it will raise ConcurrentModificationException |
| null is not allowed for both Keys and Values | null is allowed for both Keys and Values | null is not allowed for both Keys and Values |
| Introduced in 1.5 Version | Introduced in 1.2 Version | Introduced in 1.0 Version |

## CopyOnWriteArrayList(I)
![alt text](image-1.png)
* It is a Thread safe version of ArrayList.
* As the name indicates CopyOnWriteArrayList creates a cloned copy of underlying ArrayList for every update operation at certain point both will Synchronized automatically which is taken care by JVM internally.
* As update operation will be performed on cloned copy there is no effect for the Threads which performs read operation.
* It is costly to use because for every update operation a cloned copy will be created. Hence CopyOnWriteArrayList is the best choice if several read operations and less number of write operations are required to perform.
* Insertion order is preserved.
* Duplicate objects are allowed.
* Heterogeneous objects are allowed.
* null insertion is possible.
* It implements Serializable, Clonable and RandomAccess interfaces.
* While one Thread iterating CopyOnWriteArrayList, the other Threads are allowed to modify and we won't get ConcurrentModificationException i.e., iterator is Fail Safe.
* Iterator of ArrayList can perform remove operation but Iterator of CopyOnWriteArrayList can't perform remove operation. Otherwise we will get RuntimeException saying UnsupportedOperationException.
### Constructors
```java
CopyOnWriteArrayList l = new CopyOnWriteArrayList();
```
```java
CopyOnWriteArrayList l = new CopyOnWriteArrayList(Collection c);
```
```java
CopyOnWriteArrayList l = new CopyOnWriteArrayList(Object[] a);
```
### Methods
```java
boolean addIfAbsent(Object o);
```
* The element will be added if and only if List doesn't contain this element.
```java
import java.util.concurrent.CopyOnWriteArrayList;
class Main {
    public static void main(String[] args) {
        CopyOnWriteArrayList l = new CopyOnWriteArrayList();
        l.add("A");
        l.add("A");
        l.addIfAbsent("B");
        l.addIfAbsent("B");
        System.out.println(l);  //[A, A, B]
    }
}
```

```java
int addAllAbsent(Collection c);
```
* The elements of Collection will be added to the List if elements are absent and returns number of elements added.
```java
import java.util.ArrayList;
import java.util.concurrent.CopyOnWriteArrayList;
class Main {
    public static void main(String[] args) {
        ArrayList l = new ArrayList();
        l.add("A");
        l.add("B");
        CopyOnWriteArrayList l1 = new CopyOnWriteArrayList();
        l1.add("A");
        l1.add("C");
        System.out.println(l1); // [A, C]
        l1.addAll(l);
        System.out.println(l1); // [A, C, A, B]
        ArrayList l2 = new ArrayList();
        l2.add("A");
        l2.add("D");
        l1.addAllAbsent(l2);
        System.out.println(l1); // [A, C, A, B, D]

    }
}
```
```java
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.ArrayList;
class Main {
    public static void main(String[] args) {
        ArrayList l = new ArrayList();
        l.add("A");
        l.add("B");
        CopyOnWriteArrayList l1 = new CopyOnWriteArrayList();
        l1.addIfAbsent("A");
        l1.addIfAbsent("C");
        l1.addAll(l);
        ArrayList l2 = new ArrayList();
        l2.add("A");
        l2.add("E");
        l1.addAllAbsent(l2);
        System.out.println(l1); // [A, C, A, B, E]
    }
}
```
```java
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.*;
class MyThread extends Thread {
    static CopyOnWriteArrayList l = new CopyOnWriteArrayList();
    public void run() {
        try {
            Thread.sleep(2000);
        } catch (InterruptedException e) {
        }
        System.out.println("Child Thread Updating List");
        l.add("C");
    }
    public static void main(String[] args) throws InterruptedException {
        l.add("A");
        l.add("B");
        MyThread t = new MyThread();
        t.start();
        Iterator itr = l.iterator();
        while (itr.hasNext()) {
            String s1 = (String) itr.next();
            System.out.println("Main Thread Iterating List And Current Object is: " + s1);
            Thread.sleep(3000);
        }
        System.out.println(l);
    }
    /*
    Main Thread Iterating List And Current Object is: A
    Child Thread Updating List
    Main Thread Iterating List And Current Object is: B
    [A, B, C]
    */
}
```
* In the above example while Main Thread iterating List, Child Thread is allowed to modify and we won't get any ConcurrentModificationException.
* If we replace CopyOnWriteArrayList with ArrayList then we will get ConcurrentModificationException.
* Iterator of CopyOnWriteArrayList can't perform remove Operation. Otherwise we will get RuntimeException saying UnsupportedOperationException.
```java
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.Iterator;
class Test {
    public static void main(String[] args) {
        CopyOnWriteArrayList l = new CopyOnWriteArrayList();
        l.add("A");
        l.add("B");
        l.add("C");
        l.add("D");
        System.out.println(l);
        Iterator itr = l.iterator();
        while (itr.hasNext()) {
            String s = (String) itr.next();
            if (s.equals("D"))
                itr.remove();
        }
        System.out.println(l);
    }
    /*
    [A, B, C, D]
    Exception in thread "main" java.lang.UnsupportedOperationException
    */
}
```
* If we replace CopyOnWriteArrayList with ArrayList we won't get any UnsupportedOperationException.
```java
import java.util.ArrayList;
import java.util.Iterator;
class Test {
    public static void main(String[] args) {
        ArrayList l = new ArrayList();
        l.add("A");
        l.add("B");
        l.add("C");
        l.add("D");
        System.out.println(l);
        Iterator itr = l.iterator();
        while (itr.hasNext()) {
            String s = (String) itr.next();
            if (s.equals("D"))
                itr.remove();
        }
        System.out.println(l);
    }
    /*
    [A, B, C, D]
    [A, B, C]
    */
}
```
```java
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.Iterator;
class Test {
    public static void main(String[] args) {
        CopyOnWriteArrayList l = new CopyOnWriteArrayList();
        l.add("A");
        l.add("B");
        l.add("C");
        Iterator itr = l.iterator();
        l.add("D");
        while (itr.hasNext()) {
            String s = (String) itr.next();
            System.out.println(s);
        }
    }
    /*
    A
    B
    C
    */
}
```
* Every update operation will be performed on separate copy. Hence after getting Iterator if we are trying to perform any modification to the List it won't be reflected to the Iterator.
* In the above program if we replace CopyOnWriteArrayList with ArrayList then we will get RuntimeException saying java.util.ConcurrentModificationException.

## Differences Between ArrayList And CopyOnWriteArrayList
|ArrayList|CopyOnWriteArrayList|
|---|---|
|It is not Thread safe|It is Thread Safe because every update operation will be performed on separate cloned copy|
|While one Thread iterating List Object, the other Threads are not allowed to modify List. Otherwise we will get ConcurrentModificationException|While one Thread iterating List Object, the other Threads are allowed to modify List in safe manner and we won't get ConcurrentModificationException|
|Iterator is Fail-Fast|Iterator is Fail-Safe|
|Iterator of ArrayList can perform both read and remove operations|Iterator of CopyOnWriteArrayList can perform only read operation but not remove operation. Otherwise we will get RuntimeException: UnsupportedOperationException|
|Introduced in 1.2 Version|Introduced in 1.5 Version|
|Present in java.util package|Present in java.util.concurrent package|

## Differences Between CopyOnWriteArrayList, synchronizedList() And vector()
| CopyOnWriteArrayList | synchronizedList() | vector() |
|----------------------|-------------------|----------|
| We will get Thread Safety because Every Update Operation will be performed on Separate cloned Copy | We will get Thread Safety because at a Time List can be accessed by Only One Thread at a Time | We will get Thread Safety because at a Time Only One Thread is allowed to Access Vector Object |
| At a Time Multiple Threads are allowed to Access/ Operate on CopyOnWriteArrayList | At a Time Only One Thread is allowed to Perform any Operation on List Object | At a Time Only One Thread is allowed to Operate on Vector Object |
| While One Thread iterating List Object, the Other Threads are allowed to Modify Map and we won't get ConcurrentModificationException | While One Thread iterating, the Other Threads are Not allowed to Modify List. Otherwise we will get ConcurrentModificationException | While One Thread iterating, the Other Threads are Not allowed to Modify Vector. Otherwise we will get ConcurrentModificationException |
| Iterator is Fail-Safe and won't raise ConcurrentModificationException | Iterator is Fail-Fast and it will raise ConcurrentModificationException | Iterator is Fail-Fast and it will raise ConcurrentModificationException |
| Iterator can't Perform Remove Operation Otherwise we will get UnsupportedOperationException | Iterator can Perform Remove Operation | Iterator can Perform Remove Operation |
| Introduced in 1.5 Version | Introduced in 1.2 Version | Introduced in 1.0 Version |

## CopyOnWriteArraySet
![alt text](image-2.png)
* It is a Thread safe version of Set.
* Internally implemented by CopyOnWriteArrayList.
* Insertion order is preserved.
* Duplicate Objects are not allowed.
* Multiple Threads can able to perform read operation simultaneously but for every update operation a separate cloned copy will be created.
* As for every update operation a separate cloned copy will be created which is costly. Hence if multiple update operation are required then it is not recommended to use CopyOnWriteArraySet.
* While One Thread iterating Set, the Other Threads are allowed to modify Set and we won't get ConcurrentModificationException.
* Iterator of CopyOnWriteArraySet can perform only read operation and won't perform remove operation. Otherwise we will get RuntimeException saying UnsupportedOperatonException.
### Constructors
```java
CopyOnWriteArraySets = new CopyOnWriteArraySet();
```
* Creates an empty CopyOnWriteArraySet Object.
```java
CopyOnWriteArraySet s = new CopyOnWriteArraySet(Collection c);
```
* Creates CopyOnWriteArraySet Object which is equivalent to given Collection Object.
### Methods
* Whatever methods present in Collection and Set interfaces are the only methods applicable for CopyOnWriteArraySet and there are no special methods.
```java
import java.util.concurrent.CopyOnWriteArraySet;
class Test {
    public static void main(String[] args) {
        CopyOnWriteArraySet s = new CopyOnWriteArraySet();
        s.add("A");
        s.add("B");
        s.add("C");
        s.add("A");
        s.add(null);
        s.add(10);
        s.add("D");
        System.out.println(s);  //[A, B, C, null, 10, D]
    }
}
```
## Differences Between CopyOnWriteArraySet() And synchronizedSet()
|CopyOnWriteArraySet()|synchronizedSet()|
|---|---|
|It is Thread safe because every update operation will be performed on separate cloned copy|It is Thread safe because at a time, only one Thread can perform operation|
|While one Thread iterating Set, the other Threads are allowed to modify and we won't get ConcurrentModificationException|While one Thread iterating, the other Threads are not allowed to modify Set. Otherwise we will get ConcurrentModificationException|
|Iterator is Fail Safe|Iterator is Fail Fast|
|Iterator can perform only read operation and can't perform remove operation. Otherwise we will get RuntimeException saying UnsupportedOperationException|Iterator can perform both read and remove operations|
|Introduced in 1.5 Version|Introduced in 1.7 Version|

# Fail Fast Vs Fail Safe Iterators
## Fail Fast Iterator
* While one Thread iterating Collection, if other Thread trying to perform any structural modification to the underlying Collection then immediately Iterator fails by raising ConcurrentModificationExcepion. Such type of Iterators are called Fail Fast Iterators.
```java
import java.util.ArrayList;
import java.util.Iterator;
class Main {
    public static void main(String[] args) {
        ArrayList l = new ArrayList();
        l.add("A");
        l.add("B");
        Iterator itr = l.iterator();    //Fail Fast Iterator created
        while (itr.hasNext()) {
            String s = (String) itr.next();
            System.out.println(s);
            l.add("C");     //Here the rule is broken
        }
    }
    /*
    A
    Exception in thread "main" java.util.ConcurrentModificationException
    */
}
```
Note:  Internally Fail Fast Iterator will use some Flag named with MOD to check underlying Collection is modified or not while iterating.

## Fail Safe Iterator
* While one Thread iterating, if the other Threads are allowed to perform any structural changes to the underlying Collection, such type of Iterators are called Fail Safe Iterators.
* Fail Safe Iterators won't raise ConcurrentModificationException because every update operation will be performed on separate cloned copy.
```java
import java.util.concurrent.CopyOnWriteArraySet;
import java.util.Iterator;
class Test {
    public static void main(String[] args) {
        CopyOnWriteArraySet l = new CopyOnWriteArraySet();
        l.add("A");
        l.add("B");
        Iterator itr = l.iterator();
        while (itr.hasNext()) {
            String s = (String) itr.next();
            System.out.println(s);
            l.add("C");
        }
        System.out.println(l);
    }
    /*
    A
    B
    [A, B, C]
    */
}
```
## Differences Between Fail Fast And Fail Safe Iterators
Property|Fail Fast|Fail Safe|
|---|---|---|
|Does it through ConcurrentModificationException?|Yes|No|
|Is the Cloned Copy will be Created?|No|Yes|
|Memory Problems|No|Yes|
|Examples|ArrayList, Vector, HashMap, HashSet|ConcurrentHashMap, CopyOnWriteArrayList, CopyOnWriteArraySet|
# Enum with Collections
![alt text](<Screenshot 2026-04-12 123534.png>)
## EnumSet
* Ii is a specially designed Set implemented Collection applicable only for Enum.
* Introduced in 1.5 Version.
* EnumSet is internally implemented as bit Vectors which improves performance internally.
* The performance of EnumSet is very high if we want to store Enum constants than traditional Collections (like HashSet, LinkedHashSet, etc).
* All elements of the EnumSet should be from same Enum type only. If we are trying to add elements from different Enums then we will get compile time error (i.e. EnumSet is type safe Collection).
* Iterator returned by EnumSet traverse, Iterate elements in their natural order i.e, the order in which the Enum constants are declared i.e, the order returned by ordinal().
* Enum Iterator never throw ConcurrentModificationException.
* Inside EnumSet we can't add null. Otherwise we will get NullPointerException.
* EnumSet is an abstract class and hence we can't create Object directly by using new keyword.
* EnumSet defined several factory methods to create EnumSet Object.
* EnumSet defines 2 child classes.
    * RegularEnumSet
    * JumboEnumSet
* The factory methods will return this class Objects internally based on size if the size is < 64 then RegularEnumSet will be choosed. Otherwise if size > 64 then JumboEnumSet will be choosed. 
### Constructors (Static Factory Methods)
```java
EnumSet<E> s = EnumSet.allOf(Class<E> elementType);
```
* Creates an EnumSet containing all elements of the specified enum.
```java
EnumSet<E> s = EnumSet.noneOf(Class<E> elementType);
```
* Creates an empty EnumSet for the specified enum type.
```java
EnumSet<E> s = EnumSet.of(E first, E... rest);
```
* Creates a set initially containing the specified element(s).
```java
EnumSet<E> s = EnumSet.range(E from, E to);
```
* Creates a set containing all elements in the range from from to to (inclusive).
```java
EnumSet<E> set = EnumSet.complementOf(EnumSet<E> s);
```
* Creates a set containing all elements of the enum type that are not present in the specified set.
```java
EnumSet<E> set = EnumSet.copyOf(EnumSet<E> s);
```
* Creates a set with the same elements as the specified EnumSet.
```java
EnumSet<E> set = EnumSet.copyOf(Collection<E> c);
```
* Creates a set initialized from the specified collection.
## EnumMap
* It is a specially designed Map to Use Enum type Objects as Keys.
* Introduced in 1.5 Version.
* It implements Serializable and Cloneable interfaces.
* EnumMap is internally implemented by using Bit Vectors (Arrays), which improves performance when compared with traditional Map Object like HashMap etc.
* All Keys to the EnumMap should be from a single Enum. If we are trying to use from different Enum then we will get compile time error. Hence EnumMap is Type Safe.
* Iterator never throw ConcurrentModificationException.
* Iterators of EnumMap iterate elements according to Ordinal value of Enum Keys i.e, in which order Enum constants are declared in the same order only iterator will be iterated.
* null Key is not allowed. Otherwise we will get NullPointerException.
### Constructors
```java
EnumMap m = new EnumMap(Class KeyType);
```
* Creates an empty EnumMap with specified Key type.
```java
EnumMap m = new EnumMap(EnumMap m1);
```
* Creates an EnumMap with the same Key type and the specified EnumMap. Internally containing same Mappings.
```java
EnumMap m = new EnumMap(Map m1);
```
* To create and equivalent EnumMap for given Map.
### Methods
* EnumMap doesn't contain any new Methods. We have to use general Map methods only.
```java
import java.util.*;

enum Priority {
    LOW, MEDIUM, HIGH
}

class Main {
    public static void main(String[] args) {
        EnumMap<Priority, String> m = new EnumMap<Priority, String>(Priority.class);
        m.put(Priority.LOW, "24 Hours Response Time");
        m.put(Priority.MEDIUM, "3 Hours Response Time");
        m.put(Priority.HIGH, "1 Hour Response Time");
        System.out.println(m);
        Set s = m.keySet();
        Iterator<Priority> itr = s.iterator();
        while (itr.hasNext()) {
            Priority p = itr.next();
            System.out.println(p + "........." + m.get(p));
        }
    }
    /*
    {LOW=24 Hours Response Time, MEDIUM=3 Hours Response Time, HIGH=1 Hour Response Time}
    LOW.........24 Hours Response Time
    MEDIUM.........3 Hours Response Time
    HIGH.........1 Hour Response Time
    */
}
```
# Overview of java Queues
![alt text](image-3.png)
## Queue
* If we want to represent a group of individual Objects prior to processing then we should go for Queue.
* Queue is child interface of Collection.
### PriorityQueue
* It is the implementation class of Queue.
* If we want to represent a group of individual Objects prior to processing according to priority then we should go for PriorityQueue.
### BlockingQueue
* It is the child interface of Queue present in java.util.Concurrent Package.
* It is a Thread Safe Collection.
* It is a specially designed Collection not only to store elements but also supports flow control by blocking mechanism.
* If Queue is empty take() (Retrieval Operation) will be blocked until Queue will be updated with items.
* put() will be blocked if Queue is full until space availability.
* This property makes BlockingQueue best choice for Producer Consumer Problem.
* When one Thread producing items to the Queue and the other Thread consuming items from the Queue.
![alt text](image-4.png)
### TransferQueue
* In BlockingQueue we can only put elements into the Queue and if Queue is full then our put() will be blocked until space is available.
* But in TransferQueue we can also block until other Thread receiving our element. Hence this is the behavior of transfer().
* In BlockingQueue we are not required to wait until other Threads receive our element but in TransferQueue we have to wait until some other Thread receive our element.
* TrasferQueue is the best choice for message passing application where guarantee for the delivery.
![alt text](<Screenshot 2026-04-12 230112.png>)
## Deque (I)
It represents a Queue where we can insert and remove elements from Deque, both ends of Queue i.e. Deque means Double Ended Queue.
* It is also pronounced as deck like deck of cards.
![alt text](image-5.png)
### BlockingDeque (I) 1.6 V
* It is the child interface of BlockingQueue and Deque.
* It is a simple Deque with blocking operations but wait for the Deque to become non empty for retrieval operation and wait for space to store element.
![alt text](image-7.png)

![alt text](image-8.png)