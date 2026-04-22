# Introduction
* An array is an indexed collection of fixed number of homogeneous data elements.
* The main advantage of arrays is we can represent multiple values by using single variable so that readability of the code will be improved.
## Limitations Of Object Type Arrays
* Arrays are fixed in size i.e., once we creates an array there is no chance of increasing or decreasing the size based on our requirement. Due to this, to use arrays concept, compulsory we should know size in advance which may not possible always.
* Arrays can hold only homogenous data type elements.
```java
class Main {
    public static void main(String[] args) {
        Main[] s = new Main[10000];
        s[0]=new Main();
        s[1]=new Customer();
    }
    /*
    error: cannot find symbol
        s[1]=new Customer();
                 ^
  symbol:   class Customer
  location: class Main
  */
}
```
* We can solve this problem by using Object type arrays.
```java
class Main {
    public static void main(String[] args) {
        Object[] a = new Object[10000];
        a[0] = new Main();
        a[1] = new Customer();
    }
}
class Customer{
    //Code
}
```
* Arrays concept is not implemented based on some standard data structure and hence readymade method supprt is not available. For every requirement we have to write the code explicitly which increases complexity of programming.
* To overcome the above limitations of arrays we should go for Collections.
## Advantages Of Collections
* Collections are growable in nature i.e., based on our requirement we can increase or decrease the size.
* Collections can hold both homogeneous and hetrogeneous Objects.
* Every collection class is implemented based on some standard data structure. Hence, for every requirement readymade method support is available.
* Being a programmer, we are responsible to use those methods and we are not responsible to implement those methods.
## Differences Between Arrays And Collections
|Arrays|Collections|
|---|---|
|Arrays are fixed in size|Collections are growable in nature|
|With respect to memory, Arrays are not recommended to use|With respect to memory, Collections are recommended to use|
|With respect to performance, Arrays are recommended to use|With respect to performance, Collections are not recommended to use|
|Arrays can hold only homogeneous data elements|Collections can hold both homogeneous and heterogeneous elements|
|Arrays can hold both Primitives and Objects|Collections can hold only Objects but not Primitives|
|Arrays concept is not implemented based on some standard Data Structure. Hence readymade nethod support is not available. For every requirement we have to write the code explicitly which increases complexity of programming| For every Collection class underlying Data Structure is available. Hence readymade method support is available for every requirement. Being a programmer, we can use these methods directly and we are not responsible to implement those methods|

# Collection
* If we want to represent a group of individual objects as a single entity then we should go for Collection.
## Collection Framework
* Collection Framework contains several classes and interfaces which can be used to represent a group of individual objects as a single entity.

|Java|C++|
|---|---|
|Collection|Container|
|Collection Framework|Standard Template Library(STL)|

# 9 Key Interfaces Of Collection Framework
1. Collection(Interface)
2. List(Interface)
3. Set(Interface)
4. SortedSet(Interface)
5. NavigableSet(Interface)
6. Queue(Interface)
7. Map(Interface)
8. SortedMap(Interface)
9. NavigableMap(Interface)

# Collection
* If we want to represent a group of individual objects as a single entity then we should go for collection.
* Collection interface defines the most common methods which are applicable for any Collection Object.
* In general, Collection interface is considered as root interface of Collection Framework.
* There is no concrete class which implements Collection interface directly.
## Difference Between Collection(I) and Collections(C)
* Collection is an interface. If we want to represent a group of individual objects as a single entity then we should go for collection.
* Collections is an Utility class present in java.util package to define several utility methods for Collection objects(like sorting, searching etc).

# List(I)
* It is the child interface of Collection.
* If we want to represent a group of individual objects as a single entity where duplicates are allowed and insertion order must be preserved, then we should go for List.
![alt text](image.png)

Note: In 1.2 Version, Vector and Stack classes are re-engineered to implement List interface.

# Set
* It is the child interface of Collection.
* If we want to represent a group of individual objects as a single entity where duplicates are not allowed and insertion order not required, then we should go for Set.

![alt text](image-1.png)

# SortedSet(I)
* It is the child interface of Set.
* If we want to represent a group of individual objects as a single entity where duplicates are not allowed and all objects should be inserted according to some sorting order, then we should go for SortedSet.

# NavigableSet(I)
* It is the child interface of SortedSet.
* It contains several methods for navigation purposes.

![alt text](image-2.png)
## Differences Between List And Set
|List|Set|
|---|---|
|Duplicates are allowed|Duplicates are not allowed|
|Insertion order is preserved|Insertion order not preserved|

# Queue(I)
* It is the child interface of Collection.
* If we want to represent a group of individual objects prior to processing then we should go for Queue.
* Usually Queue follows FIFO but based on our requirement we can implement our own priority order also.
* Before sending a mail all mailIDs we have to store in some data structure.
* In which order we added mailIDs, in the same order only mail should be delivered. For this requirement, Queue is best choice.
![alt text](image-3.png)

Note:
* All the above interfaces(Collection, List , Set, SortedSet, NavigableSet,and Queue) meant for representing a group of individual objects.
* If we want to represent a group of objects as key-value pairs then we should go for Map.
# Map(I)
* Map is not child interface of Collection.
* If we want to represent a group of objects as key-value pairs then we should go for Map.

|S.No(Key)|Name(Value)|
|---|---|
|101|Rudra|
|102|Vasudev|
* Both key and value are objects only.
* Duplicate keys are not allowed but values can be duplicated.
![alt text](<Screenshot 2026-04-07 170439.png>)

# SortedMap(I)
* It is the child interface of Map.
* If we want to represent a group of key-value pairs according to some sorting order of keys, then we should go for SortedMap.
* In SortedMap, the sorting should be based on key but not based on value.

# NavigableMap
* It is the child interface of SortedMap.
* It defines several methods for navigation purposes.
![alt text](<Screenshot 2026-04-07 172557.png>)

* The following are legacy characters present in Collection Framework.
    1. Enumeration (I)
    2. Dictionary (Abstract Class)
    3. Vector (Concrete Class)
    4. Stack (Concrete Class)
    5. Hashtable (Concrete Class)
    6. Properties (Concrete Class)

![alt text](<Screenshot 2026-04-07 174202.png>)
![alt text](image-4.png)

## Sorting
1. Comparable(I)
2. Comparator(I)
## Utility Classes
1. Collections
2. Arrays
## Cursors
1. Enumeration (I)
2. Iterator (I)
3. Listlterator (I)

# Collection(I)
* If we want to represent group of individual objects as a single entity then we should go for Collection.
* Collection interface defines the most common methods which are applicable for any Collection Object.

```java
boolean add(Object o)
boolean addAll(Collection c)
boolean remove(Object o)
boolean removeAll(Collection c)
void clear()
boolean retainAll(Collection c)   //To Remove All Objects Except those Present in c.
boolean contains(Object o)
boolean containsAll(Collection c)
boolean isEmpty()
int size()
Object[] toArray()
Iterator iterator()
```
Note: 
* There is no concrete class which implements Collection interface directly.
# List
* List is child interface of Collection.
* If we want to represent a group of individual objects as a single entity where duplicates are allowed and insertion order must be preserved, then we should go for List.
* We can preserve insertion order via index and we can differentiate duplicate objects by using index. Hence, index will play very important role in List.
* List interface defines the following specific methods
```java
void add(int index, Object o)
boolean addAll(int index, Collection c)
Object get(int index)
Object remove(int index)
Object set(int index, Object o)    //To Replace the Element Present at specified Index with provided Object and Returns Old Object.
int indexOf(Object o) //Returns Index of 1 st Occurrence of 'o'
int lastIndexOf(Object o)
ListIterator listIterator();
```
## ArrayList
* The underlying data structure is resizable array or growable array.
* Duplicates Objects are allowed.
* Insertion order is preserved.
* Hetrogenous objects are allowed(Except TreeSet and TreeMap, everywhere hetrogeneous objects are allowed).
* null insertion is possible.
### Constructors
```java
ArrayList l = new ArrayList();
```
* Creates an empty ArrayList Object with default initial capacity 10.
* Once ArrayList reaches its max capacity, then a new ArrayList Object will be created with
```
NewCapacity=(CurrentCapacity*3/2)+1
```

```java
ArrayList l = new ArrayList(int initialCapacity);
```
* Creates an empty ArrayList Object with specified initialCapacity.

```java
ArrayList l = new ArrayList(Collection c);
```
* Creates an equivalent ArrayList Object for the given Collection.
```java
import java.util.ArrayList;
class Main {
    public static void main(String[] args) {
        ArrayList l = new ArrayList();
        l.add("A");
        l.add(10);
        l.add("A");
        l.add(null);
        System.out.println(l);
        l.remove(2);
        System.out.println(l);
        l.add(2, "M");
        l.add("N");
        System.out.println(l);
    }
    /*
    [A, 10, A, null]
    [A, 10, null]
    [A, 10, M, null, N]
    */
}
```
* Usually we can use Collections to hold and transfer objects from one location to another location(Container).
* To provide support for this requirement, every Collection class by default implements Serializable and Cloneable interfaces.
* ArrayList and Vector classes implements RandomAccess interface so that any random element we can access with the same speed.
* RandomAccess interface present in java.util package and it does not contain any methods. It is a marker interface, where required ability will be provided automatically by the JVM.
* ArrayList is the best choice if our frequent operation is retrival operation(because ArrayList implements RandomAccess interface).
* ArrayList is the worst choice if our frequent operation is insertion or deletion in the middle(because it required several shift operations).
### Differences between ArrayList and Vector

