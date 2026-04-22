## Purpose of new and Constructor
* The main objective of new operator is to create an object.
* The main purpose of constructor is to initialize object.
* First object will be created by using new operator and then initialization will be performed by constructor.
```java
class Student {
    String name;
    int rollno;
    Student(String name, int rollno) {  //constructor - to perform initialization
        this.name = name;
        this.rollno = rollno;
    }
}
class Main {
    public static void main(String[] args) {
        Student s1 = new Student("Rudra", 521);
    }
    /*
    After new which is responsible to create object
    Student(name:null, rollno:0);
    After constructor which is responsible to initialize object
    Student(name:"Rudra",rollno:521);
     */
}
```
* Whenever we are creating child class object automatically parent constructor will be executed to perform initialization for the instance variables which are inheriting from parent.
```java
class Person {
    String name;
    int age;
    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }
}
class Student extends Person {
    int rollno;
    int marks;
    public Student(String name, int age, int rollno, int marks) {
        super(name, age);
        this.rollno = rollno;
        this.marks = marks;
    }
}
class  Main {
    public static void main(String[] args) {
        Student s = new Student("Rudra",24, 521, 96);
    }
    /*
    Student(name: "Rudra", age: 24, rollno: 521, marks: 96)
    Rudra, 24 - Initialization performed by parent constructor
    521, 96 - Initialization performed by child constructor
    */
}
```
* In the above program, both parent and child constructors executed for child object initialization only.
* Whenever we are creating child class object, parent constructor will be executed but parent object won't be created.
```java
class Parent{
    Parent(){
        System.out.println(this.hashCode());    //112810359
    }
}
class Child extends Parent{
    Child(){
        System.out.println(this.hashCode());    //112810359
    }
}
class Main{
    public static void main(String[] args){
        Child child = new Child();
        System.out.println(child.hashCode());   //112810359
    }
}
```
* In the above example, we just created only child class object but both parent and child constructors executed for that child class object.
* The main objective of abstract class constructor is to perform initialization for the instance variables which are inheriting from abstract class to the child class. Whenever we are creating child class object, automatically abstract class constructor will be executed to perform initialization for the instance variables which are inheriting from abstract class (code reusability).

Approach1: Without having constructor in abstract class
```java
abstract class Person {
    String name;
    int age;
    //100 Properties
}
class Student extends Person {
    int rollno;
    Student(String name, int age/*, ...100 properties+*/, int rollno) {
        this.name = name;
        this.age = age;
        //100 lines of code
        this.rollno = rollno;
    }
}
class Teacher extends Person {
    String Subject;
    Teacher(String name, int age/*, ...100 properties+*/, String Subject) {
        this.name = name;
        this.age = age;
        //100 lines of code
        this.Subject = Subject;
    }
}
class Main {
    public static void main(String[] args) {
        Student s1 = new Student("Vasudev", 24, 21/*101 properties*/);
        Teacher t = new Teacher("Rudra", 32, "OS"/*101 properties*/);

    }
}
//More code and Code Redundancy Problems
```
Approach2: With constrctor inside abstract class.
```java
abstract class Person {
    String name;
    int age;
    //100 Properties
    Person(String name, int age/*100 properties*/) {
        this.name = name;
        this.age = age;
        //100 lines of code
    }// This constructor will work for every child object intitialization
}
class Student extends Person {
    int rollno;
    Student(String name, int age/*, ...100 properties+*/, int rollno) {
        super(name, age/*100 properties*/);
        this.rollno = rollno;
    }
}
class Teacher extends Person {
    String Subject;
    Teacher(String name, int age/*, ...100 properties+*/, String Subject) {
        super(name, age/*100 properties*/);
        this.Subject = Subject;
    }
}
class Main {
    public static void main(String[] args) {
        Student s1 = new Student("Vasudev", 24, 21/*101 properties*/);
        Teacher t = new Teacher("Rudra", 32, "OS"/*101 properties*/);
    }
}
//Less code and Code Reusability
```
Q. Anyway we can't create objects for abstract class and interface. But, abstract class can contain constructor but interface does not contain constructor. What is the reason?
* The main purpose of constructor is to perform initialization for the instance variables.
* Abstract class can contain instance variables which are required for child object. To perform initialization of those instance variables, constructor is required for abstract class.
* But, every variable present inside interface is always public static final whether we are declaring or not and there is no chance of existing instance variable in an interface. Hence, constructor concept is not required for interface.

Q. Inside interface Every method is always abstract and we can take only abstract methods in abstract class also. Then what is the difference between interface and abstract class i.e., is it possible to replace interface with abstract class?
* We can replace interface with abstract class but it is not a good programming practice. This is something like recruiting IAS officer for sweeping activity.
* If everything is abstract then it is highly recommended to go for interface but not for abstract class.

Approach1:
```java
abstract class X {
    
}
class Main extends X {
    ...
}
```
* While extending abstract class, it is not possible to extend any other class and hence, we are missing inheritance benefit. 
* In this case, object creation is costly.
```java
Test t = new Test();
//2mins
```

Approach2:
```java
interface X {

}
class Main implements X {
    ...
}
```
* While implementing interace, we can extend some other class and hence, we won't miss any inheritance benfit.
* In this case, object creation is not costly.
```java
Test t = new Test();
//2secs
```

Q. Which of the following are Valid?
1. The Purpose of Constructor is to Create an Object.❌
2. The Purpose of Constructor is to Initialize an Object but Not to Create Object.✔
3. Once Constructor completes then Only Object Creation completes.❌
4. First Object will be Created and then Constructor will be executed.✔
5. The Purpose of new Key Word is to Create Object and the Purpose of Constructor is to Initialize that Object.✔
6. We can’t Create Object for Abstract Class Directly but Indirectly we can Create.❌
7. Whenever we are creating Child Class Object Automatically Parent Class Object will be created Internally.❌
8. Whenever we are creating Child Class Object Automatically Abstract Class Constructor will be executed.✔
9. Whenever we are creating Child Class Object Automatically Parent Object will be Created.❌
10. Whenever we are creating Child Class Object Automatically Parent Constructor will be executed but Parent Object won’t be Created.✔
11. Either Directly or indirectly we can’t Create Object for Abstract Class and Hence Constructor Concept is Not Applicable for Abstract Class.❌
12. Interface can contain Constructor.❌