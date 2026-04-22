# OOPS
1. data hiding
2. abstraction
3. encapsulation
4. Tightly encapsulated class
5. IS-A Relationship
6. Has-A Relationship
7. Method Signature
8. Overloading
9. Overriding
10. static control flow
11. Instance control flow
12. constructors
13. Coupling
14. Cohesion
15. Type-casting

# Data Hiding
* Outside person can not access our internal directly or our internal data should not go out directly, this OOP feature is nothing but Data Hiding.
* After validation or authentication, outside person can access our internal data.
Ex1: After providing proper username and password, you can able to access our gmail Inbox information.
EX2: Even though we are valid customer of the bank, we can able to access our account information, and we can't access other's account information.
* By declaring data members(variables) Has private we can achieve data hiding.
```java
public class Account{
    private double balance;
    ...
    public Account(double balance){
        //validation
        return balance;
    }
}
```
* The main advantage of data hiding is security.
Note: It is highly recommended to declare data member(variable) as private.
# abstraction
* Hiding internal implementation and just highlight the set of services what we are offering, is the concept of Abstraction.
Ex: Through bank ATM GUI screen, bank people are highlighting the set of services what they are offering without highlighting internal implementation.
* The main Advantage of Abstraction are:
    1. We can achieve security because we are not highlighting our internal implementation.
    2. Without effecting outside person we can able to perform any type of changes in our internal system and hence enhancement will become easy.


# encapsulation
# Tightly encapsulated class
# IS-A Relationship
# Has-A Relationship
# Method Signature
# Overloading
# Overriding
# static control flow
# Instance control flow
# constructors
# Coupling
# Cohesion
# Type-casting