|ArrayList|Vector|
|---|---|
|Every method present in the ArrayList is non-synchronized|Every method present in the Vector is synchronized|
|At a time, multiple Threads are allowed to operate on ArrayList Object and hence it is not Thread safe|At a time, only one Thread is allowed to operate on Vector Object and hence it is Thread safe|
|Relatively performance is high because Threads are not required to wait to operate on ArrayList Object|Relatively performance is low because Threads are required to wait to operate on Vector Objects|
|Introduced in 1.2 Version and it is non-legacy|Introduced in 1.0 Version and it is legacy|

### How to get Synchronized Version of ArrayList Object?
* By default, ArrayList is non-synchronized but we can get synchronized version of ArrayList Object by using synchronizedList() of Collections class.
```java
public static List synchronizedList(List l)
```
```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
class Main {
    public static void main(String[] args) {
        ArrayList al = new ArrayList();
        List l = Collections.synchronizedList(al);
        //l - Synchronized
        //al - Non-synchronized
    }
}
```
* Similarly we can get synchronized version of Set and Map Objects by using the following methods of Collections class.
```java
public static Set synchronizedSet(Set s)
public static Map synchronizedMap(Map m)
```

##  LinkedList
* The underlying Data Structure is Doubly Linked List.
* Insertion order is preserved.
* Duplicate Objects are allowed.
* Hetrogeneous Objects are allowed.
* null insertion is possible.
* LinkedList implements Serializable and Cloneable interfaces but not RandomAccess.
* LinkedList is best choice if our frequent operation is insertion or deletion in the middle.
* LinkedList is the worst choice if our frequent operation is retrival operation.
### Constructors
```java
LinkedList l = new LinkedList();
```
* Creates an empty LinkedList Object.
```java
LinkedList l = new LinkedList(Collection c);
```
* Creates an equivalent LinkedList Object for the given Collection.
### Methods
* Usually we can use LinkedList to develop Stacks and Queues.
* To provide support for this requirement, LinkedList class defines the following specific methods.
```java
void addFirst(Object o)
void addLast(Object o)
Object getFirst()
Object getLast()
Object removeFirst()
Object removeLast()
```
```java
import java.util.LinkedList;
class Main {
    public static void main(String[] args) {
        LinkedList l = new LinkedList();
        l.add("Rudra");
        l.add(30);
        l.add(null);
        l.add("Durga");
        l.set(0, "Vasudev");
        l.add(0, "Yaswanth");
        l.removeLast();
        l.addFirst("VYR");
        System.out.println(l);
    }
    //[VYR, Yaswanth, Vasudev, 30, null]
}
```
## Differences Between LinkedList And ArrayList
|ArrayList|LinkedList|
|---|---|
|Best choice if our frequent operation is Retrieval operation|Best choice if our frequent operation is insertion or deletion in the middle|
|Worst choice if our frequent operation is insertion or deletion in the middle because internally several shift operations are performed|Worst choice if our frequent operation is Retrieval operation|
|The elements will be stored in consecutive memory locations and hence retrival operation will become easy|The elements won't be stored in consecutive memory locations and hence retrival operation will become difficult or complex|

## Vector
* The underlying data structure is resizable array or growable array.
* Duplicates Objects are allowed.
* Insertion order is preserved.
* Hetrogenous objects are allowed.
* null insertion is possible.
* It implements Serializable, Cloneable and RandomAccess interface.
* Every method present in vector is synchronized and hence Vector Object is Thread safe.
### Constructors
```java
Vector v = new Vector();
```
* Created an empty Vector Object with default initial capacity 10.
* Once Vector reaches it's max capacity, then a new Vector Object will be created with
```
new capacity=current capacity*2
```
```java
Vector v = new Vector(int initialCapacity);
```
* Creates an empty Vector Object with specified initial capacity.
```java
Vector v = new Vector(int initialCapacity, int incrementalCapacity);
```
```java
Vector v = new Vector(Collection c);
```
* Creates an equivalent Vector Object for the given Collection.
* This constructor meant for inter conversion between Collection Objects.
### Methods
```java
//To Add Elements
add(Object o)   //Collection
add(int index, Object o)    //List
addElement(Object o)    //Vector
```
```java
//To Remove Elements:
remove(Object o)    //Collection
removeElement(Object o) //Vector
remove(int index)   //List
removeElementAt(int index)  //Vector
clear()     //Collection
removeAllElements() //Vector
```
```java
//To Retrive Elements:
Object get(int index)   //List
Object elementAt(int index) //Vector
Object firstElement()   //Vector
Object lastElement()    //Vector
```
```java
//Some Other Methods:
int size()
int capacity()
Enumeration element()
```
```java
import java.util.Vector;
class Main {
    public static void main(String[] args) {
        Vector v = new Vector();
        System.out.println(v.capacity());
        for (int i = 1; i <= 10; i++) {
            v.addElement(i);
        }
        System.out.println(v.capacity());
        v.addElement("A");
        System.out.println(v.capacity());
        System.out.println(v);
    }
    /*
    10
    10
    20
    [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, A]
    */
}
```
```java
import java.util.Vector;
class Main {
    public static void main(String[] args) {
        Vector v = new Vector(10,5);
        System.out.println(v.capacity());
        for (int i = 1; i <= 10; i++) {
            v.addElement(i);
        }
        System.out.println(v.capacity());
        v.addElement("A");
        System.out.println(v.capacity());
        System.out.println(v);
    }
    /*
    10
    10
    15
    [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, A]
    */
}
```
## Stack
* It is the child class of Vector.
* It is a specially designed class for LIFO.
### Constructor
```java
Stack s = new Stack();
```
### Methods
```java
Object push(Object o)
```
* To Insert an Object into the Stack.
```java
Object pop()
```
* To Remove and Return Top of the Stack.
```java
Object peek()
```
* To Return Top of the Stack without Removal.
```java
boolean empty()
```
* Returns true if Stack is Empty
```java
int search(Object o)
```
* Returns Offset if the Element is Available Otherwise Returns -1.
```java
import java.util.Stack;
class Main {
    public static void main(String[] args) {
        Stack s = new Stack();
        s.push("A");
        s.push("B");
        s.push("C");
        System.out.println(s);
        System.out.println(s.search("A"));
        System.out.println(s.search("Z"));
    }
    /*
    [A, B, C]
    3
    -1
    */
}
```
![alt text](image-5.png)

# The 3 Cursors of Java
* If we want to get object one by one from the Collection then we should go for Cursors.
* There are 3 types of cursors present in java
    1. Enumeration
    2. Iterator
    3. ListIterator
## Enumeration
* We can use Enumeration to get Objects one by one from Legacy Collection Object.
* We can create Enumeration Object by using elements() of Vector class.
```java
public Enumeration elements();
```
```java
Enumeration e = v.elements();   //v - Vector Object
```
### Methods
```java
public booleanhasMoreElements();
public Object nextElement();
```
```java
import java.util.Enumeration;
import java.util.Vector;
class Main {
    public static void main(String[] args) {
        Vector v = new Vector();
        for (int i = 0; i <= 10; i++) {
            v.addElement(i);
        }
        System.out.println(v);
        Enumeration e = v.elements();
        while (e.hasMoreElements()) {
            Integer I = (Integer) e.nextElement();
            if (I % 2 == 0)
                System.out.println(I);
        }
        System.out.println(v);
    }
    /*
    [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
    0
    2
    4
    6
    8
    10
    [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
    */
}
```
### Limits Of Enumeration
* We can apply Enumeration concept only for Legacy classes and it is not a universal cursor.
* By using Enumeration, we can get only read access and we can not perform remove operation.
* To overcome above limitations, we should go for Iterator.

## Iterator
* We can apply Iterator concept for any Collection Object and hence, it is universal Cursor.
* By using Iterator we can perform both read and remove operations.
* We can create Iterator Object by using iterator() of Collection interface.
```java
public Iterator iterator();
```
```java
Iterator itr = c.iterator();
//c - Any Collection Object
```
### Methods
```java
public boolean hasNext()
public Object next()
public void remove()
```
```java
import java.util.ArrayList;
import java.util.Iterator;
class Main {
    public static void main(String[] args) {
        ArrayList l = new ArrayList();
        for (int i = 0; i <= 10; i++) {
            l.add(i);
        }
        System.out.println(l);
        Iterator itr = l.iterator();
        while (itr.hasNext()) {
            Integer I = (Integer) itr.next();
            if (I % 2 == 0)
                System.out.println(I);
            else
                itr.remove();
        }
        System.out.println(l);
    }
    /*
    [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
    0
    2
    4
    6
    8
    10
    [0, 2, 4, 6, 8, 10]
    */
}
```
### Limitations Of Iterator
* By using Enumeration and Iterator, we can always move only towards forward direction and we can not move towards backward direction. These are single Direction cursors. But not Bi-directional Cursor.
* By using Iterator we can perform only read and remove operations and we can not perform replacement and addition of new objects.
* To overcome above limitations, we should go for ListIterator.
## ListIterator
* By using ListIterator, we can move either to forward or backward direction and hence it is bi-directional Cursor.
* By using ListIterator, we can perform replacement and addition of new objects in addition to read and remove operations.
* We can create ListIterator by using listIterator() of List interface.
```java
public ListIterator listIterator();
```
```java
ListIteratorltr = l.listIterator();
//l - Any List Object
```
### Methods
* ListIterator is the child interface of Iterator and hence all methods present in Iterator by default available to the ListIterator.

![alt text](image-6.png)
* ListIterator defines the following 9 Methods.
```java
//Forward Movement
public booleanhasNext()
public Object next()
public int nextIndex()
//Backward Movement
public boolean hasPrevious()
public Object previous()
public int previousIndex()
//Extra Operations
public void remove()
public void add(Object new)
public void set(Object new)
```
```java
import java.util.LinkedList;
import java.util.ListIterator;
class Main {
    public static void main(String[] args) {
        LinkedList l = new LinkedList();
        l.add("VYR");
        l.add("Rudra");
        l.add("Vasudev");
        l.add("Yaswanth");
        System.out.println(l);
        ListIterator ltr = l.listIterator();
        while (ltr.hasNext()) {
            String s = (String) ltr.next();
            if (s.equals("Rudra"))
                ltr.remove();
            else if (s.equals("Yaswanth"))
                ltr.add("VasudevRudra");
            else if (s.equals("Vasudev"))
                ltr.add("YaswanthRudra");
        }
        System.out.println(l);
    }
    /*
    [VYR, Rudra, Vasudev, Yaswanth]
    [VYR, Vasudev, YaswanthRudra, Yaswanth, VasudevRudra]
    */
}
```
Note: The most powerful Cursor is ListIterator. But it's limitation is, it is applicable only for List objects.

## Comparison Table of 3 Cursors
|Property|Enumeration|Iterator|ListIterator|
|---|---|---|---|
|Where we can apply?|Only Legacy Classes|Any Collection Objects|Only List Objects|
|Is it Legacy?|Yes(1.0 Version)|No(1.2 Version)|No(1.2 Version)|
|Movement|Single Direction (Only Forward)|Single Direction (Only Forward)|Bi-Direction|
|Allowed Operations|Only Read|Read, Remove|Read, Remove, Replace, Add|
|How we can get?|By using elements() of Vector class|By using iterator() of Collections(I)|By Using listIterator() of List(I)|
|Methods|2 Methods|3 Methods|9 Methods|

## Internal Implementation of Cursors
```java
import java.util.Enumeration;
import java.util.Iterator;
import java.util.ListIterator;
import java.util.Vector;

class Main {
    public static void main(String[] args) {
        Vector v = new Vector();
        Enumeration e = v.elements();
        Iterator itr = v.iterator();
        ListIterator ltr = v.listIterator();
        System.out.println(e.getClass().getName());
        System.out.println(itr.getClass().getName());
        System.out.println(ltr.getClass().getName());
    }
    /*
    java.util.Vector$1
    java.util.Vector$Itr
    java.util.Vector$ListItr
    */
}
```
# Set
![alt text](image-7.png)
* Set is child interface of Collection.
* If we want to represent a group of individual objects as a single entity where duplicates are not allowed and insertion order is not preserved.
* Set interface does not contain any new method and we have to use only Collection interface methods.
## HashSet
* The underlying data structure is Hash table.
* Duplicate objects are not allowed.
* Insertion order is not preserved and it is based on HashCode of objects.
* null insertion is possible(only once).
* Hetrogeneous objects are allowed.
* Implements Serializable and Cloneable but not RandomAccess.
* HashSet is the best choice if our frequent operation is search operation.

Note: In HashSet duplicates are not allowed and if we are trying to insert duplicates then we won't get any compile time or runtime errors and add() simply returns false.
```java
import java.util.HashSet;
class Main {
    public static void main(String[] args) {
        HashSet h = new HashSet();
        System.out.println(h.add("A"));
        System.out.println(h.add("A"));
    }
    /*
    true
    false
    */
}
```
### Constructors
```java
HashSet h = new HashSet();
```
* Creates an empty HashSet Object with default initial capacity 16 and default Fill Ratio: 0.75.
```java
HashSet h = new HashSet(int initialCapacity);
```
* Creates an empty HashSet Object with specified initial capacity and default Fill Ratio: 0.75.
```java
HashSet h = new HashSet(int initialCapacity, float fillRatio);
```
```java
HashSet h = new HashSet(Collection c);
```
* Creates an equivalent HashSet for the given Collection.
* This constructor meant for inter conversion between Collection Objects.
### Load Factor (or) Fill Ratio
* After filling how much ratio a new HashSet Object will be creates, this ratio is called Fill Ratio.
* Fill Ratio 0.75 means after filling 75% automatically a new HashSet Object will be created.
* This factor is called Fill Ratio or Load Factor.
```java
import java.util.HashSet;
class Main {
    public static void main(String[] args) {
        HashSet h = new HashSet();
        h.add("B");
        h.add("C");
        h.add("D");
        h.add("Z");
        h.add(null);
        h.add(10);
        System.out.println(h.add("Z"));
        System.out.println(h);
    }
    /*
    false
    [null, B, C, D, Z, 10]
     */
}
```
## LinkedHashSet:
* It is the child class of HashSet.
* It is exactly same as HashSet(including Constructors and Methods) except the following differences.

|HashSet|LinkedHashSet|
|---|---|
|The underlying data structure is HashTable|Underlying data structure is a combination of LinkedList and HashTable|
|Insertion Order is not preserved|Insertion Order is preserved|
|Introduced in 1.2 Version|Introduced in 1.4 Version|
* In the above program in HashSet, if we replace HashSet with LinkedHashSet then the output will be in preserved order.
```java
import java.util.LinkedHashSet;
class Main {
    public static void main(String[] args) {
        LinkedHashSet h = new LinkedHashSet();
        h.add("B");
        h.add("C");
        h.add("D");
        h.add("Z");
        h.add(null);
        h.add(10);
        System.out.println(h.add("Z"));
        System.out.println(h);
    }
    /*
    false
    [B, C, D, Z, null, 10]
     */
}
```
Note: In general we can use LinkedHashSet to develop cache based applications where duplicates are not allowed and insertion order preserved.
## SortedSet
* SortedSet is the child interface of Set.
* If we want to represent a group of individual objects according to some sorting order without duplicates then we should go for SortedSet.
* SortedSet interface defines the following specific methods.
```java
Object first();
```
Returns 1st element of the SortedSet.
```java
Object last();
```
* Returns last element of the SortedSet.
```java
SortedSet headSet(Object obj);
```
* Returns SortedSet whose elements are < Object.
```java
SortedSet tailSet(Object obj);
```
* Returns SortedSet whose elements are >= Object.
```java
SortedSetsubSet(Object obj1, Object obj2);
```
* Returns SortedSet whose elements are >= obj1 and < obj2.
```java
Comparator comparator();
```
* Returns Comparator Object that describes Underlying sorting technique.
* If we are using default natural sorting order then we will get null.
* The default natural sorting order for numbers are ascending order and for String objects are alphabetical order.
![alt text](image-8.png)
## TreeSet
* The underlying data structure is Balanced Tree.
* Duplicate Objects are not allowed.
* Insertion order is not preserved.
* Hetrogeneous objects are not allowed otherwise we will get runtime exception saying ClassCastException.
* null insertion is possible but only once.
* TreeSet implements Serializable, Cloneable but not RandomAccess.
* All objects will be inserted based on some sorting order.
* It may be default natural sorting order or customized sorting order.
### Constructors
```java
TreeSet t = new TreeSet();
```
* Creates an empty TreeSet Object where all elements will be inserted according to default natural sorting order.
```java
TreeSet t = new TreeSet(Comparator c);
```
* Creates an empty TreeSet Object where all elements will be inserted according to customized sorting order which is described by Comparator Object.
```java
TreeSet t = new TreeSet(Collection c);
```
```java
TreeSet t = new TreeSet(SortedSet s);
```
```java
import java.util.TreeSet;
class Main {
    public static void main(String[] args) {
        TreeSet t = new TreeSet();
        t.add("A");
        t.add("a");
        t.add("B");
        t.add("Z");
        t.add("L");
        System.out.println(t);  //[A, B, L, Z, a]
        t.add(null);
        //Exception in thread "main" java.lang.NullPointerException
        t.add(new Integer(10));
        //Exception in thread "main" java.lang.ClassCastException: class java.lang.String cannot be cast to class java.lang.Integer
    }
}
```
### null Acceptance
* For non-empty TreeSet, if we are trying to insert null then we will get NullPointerException.
* For empty TreeSet as the first element null is allowed. But, after inserting that null if we are trying to insert any other then we will get runtime exception saying NullPointerException.

Note: Until 1.6 Version, null is allowed as the first element to the empty TreeSet. But, from 1.7 Version onwards null is not allowed even as the first element i.e., null such type of story not applicable for TreeSet from 1.7 Version.

```java
import java.util.TreeSet;
class Main {
    public static void main(String[] args) {
        TreeSet t = new TreeSet();
        t.add(new StringBuffer("A"));
        t.add(new StringBuffer("a"));
        t.add(new StringBuffer("B"));
        t.add(new StringBuffer("Z"));
        t.add(new StringBuffer("L"));
        System.out.println(t);  
    }
    /* Upto Java 11
    ClassCastException: class java.lang.StringBuffer cannot be cast to class java.lang.Comparable
    */
    /*From Java 11
    [A, B, L, Z, a]
    */
}
```
* If we are depending on natural on default sorting order, compulsory the objects should be homogeneouse and Comparable.
* Otherwise, we will get runtime exception saying ClassCastException.
* An Object is said to be Comparable if and only if corresponding class implements Comparable interface.
* String class and all Wrapper Classes already implements Comparable interface but StringBuffer class does not implement Comparable interface.
* Hence we got ClassCastException upto Version 11.
* But from Version 11, StringBuffer and StringBuilder classes also implements Comparable.
### Comparable(I)
* It is present in java.lang package and contains only one method.
```java
public int compareTo(Object o);
```
```
obj1.compareTo(obj2)
        |- Returns –ve if and only if obj1 has to come before obj2
        |- Returns +ve if and only if obj1 has to come after obj2
        |- Returns 0 if and only if obj1 and obj2 are equal
```
```java
class Main {
    public static void main(String[] args) {
        System.out.println("A".compareTo("Z"));
        System.out.println("Z".compareTo("K"));
        System.out.println("Z".compareTo("Z"));
        System.out.println("Z".compareTo(null));
    }
    /*
    -25
    15
    0
    Exception in thread "main" java.lang.NullPointerException: Cannot read field "value" because "anotherString" is null
    */
}
```
* If we are depending on default natural sorting order then while adding objects into the TreeSet, JVM will call compare to method.
```java
import java.util.TreeSet;

class Main {
    public static void main(String[] args) {
        TreeSet t = new TreeSet<>();
        t.add("K"); //[K]
        t.add("Z"); //"Z".compareTo("K");->+ve->[K,Z]
        t.add("A"); //"A".compareTo("K");->-ve->[A,K,Z]
        t.add("A"); //"A".compareTo("K");->-ve & "A".compareTo("A");->0
        System.out.println(t);  //[A, K, Z]
    }
}
```
```java
obj1.compareTo(obj2)
//obj1 -> The Object which is to be inserted
//obj2 -> The Object which is already inserted
```
Note: If default natural sorting not available or if we are not satisfied with default natural sorting order then we can go for customized sorting by using Comparator.
* Comparable meant for default natural sorting order whereas Comparator meant for customized sorting order.
### Comaparator
* Comparator present in java.util package and it defines 2 methods which are compare() and equals().
```java
public int compare(Object obj1, Object obj2);
    |-Returns –ve if and only if obj1 has to come before obj2.
    |-Returns +ve if and only if obj1 has to come after obj2.
    |-Returns 0 if and only if obj1 and obj2 are equal.
```
```java
public boolean equals(Object o);
```
* Whenever we are implementing Comparator interface, compulsory we should provide implementation only for compare() and we are not required to provide implementation for equals() because, it is already available to our class from Object class through inheritance.

Q. Write a program to insert Integer Objects into the TreeSet where the sorting order is Descending Order.
```java
import java.util.Comparator;
import java.util.TreeSet;
class TreeSetDemo {
    public static void main(String[] args) {
        TreeSet t = new TreeSet(new MyComparator());    //->1
        t.add(10);
        t.add(0);
        t.add(15);
        t.add(5);
        t.add(20);
        t.add(20);
        System.out.println(t);  //[20, 15, 10, 5, 0]
    }
}
class MyComparator implements Comparator {
    public int compare(Object obj1, Object obj2) {
        Integer i1 = (Integer) obj1;
        Integer i2 = (Integer) obj2;
        if (i1 < i2)
            return +1;
        else if (i1 > i2)
            return -1;
        else
            return 0;
    }
}
```
* At line 1, if we are not passing Comparator Object then internally JVM will call compareTo() which is meant for default natural sorting order. In this case output is [0,10,15,20].
* At Line 1, if we are passing Comparator Object then JVM will call compare() which is meant for customized sorting. In this case output is [20,15,10,5,0].
### Various Possible Implementations of compare()
```java
Integer I1 = (Integer) obj1;
Integer I2 = (Integer) obj2;
return I1.compareTo(I2); // [0, 5, 10, 15, 20] Ascending Order
return -I1.compareTo(I2); // [20, 15, 10, 5.0] Descending Order
return I2.compareTo(I1); // [20, 15, 10, 5.0]
return -I2.compareTo(I1); // [0, 5, 10, 15, 20]
return +1; // [10, 0, 15, 5, 20, 20] Insertion Order
return -1; // [20, 20, 5, 15, 0, 10] Reverse of Insertion Order
return 0; // [10] Only 1st Inserted Element Present And All Remaining Elements Treated as Duplicates
```

Q. Write a program to insert String objects in to the TreeSet where all elements should be inserted according to reverse of alphabetical order.
```java
import java.util.Comparator;
import java.util.TreeSet;
class TreeSetDemo {
    public static void main(String[] args) {
        TreeSet t = new TreeSet(new MyComparator());
        t.add("Rudra");
        t.add("Vasudev");
        t.add("Yaswanth");
        t.add("Triveni");
        t.add("VYR");
        System.out.println(t);  //[Yaswanth, Vasudev, VYR, Triveni, Rudra]
    }
}
class MyComparator implements Comparator {
    public int compare(Object obj1, Object obj2) {
        String s1 = obj1.toString();
        String s2 = (String) obj2;
        return s2.compareTo(s1);
        // return -s1.compareTo(s2);
    }
}
```

Q. Write a program to insert StringBuffer objects into the TreeSet where sorting order is alphabetical order.
```java
//upto Java 11
import java.util.Comparator;
import java.util.TreeSet;
class TreeSetDemo {
    public static void main(String[] args) {
        TreeSet t = new TreeSet(new MyComparator());
        t.add(new StringBuffer("A"));
        t.add(new StringBuffer("Z"));
        t.add(new StringBuffer("K"));
        t.add(new StringBuffer("L"));
        System.out.println(t);  //[A, K, L, Z]
    }
}
class MyComparator implements Comparator {
    public int compare(Object obj1, Object obj2) {
        String s1 = obj1.toString();
        String s2 = obj2.toString();
        return s1.compareTo(s2);
    }
}
```
```java
//From Java 11
import java.util.Comparator;
import java.util.TreeSet;
class TreeSetDemo {
    public static void main(String[] args) {
        TreeSet t = new TreeSet(new MyComparator());
        t.add(new StringBuffer("A"));
        t.add(new StringBuffer("Z"));
        t.add(new StringBuffer("K"));
        t.add(new StringBuffer("L"));
        System.out.println(t);  //[A, K, L, Z]
    }
}
class MyComparator implements Comparator {
    public int compare(Object obj1, Object obj2) {
        StringBuffer s1 = (StringBuffer)obj1;
        StringBuffer s2 = (StringBuffer)obj2;
        return s1.compareTo(s2);
    }
}
```
Note:
* If we are depending on default natural sorting order compulsory objects should be homogeneous and comparable. Otherwise we will get runtime exception saying ClassCastException.
* If we are defining our own sorting by Comparator then objects need not be comparable and homogeneous i.e., we can add hetrogeneous non-comparable objects also.

Q. write a program to insert String and StringBuffer objects into TreeSet where sorting order is increasing length order. If 2 objects having same length then consider their alphabetical order.
```java
import java.util.Comparator;
import java.util.TreeSet;
class TreeSetDemo {
    public static void main(String[] args) {
        TreeSet t = new TreeSet(new MyComparator());
        t.add("A");
        t.add(new StringBuffer("ABC"));
        t.add(new StringBuffer("AA"));
        t.add("XX");
        t.add("ABCE");
        t.add("A");
        System.out.println(t);  //[A, AA, XX, ABC, ABCE]
    }
}
class MyComparator implements Comparator {
    public int compare(Object obj1, Object obj2) {
        String s1 = obj1.toString();
        String s2 = obj2.toString();
        int i1 = s1.length();
        int i2 = s2.length();
        if (i1 < i2)
            return -1;
        else if (i1 > i2)
            return 1;
        else
            return s1.compareTo(s2);
    }
}
```

### Comparable Vs Comparator
* For predefined comparable classes default natural sorting order already available.
* If we are not satisfied with that default natural sorting order then we can define our own sorting by using comparator.
* For predefined non-comparable classes(like StringBuffer) default natural sorting order not already available.
* We can define our own sorting by using comparator.
* For our own classes like employee, the person who is writing the class is responsible to define default natural sorting order by implementing comparable interface.
* The person who is using our class, if he is not satisfied with default natural sorting order then he can define his own sorting by using comparator.
![alt text](image-9.png)
```java
import java.util.Comparator;
import java.util.TreeSet;
class Employee implements Comparable {
    String name;
    int eid;
    Employee(String name, int eid) {
        this.name = name;
        this.eid = eid;
    }
    public String toString() {
        return name + "-----" + eid;
    }
    public int compareTo(Object obj) {
        int eid1 = this.eid;
        Employee e = (Employee) obj;
        int eid2 = e.eid;
        if (eid1 < eid2)
            return -1;
        else if (eid1 > eid2)
            return 1;
        else
            return 0;
    }

}
class Main {
    public static void main(String[] args) {
        Employee e1 = new Employee("Nag", 100);
        Employee e2 = new Employee("Bala", 200);
        Employee e3 = new Employee("Chiru", 50);
        Employee e4 = new Employee("Venki", 150);
        Employee e5 = new Employee("Nag", 100);
        TreeSet t = new TreeSet();
        t.add(e1);
        t.add(e2);
        t.add(e3);
        t.add(e4);
        t.add(e5);
        System.out.println(t);  //[Chiru-----50, Nag-----100, Venki-----150, Bala-----200]
        TreeSet t1 = new TreeSet(new MyComparator());
        t1.add(e1);
        t1.add(e2);
        t1.add(e3);
        t1.add(e4);
        t1.add(e5);
        // System.out.println(t1); /[Bala-----200, Chiru-----50, Nag-----100, Venki-----150]
    }
}
class MyComparator implements Comparator {
    public int compare(Object obj1, Object obj2) {
        Employee e1 = (Employee) obj1;
        Employee e2 = (Employee) obj2;
        String s1 = e1.name;
        String s2 = e2.name;
        return s1.compareTo(s2);
    }
}
```
### Comparison of Comparable and Comparator
|Comparable|Comparator|
|---|---|
|It is meant for default natural sorting order|It is meant for customized sorting order|
|Present in java.lang package|Present in java.util package|
|It defines only 1 method i.e., compareTo()|It defines 2 methods that are compare() and equals()|
|String, StringBuffer, StringBuilder, CharBuffer, Date and Time, File Systems, networking and all wrapper classes implement Comparable interface|The only implemented classes of Comparator are Collator and RuleBasedCollator|

### Comparison Table of Set implemented Classes
|Property|HashSet|LinkedHashSet|TreeSet|
|---|---|---|---|
|Underlying Data Structure|HashTable|Combination of LinkedList and HashTable|BalancedTree|
|Duplicate Objects|Not Allowed|Not Allowed|Not Allowed|
|Insertion Order|Not Preserved|Preserved|Not Preserved|
|Sorting Order|Not Applicable|Not Applicable|Applicable|
|Hetrogeneous Objects|Allowed|Allowed|Not Allowed|
|null Acceptance|Allowed|Allowed|For empty TreeSet as 1st element null is allowed|

Note: For empty TreeSet as the 1st element null is allowed but this rule is applicable until 1.6 Version only. From 1.7 Version onwards, null is not allowed even as the first element.

# Map
![alt text](image-4.png)
* Map is not child interface of Collection.
* If we want to represent a group of objects as Key-Value pairs then we should go for Map.
![alt text](image-10.png)
* Both keys and values are objects only.
* Duplicate Keys are not allowed but Values can be duplicated.
* Each Key-Value pair is called Entry.
* Hence, Map is considered as a Collection of Entry objects.
## Methods
```java
Object put(Object key, Object value);
```
* To add one Key-Value pair to the Map.
* If the Key is already present then old value will be replaced with new value and returns old value.
```java
m.put(101,"Rudra"); //null
m.put(102,"Vasudev");   //null
m.put(101,"VYR");   //Rudra
```
![alt text](image-11.png)
```java
void putAll(Map m)
```
```java
Object get(Object key)
```
* Returns the Value associated with specified key.
```java
Object remove(Object key)
```
* Removes the Entry associated with specified Key.
```java
boolean containsKey(Object key)
```
```java
boolean containsValue(Object value)
```
```java
boolean isEmpty()
```
```java
int size()
```
```java
void clear()
```
```java
// Collection Views of Map
Set keySet()
Collection values()
Set entrySet()
```
## Entry (I)
* A Map is a group of Key-Value pairs and each Key-Value pair is called an Entry.
* Hence, Map is considered as a Collection of Entry Objects.
* Without existing Map Object there is no chance of existing Entry Object.
* Hence, Entry interface is defined inside Map interface.
```java
interface Map {
    interface Entry {
        //Entry specific methods and we can apply only on Entry Object
        Object getKey()
        Object getValue()
        Object setValue(Object new)
    }
}
```
## HashMap
* The underlying data structure is HashTable.
* Insertion order is not preserved and it is based on hashCode of Keys.
* Duplicate Keys are not allowed but Values can be duplicated.
* Hetrogeneous objects are allowed for both Key and Value.
* null is allowed for Key but only once.
* null is allowed for Values for any number of times.
* HashMap implements Serializable, Cloneable but not RandomAccess.
* HashMap is the best choice if our frequent operation is search operation.
```java
HashMap m = new HashMap();
```
* Creates an empty HashMap Object with default initial capacity 16 and default Fill Ratio 0.75.
```java
HashMap m = new HashMap(int initialCapacity);
```
* Creates an empty HashMap Object with specified initial Capacity and default Fill Ratio 0.75.
```java
HashMap m = new HashMap(int initialCapacity, float fillRatio);
```
```java
HashMap m = new HashMap(Map m1);
```
```java
import java.util.*;
class Main {
    public static void main(String[] args) {
        HashMap m = new HashMap();
        m.put("Vasudev", 700);
        m.put("Rudra", 800);
        m.put("Yaswanth", 200);
        m.put("VYR", 500);
        System.out.println(m);
        System.out.println(m.put("Vasudev", 1000));
        Set s = m.keySet();
        System.out.println(s);
        Collection c = m.values();
        System.out.println(c);
        Set s1 = m.entrySet();
        System.out.println(s1);
        Iterator itr = s1.iterator();
        while (itr.hasNext()) {
            Map.Entry m1 = (Map.Entry) itr.next();
            System.out.println(m1.getKey() + "....." + m1.getValue());
            if (m1.getKey().equals("VYR")) {
                m1.setValue(10000);
            }
        }
        System.out.println(m);
    }
    /*
    {Yaswanth=200, Vasudev=700, Rudra=800, VYR=500}
    700
    [Yaswanth, Vasudev, Rudra, VYR]
    [200, 1000, 800, 500]
    [Yaswanth=200, Vasudev=1000, Rudra=800, VYR=500]
    Yaswanth.....200
    Vasudev.....1000
    Rudra.....800
    VYR.....500
    {Yaswanth=200, Vasudev=1000, Rudra=800, VYR=10000}
    */
}
```
## Differences between HashMap and Hashtable
|HashMap|HashTable|
|---|---|
|Every method present in HashMap is not synchronized|Every method present in HashTable is synchronized|
|At a time, multiple Threads allowed to operate on HashMap Object and hence it is not Thread safe| At a time, only one Thread is allowed to operate on HashTable and hence it is Thread safe|
|Relatively performance is high because Threads are not required to wait to operate on HashMap Object|Relatively performance is low because Threads are required to wait to operate on HashTable Object|
|null is allowed for both Key and Value|null is not allowed for Keys and Values, Otherwise we will get NullPointerException|
|Introduced in 1.2 version and it is not Legacy|Introduced in 1.0 Version and it is Legacy|

## How to get Synchronized Version of HashMap Object?
* By default, HashMap is non-synchronized but we can get synchronized version of HashMap Object by using synchronizedMap() of Collections class.
```java
public static Map synchronizedMap(Map m)
```
```java
import java.util.*;
class Main{
    public static void main(String[] args) {
        HashMap m = new HashMap();
        Map m1 = Collections.synchronizedMap(m);
        //m1 - Synchronized
        //m - Non-synchronized
    }
}
```
## LinkedHashMap
* LinkedHashMap is the child class of HashMap.
* It is exactly same as HashMap(including Methods and Constructors) except the following differences.

|HashMap|LinkedHashMap|
|---|---|
|The underlying data structure is HashTable|Underlying data structure is a combination of LinkedList and HashTable(Hybrid Data Structure)|
|Insertion Order is not preserved and it is based on hashCode of Keys|Insertion Order is preserved|
|Introduced in 1.2 Version|Introduced in 1.4 Version|

* In the above HashMap program, if we replace HashMap with LinkedHashMap then output is {Vasudev=700, Rudra=800, Yaswanth=200, VYR=500} i.e., insertion order is preserved.
* LinkedHashSet and LinkedHashMap are commonly used for developing Cache based applications.

Note: In general, == meant for address comparison(reference comparison) whereas .equals() meant for content comparison.
```java
class Main{
    public static void main(String[] args) {
        Integer i1 = new Integer(10);
        Integer i2= new Integer(10);
        System.out.println(i1==i2);  
        System.out.println(i1.equals(i2));
    }
    /*
    false
    true
    */
}
```
## IdentityHashMap
* It is exactly same as HashMap include Methods and Constructors except the following difference.
    * In the case of HashMap, JVM will use equals() to identify duplicate Keys, which is meant for content comparison.
    * But, in the case IdentityhashMap JVM will use == to identify duplicate Keys, which is meant for reference comparison(address comparison).
```java
import java.util.*;
class Main{
    public static void main(String[] args) {
        HashMap m = new HashMap();
        Integer i1 = new Integer(10);
        Integer i2= new Integer(10);
        m.put(i1, "Rudra");
        m.put(i2, "Vasudev");
        System.out.println(m);  //{10=Vasudev}
    }
}
```
* i1 and i2 are duplicate Keys because i1.equals(i2) return true.
* If we replace HashMap with IdentityHashMap then i1 and i2 are not duplicate Keys because, i1==i2 returns false.
```java
import java.util.*;
class Main{
    public static void main(String[] args) {
        IdentityHashMap m = new IdentityHashMap();
        Integer i1 = new Integer(10);
        Integer i2= new Integer(10);
        m.put(i1, "Rudra");
        m.put(i2, "Vasudev");
        System.out.println(m);  //{10=Rudra, 10=Vasudev}
    }
}
```
## WeakHashMap
* It is exactly same as HashMap except the following difference.
    * In the case of HashMap, even though Object does not have any reference, it is not eligible for Garbage Collection, if it is associated with HashMap i.e., HashMap dominates Garbage Collector.
    * But in the case of WeakHashMap, if Object does not contain any references it is eligible for Garbage Collector even though Object is associated with WeakHashMap i.e, Garbage Collector dominates WeakHashMap.
```java
import java.util.HashMap;
class WeakHashMapDemo {
    public static void main(String[] args) throws InterruptedException {
        HashMap map = new HashMap();
        Main m = new Main();
        map.put(m, "Rudra");
        System.out.println(map);
        m = null;
        System.gc();
        Thread.sleep(5000);
        System.out.println(map);
    }
    /*
    {temp=Rudra}
    {temp=Rudra}
    */
}
class Main {
    public String toString() {
        return "temp";
    }
    public void finalize() {
        System.out.println("finalize() Called");
    }
}
```
* In the above example, Temp Object is not eligible for Garbage Collector because it is associated with HashMap.
* In the above program if we replace HashMap with WeakHashMap then Temp Object is eligible for Garbage Collector.
```java
import java.util.WeakHashMap;

class WeakHashMapDemo {
    public static void main(String[] args) throws InterruptedException {
        WeakHashMap map = new WeakHashMap();
        Main m = new Main();
        map.put(m, "Rudra");
        System.out.println(map);
        m = null;
        System.gc();
        Thread.sleep(5000);
        System.out.println(map);
    }
    /*
    {temp=Rudra}
    finalize() Called
    */
}
class Main {
    public String toString() {
        return "temp";
    }
    public void finalize() {
        System.out.println("finalize() Called");
    }
}
```
## SortedMap
* It is the child interface of Map.
* If we want to represent a group of Key-Value pairs according to some sorting order of Keys then we should go for SortedMap.
* Sorting is based on the Key but not based on Value.
### Methods
* SortedMap defines the following specific methods
```java
Object firstKey();
Object lastKey();
SortedMap headMap(Object key)
SortedMap tailMap(Object key)
SortedMap subMap(Object key1, Object key2)
Comparator comparator()
```
## TreeMap
* The underlying data structure is Red-Black Tree.
* Insertion order is not preserved and it is based on some sorting order of Keys.
* Duplicate Keys are not allowed but Values can be duplicated.
* If we are depending on default natural sorting order then Keys should be homogeneous and comparable.
* Otherwise, we will get runtime exception saying ClassCastException.
* If we are defining our own sorting by Comparator then Keys need not be homogeneous and Comparable.
* We can take hetrogeneous non-comparable objects also.
* Whether we are depending on default natural sorting order or customized sorting order there are no restrictions for Values. We can take hetrogeneous non-comparable objects also.
### null Acceptance
* For non-empty TreeMap, if we are trying to insert an Entry with null Key then we will get runtime Exception saying NullPointerException.
* For empty TreeMap, as the 1st entry with null key is allowed but after inserting that Entry, if we are trying to insert any other Entry then we will get runtime Exception saying NullPointerException.
* But for Values, we can use null any number of times, there is no restriction whether it is 1.6 Version or 1.7 Version.

Note: The above null acceptance rule applicable only until 1.6 Version only. From 1.7 Version, null is not allowed for Key.
### Constructors
```java
TreeMap t = new TreeMap();
```
* For default natural sorting order.
```java
TreeMap t = new TreeMap(Comparator c);
```
* For customized sorting order.
```java
TreeMap t = new TreeMap(Map m);
```
```java
TreeMap t = new TreeMap(SortedMap m);
```
* Inter conversion between Map objects.
```java
//Demo Program For Default Natural Sorting Order
import java.util.*;
class Main {
    public static void main(String[] args) {
        TreeMap m = new TreeMap();
        m.put(100, "ZZZ");
        m.put(103, "YYY");
        m.put(101, "XXX");
        m.put(104, 106);
        m.put(107, null);
        // {100=ZZZ, 101=XXX, 103=YYY, 104=106, 107=null}
        m.put("FFF", "XXX");
        // Exception in thread "main" java.lang.ClassCastException: class java.lang.Integer cannot be cast to class java.lang.String
        m.put(null, "XXX");
        //Exception in thread "main" java.lang.NullPointerException
        System.out.println(m);
    }
}
```
```java
//Demo Program For Customized Sorting
import java.util.Comparator;
import java.util.TreeMap;
class Main {
    public static void main(String[] args) {
        TreeMap t = new TreeMap(new MyComparator());
        t.put("XXX", 10);
        t.put("AAA", 20);
        t.put("ZZZ", 30);
        t.put("LLL", 40);
        System.out.println(t);  //{ZZZ=30, XXX=10, LLL=40, AAA=20}
    }
}
class MyComparator implements Comparator{
    public int compare(Object obj1, Object obj2){
        String s1= obj1.toString();
        String s2 = obj2.toString();
        return s2.compareTo(s1);
    }
}
```
## Hashtable
* The underlying data structure for Hashtable is Hashtable.
* Insertion order is not preserved and it is based on hashCode of Keys.
* Duplicate Keys are not allowed and Values can be duplicated.
* Hetrogeneous objects are allowed for both Keys and Values.
* null is not allowed for both Key and Value. Otherwise we will get runtime exception saying NullPointerException.
* It implements Serializable and Cloneable interface but not RandomAccess.
* Every method present in Hashtable is Synchronized and hence Hashtable Object is Thread safe.
* Hashtable is the best choice if our frequent operation is search operation.
### Constructors
```java
Hashtable h = new Hashtable();
```
* Creates an empty Hashtable Object with default initial capacity 11 and default Fill Ratio 0.75.
```java
Hashtable h = new Hashtable(int initialcapacity);
```
```java
Hashtable h = new Hashtable(int initialcapacity, float fillRatio);
```
```java
Hashtable h = new Hashtable(Map m);
```
```java
import java.util.*;
class HashtableDemo {
    public static void main(String[] args) {
        Hashtable h = new Hashtable();
        h.put(new Main(5), "A");
        h.put(new Main(2), "B");
        h.put(new Main(6), "C");
        h.put(new Main(15), "D");   // 15%11=4
        h.put(new Main(23), "E");   // 23%11=1
        h.put(new Main(16), "F");   // 16%11=5
        h.put("Durga", null);
        System.out.println(h);
    }
}
class Main{
    int i;
    Main(int i){
        this.i = i;
    }
    public int hashCode(){
        return i;
    }
    public String toString(){
        return i+"";
    }
    /*
    {6=C, 16=F, 5=A, 15=D, 2=B, 23=E}
    Exception in thread "main" java.lang.NullPointerException
    */
}
```
![alt text](image-12.png)

* If we change hashCode method of Temp class as
```java
public in thashCode(){
    return i%9;
}
// {16=F, 15=D, 6=C, 23=E, 5=A, 2=B}
```
![alt text](image-13.png)
* If we configure initial capacity as 25 i.e.,
```java
Hashtable h = new Hashtable(25);
//{23=E, 16=F, 15=D, 6=C, 5=A, 2=B}
```
![alt text](image-14.png)

## Properties
* In our program if anything which changes frquently(like Username, Password, MailID, Mobile Number, etc) are not recommended to hard-code in java program.
* Because if there is any change to reflect that change recompilation, rebuild, redeploy application are required.
* Even sometimes server restart also required which creates big business impact to the client.
* We can overcome this problem by using properties file.
* Such type of variable things we have to configure in the properties file.
* From that properties file we have to read into java program and we can use those properties.
* The main advantage of this approach is if there is a change in properties file to reflect that change just redeployment is enough which won't create any business impact to the client.
* We can use java properties Object to hold properties which are coming from properties file.
* In normal Map(like HashMap, TreeMap), Key and Value can be any type.
* But in the case of Properties, Key and Value should be String type.
### Constructor
```java
Properties p = new Properties();
```
### Methods
```java
public String getProperty(String pname);
```
* To get the Value associated with specified Property.
* If the specified property not available then this method returns null.
```java
public String setProperty(String pname, String pvalue);
```
* To Set a new Property.
* If the specified property already available then old value will be replaced with new value and returns old value.
```java
public Enumeration propertyNames();
```
* It returns all Property names.
```java
public void load(InputStream is);
```
* To load properties from Properties file into java Properties Object.
```java
public void store(OutputStreamos, String comment);
```
* To store properties from java properties Object into Properties file.
![alt text](image-15.png)

```java
//Main.java
import java.util.Properties;
import java.io.*;
class Main {
    public static void main(String[] args) throws Exception {
        Properties p = new Properties();
        FileInputStream fis = new FileInputStream("abc.properties");
        p.load(fis);
        System.out.println(p);
        String s = p.getProperty("Rudra");
        System.out.println(s);
        p.setProperty("VYR", "91779");
        FileOutputStream fos = new FileOutputStream("abc.properties");
        p.store(fos, "Updated by VasudevRudra");
    }
}
```
```Properties
#Before Running the Code
UserName: Scott
Password: Tiger
Rudra = 9999;
```
```Properties
#After Running the code
#Updated by VasudevRudra
#Fri Apr 10 22:43:13 IST 2026
Password=Tiger
Rudra=9999;
UserName=Scott
VYR=91779
```
```java
// Pseudo Code
import java.util.*;
import java.io.*;
import java.sql.Connection;
import java.sql.DriverManager;
class Main {
    public static void main(String[] args) throws Exception {
        Properties p = new Properties();
        FileInputStream fis = new FileInputStream("db.properties");
        p.load(fis);
        String url = p.getProperty("url");
        String user = p.getProperty("user");
        String pwd = p.getProperty("pwd");
        Connection con = DriverManager.getConnection(url, user, pwd);
        // Few Lines of Code
    }
}
```

# 1.5 Version Enhancements (Queue Interface)
* It is the child interface of Collection.
![alt text](image-16.png)
* If we want to represent a group of individual objects prior to processing then we should go for Queue.
* For example, before sending SMS message all mobile numbers we have to store in some data structure.
* In which order we added mobile numbers, in the same order only message should be delivered.
* For this FIFO requirement Queue is the best choice.
* Usually Queue follows FIFO order but based on our requirement we can implement our own priority order also(PriorityQueue).
* From 1.5 Version onwards LinkedList class also implements Queue interface.
* LinkedList based implementation of Queue always follows FIFO.
## Methods
```java
boolean offer(Object o);
```
* To add an Object into the Queue.
```java
Object poll();
```
* To remove and return Head Element of the Queue.
* If Queue is empty then this method returns null.
```java
Object remove();
```
* To remove and return Head Element of the Queue.
* If Queue is empty then this method raise RE: NoSuchElementException.
```java
Object peek();
```
* To return head element of the Queue.
* If Queue is empty then this method returns null.
```java
Object element();
```
* To return Head Element of the Queue.
* If Queue is empty then this method raises RE: NoSuchElementException
## PriorityQueue
* If we want to represent a group of individual objects prior to processing according to some priority then we should go for PriorityQueue.
* The priority can be either default natural sorting order or customized sorting order defined by Comaparator.
* Insertion order is not preserved and it is based on some priority.
* Duplicate objects are not allowed.
* If we are depending on default natural sorting order, compulsory the objects should be homogeneous and comparable.
* Otherwise we will get runtime exception saying ClassCastException.
* If we are defining our own sorting by Comparator then objects need not be homogeneous and comparable.
* null is not allowed even as the 1st element also.
### Constructors:
```java
PriorityQueue q = new PriorityQueue();
```
* Creates an empty PriorityQueue with default initial capacity 11 and all objects will be inserted according to default natural sorting order.
```java
PriorityQueue q = new PriorityQueue(int initialcapacity);
```
```java
PriorityQueue q = new PriorityQueue(int initialcapacity, Comparator c);
```
```java
PriorityQueue q = new PriorityQueue(SortedSet s);
```
```java
PriorityQueue q = new PriorityQueue(Collection c);
```
```java
import java.util.PriorityQueue;
class Main {
    public static void main(String[] args) {
        PriorityQueue q = new PriorityQueue();
        System.out.println(q.peek()); // null
        // System.out.println(q.element());    //Exception in thread "main" java.util.NoSuchElementException
        for (int i = 0; i <= 10; i++) {
            q.offer(i);
        }
        System.out.println(q); // [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
        System.out.println(q.poll()); // 0
        System.out.println(q); // [1, 3, 2, 7, 4, 5, 6, 10, 8, 9]
    }
}
```
Note: Some platforms won't provide proper support for Thread priorities and PriorityQueues.
```java
import java.util.Comparator;
import java.util.PriorityQueue;
class PriorityQueueDemo {
    public static void main(String[] args) {
        PriorityQueue q = new PriorityQueue(15, new MyComparator());
        q.offer("A");
        q.offer("Z");
        q.offer("L");
        q.offer("B");
        System.out.println(q); // [Z, B, L, A]
    }
}
class MyComparator implements Comparator {
    public int compare(Object obj1, Object obj2) {
        String s1 = (String) obj1;
        String s2 = obj2.toString();
        return s2.compareTo(s1);
    }
}
```

# 1.6 Version Enhancements in Collection Framework
* As the part of 1.6 Version, the following 2 concepts introduced in Collection Framework.
    * NavigableSet(I)
    * NavigableMap(I)
## NavigableSet
* It is the child interface of SortedSet and it defines several methods for Navigation purposes.
![alt text](image-17.png)
### Methods
```java
floor(e);
```
* It returns highest element which is <=e.
```java
lower(e);
```
* It returns highest element which is <e.
```java
ceiling(e);
```
* It returns lowest element which is >=e.
```java
higher(e);
```
* It returns lowest element which is >e.
```java
pollFirst();
```
* Remove and return 1st element.
```java
pollLast();
```
* Remove and return last element.
```java
descendingSet();
```
* It returns NavigableSet in reverse order.
```java
import java.util.TreeSet;
class Main {
    public static void main(String[] args) {
        TreeSet<Integer> t = new TreeSet<Integer>();
        t.add(1000);
        t.add(2000);
        t.add(3000);
        t.add(4000);
        t.add(5000);
        System.out.println(t);
        System.out.println(t.ceiling(2000));
        System.out.println(t.higher(2000));
        System.out.println(t.floor(3000));
        System.out.println(t.lower(3000));
        System.out.println(t.pollFirst());
        System.out.println(t.pollLast());
        System.out.println(t.descendingSet());
        System.out.println(t);
    }
    /*
    [1000, 2000, 3000, 4000, 5000]
    2000
    3000
    3000
    2000
    1000
    5000
    [4000, 3000, 2000]
    [2000, 3000, 4000]
    */
}
```
## NavigableMap
* NavigableMap is the child interface of SortedMap.
* It defines several methods for navigation purposes.
![alt text](<Screenshot 2026-04-07 172557.png>)
* NavigableMap defines the following methods.
```java
floor(e)
```
* It returns highest element which is <= e
```java
lower(e)
```
* It returns highest element which is < e
```java
ceiling(e)
```
* It returns lowest element which is >= e
```java
higher(e)
```
* It returns lowest element which is > e
```java
pollFirst()
```
* Iemove and return first element
```java
pollLast()
```
* Iemove and return last element
```java
descendingSet()
```
* It returns NavigableSet in reverse order
```java
import java.util.TreeMap;
class Main {
    public static void main(String[] args) {
        TreeMap<String, String> t = new TreeMap<String, String>();
        t.put("b", "Banana");
        t.put("c", "Cat");
        t.put("a", "Apple");
        t.put("d", "Dog");
        t.put("g", "Gun");
        System.out.println(t);
        System.out.println(t.ceilingKey("c"));
        System.out.println(t.higherKey("e"));
        System.out.println(t.floorKey("e"));
        System.out.println(t.lowerKey("e"));
        System.out.println(t.pollFirstEntry());
        System.out.println(t.pollLastEntry());
        System.out.println(t.descendingMap());
        System.out.println(t);
    }
    /*
    {a=Apple, b=Banana, c=Cat, d=Dog, g=Gun}
    c
    g
    d
    d
    a=Apple
    g=Gun
    {d=Dog, c=Cat, b=Banana}
    {b=Banana, c=Cat, d=Dog}
    */
}
```
# Utility Classes
* Collections class defines several utility methods for Collection Objects like sorting, searching, reversing, etc.
## Sorting Elements of List
* Collections class defines the following 2 sort methods.
```java
public static void sort(List l);
```
* To sort based on default natural sorting order.
* In this case, List should compulsory contain Homogeneous and Comparable Objects.
* Otherwise, we will get Runtime exception saying ClassCastException.
* List should not contain null. Otherwise, we will get NullPointerException.
```java
public static void sort(List l, Comparator c);
```
* To sort based on customized sorting order.
```java
//Demo Program For Sorting Elements of List According to Default Natural Sorting Order
import java.util.ArrayList;
import java.util.Collections;
class Main {
    public static void main(String args[]) {
        ArrayList al = new ArrayList();
        al.add("Z");
        al.add("A");
        al.add("K");
        al.add("N");
        al.add(new Integer(10));
        //Exception in thread "main" java.lang.ClassCastException: class java.lang.String cannot be cast to class java.lang.Integer
        al.add(null);
        //Exception in thread "main" java.lang.NullPointerException: Cannot read field "value" because "anotherString" is null
        System.out.println("Before Sorting:" + al);
        Collections.sort(al);
        System.out.println("After Sorting:" + al);
    }
    /*
    Before Sorting:[Z, A, K, N]
    After Sorting:[A, K, N, Z]
    */
}
```
```java
//Demo Program to Sort Elements of List According to Customized Sorting
import java.util.ArrayList;
import java.util.Collections;
import java.util.Comparator;
class Main {
    public static void main(String args[]) {
        ArrayList al = new ArrayList();
        al.add("Z");
        al.add("A");
        al.add("K");
        al.add("N");
        System.out.println("Before Sorting:" + al);
        Collections.sort(al, new MyComparator());
        System.out.println("After Sorting:" + al);
    }
    /*
    Before Sorting:[Z, A, K, N]
    After Sorting:[Z, N, K, A]
    */
}
class MyComparator implements Comparator {
    public int compare(Object obj1, Object obj2) {
        String s1 = (String) obj1;
        String s2 = obj2.toString();
        return s2.compareTo(s1);
    }
}
```
## Searching Elements of List
* Collections class defines the following Binary Search methods.
```java
public static int binarySearch(List l, Object target);
```
* If the List is sorted according to default natural sorting order then we have to use this method.
```java
public static int binarySearch(List l, Object target, Comparator c);
```
* We have to use this method if the List is sorted according to customized sorting order.
### Conclusions
* The above search methods internally will use Binary Search algorithm.
* Successful search returns index and unsuccessful search returns insertion point.
* Insertion point is the location where we can place target element in sorted List.
* Before calling Binary Search method, compulsory List should be sorted. Otherwise, we will get unpredictable results.
* If the List is sorted according to Comparator then at the time of search operation also, we have to pass the same Comparator Object.
* Otherwise, we will get unpredictable results.
```java
// To Search Elements of List According to Natural Sorting Order
import java.util.ArrayList;
import java.util.Collections;
class Main {
    public static void main(String[] args) {
        ArrayList al = new ArrayList();
        al.add("Z");
        al.add("A");
        al.add("M");
        al.add("K");
        al.add("a");
        System.out.println(al); // [Z, A, M, K, a]
        Collections.sort(al);
        System.out.println(al); // [A, K, M, Z, a]
        System.out.println(Collections.binarySearch(al, "Z"));
        System.out.println(Collections.binarySearch(al, "J"));
    }
    /*
    [Z, A, M, K, a]
    [A, K, M, Z, a]
    3
    -2
    */
}
```
![alt text](image-18.png)

```java
// To Search Elements of List According to Customized Sorting Order
import java.util.ArrayList;
import java.util.Collections;
import java.util.Comparator;
class Main {
    public static void main(String[] args) {
        ArrayList al = new ArrayList();
        al.add(15);
        al.add(0);
        al.add(20);
        al.add(10);
        al.add(5);
        System.out.println(al);
        Collections.sort(al, new MyComparator());
        System.out.println(al);
        System.out.println(Collections.binarySearch(al, 10, new MyComparator()));
        System.out.println(Collections.binarySearch(al, 13, new MyComparator()));
        System.out.println(Collections.binarySearch(al, 17)); // -6
    }
    /*
    [15, 0, 20, 10, 5]
    [20, 15, 10, 5, 0]
    2
    -3
    -6
    */
}
class MyComparator implements Comparator {
    public int compare(Object obj1, Object obj2) {
        Integer I1 = (Integer) obj1;
        Integer I2 = (Integer) obj2;
        return I2.compareTo(I1);
    }
}
```
![alt text](image-19.png)

Note: For the List of n Elements in the case of Binary Search method
1. Successful Result Range: 0 To n-1
2. Unsuccessful Result Range: -(n+1) To -1
3. Total Result Range: -(n+1) To n-1


Ex: For the List of 3 Elements
1. Range of Successful Search: 0 To 2
2. Range of Unsuccessful Search: -4 To -1
3. Total Result Range: -4 To 2

![alt text](<Screenshot 2026-04-11 123959.png>)

## Reversing Elements Of List
* Collections class defines the following reverse() to reverse elements of List.
```java
public static void reverse(List l);
```
```java
// To Reverse Elements of List
import java.util.ArrayList;
import java.util.Collections;
class Main {
    public static void main(String[] args) {
        ArrayList al = new ArrayList();
        al.add(15);
        al.add(0);
        al.add(20);
        al.add(10);
        al.add(5);
        System.out.println(al);
        Collections.reverse(al);
        System.out.println(al);
    }
    /*
    [15, 0, 20, 10, 5]
    [5, 10, 20, 0, 15]
    */
}
```
## reverse() Vs reverseOrder()
* We can use reverse() to reverse order of elements of List.
* We can use reverseOrder() to get reversed Comparator.
```java
Comparator c1 = Collecctions.reverseOrder(Comparator c);
//if 'c' is in Ascending Order then 'c1' will be Descending Order.
```

## Arrays
* Arrays class is an Utility class to define several utility methods for Array Objects.
### Sorting Elements of Array
* Arrays class defines the following sort() methods to sort elements of primitive and Object type arrays.
```java
public static void sort(primitive[] p);
```
* To sort according to natural sorting order.
```java
public static void sort(Object[] o);
```
* To sort according to natural sorting order.
```java
public static void sort(Object[] o, Comparator c);
```
* To sort according to customized sorting order.
```java
import java.util.Arrays;
import java.util.Comparator;

class ArraysSortDemo {
    public static void main(String args[]) {
        int[] a = { 10, 5, 20, 11, 6 };
        System.out.print("Primitive Array Before Sorting: ");
        for (int a1 : a) {
            System.out.print(a1+" ");
        }
        System.out.print("\n");
        Arrays.sort(a);
        System.out.print("Primitive Array After Sorting: ");
        for (int a1 : a) {
            System.out.print(a1+" ");
        }
        System.out.print("\n");
        String[] s = { "A", "Z", "B" };
        System.out.print("Object Array Before Sorting: ");
        for (String s1 : s) {
            System.out.print(s1+" ");
        }
        System.out.print("\n");
        Arrays.sort(s);
        System.out.print("Object Array After Sorting: ");
        for (String s1 : s) {
            System.out.print(s1+" ");
        }
        System.out.print("\n");
        Arrays.sort(s, new MyComparator());
        System.out.print("Object Array After Sorting By Comparator: ");
        for (String s1 : s) {
            System.out.print(s1+" ");
        }
    }
    /*
    Primitive Array Before Sorting: 10 5 20 11 6 
    Primitive Array After Sorting: 5 6 10 11 20 
    Object Array Before Sorting: A Z B 
    Object Array After Sorting: A B Z 
    Object Array After Sorting By Comparator: Z B A 
    */
}
class MyComparator implements Comparator {
    public int compare(Object o1, Object o2) {
        String s1 = o1.toString();
        String s2 = o2.toString();
        return s2.compareTo(s1);
    }
}
```
* We can sort primitive[] only based on default natural sorting order whereas we can sort Object[] either based on default or customized sorting order.
### Searching Elements of Array
* Arrays class defines the following binarySearch().
```java
public static int binarySearch(primitive[] p, primitive target);
```
```java
public static int binarySearch(Object[] a, Object target);
```
```java
public static int binarySearch(Object[] a, Object target, Comparator c);
```
Note: All rules of Arrays class binarySearch() are exactly same as Collections class binarySearch().
```java
import java.util.*;
import static java.util.Arrays.*;
class ArraysSearchDemo {
    public static void main(String args[]) {
        int[] a = { 10, 5, 20, 11, 6 };
        Arrays.sort(a); // Sort By Natural Order
        System.out.println(Arrays.binarySearch(a, 6)); // 1
        System.out.println(Arrays.binarySearch(a, 14)); // -5
        String[] s = { "A", "Z", "B" };
        Arrays.sort(s);
        System.out.println(binarySearch(s,"Z")); // 2
        System.out.println(binarySearch(s,"S")); // -3
        Arrays.sort(s, new MyComparator());
        System.out.println(binarySearch(s, "Z", new MyComparator())); // 0
        System.out.println(binarySearch(s, "S", new MyComparator())); // -2
        System.out.println(binarySearch(s, "N")); // -4
    }
}
class MyComparator implements Comparator {
    public int compare(Object obj1, Object obj2) {
        String s1 = obj1.toString();
        String s2 = obj2.toString();
        return s2.compareTo(s1);
    }
}
```
## Conversion of Array to List
```java
public static List asList(Object[] a);
```
* Strictly speaking, this method won't create an independent List Object.
* For the existing Array, we are getting List View.
```java
String[] s = {"A","Z","B"};
List l = Arrays.asList(s);
```
![alt text](image-20.png)

* By using Array reference, if we perform any change automatically that change will be reflected to the List.
* Similarly by using List reference, if we perform any change automatically that change will be reflected to the Array.
* By using List reference, we can not perform any operation which varies the size. Otherwise we will get runtime exception saying UnsupportedOperationException.
```java
l.add("M"); //RE: UnsuportedOperationException
l.remove(1);    //RE: UnsuportedOperationException
l.set(1,"N");   //Valid
```
* By using List reference, we are not allowed to replace with Hetrogeneous objects. Otherwise, we will get runtime exception saying ArrayStoreException.
```java
l.set(1,new Integer(10)); //ArrayStoreException
```
```java
import java.util.Arrays;
import java.util.List;
class Main {
    public static void main(String[] args) {
        String[] s = { "A", "Z", "B" };
        List l = Arrays.asList(s);
        System.out.println(l);
        s[0] = "K";
        System.out.println(l);
        l.set(1, "L");
        for (String s1 : s)
            System.out.println(s1);
        l.add("Rudra"); //Exception in thread "main" java.lang.UnsupportedOperationException
        l.remove(2);    //Exception in thread "main" java.lang.UnsupportedOperationException
        l.set(1, new Integer(10));  //Exception in thread "main" java.lang.ArrayStoreException: java.lang.Integer
    }
    /*
    [A, Z, B]
    [K, Z, B]
    K
    L
    B
    */
}
```