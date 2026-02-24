Object-Oriented Programming (OOP) Concepts in Java
Inheritance, Polymorphism, and Encapsulation

1. Inheritance
📌 Concept
Inheritance allows a class to acquire the properties and behaviors of another class. It represents an “IS-A” relationship.
A Student IS A Person A Car IS A Vehicle
🧠 Real-Life Analogy
Think of a family:
* A child inherits last name, physical traits, and habits from parents
* But the child can also have unique traits
➡️ Similarly, a child class inherits fields and methods from a parent class, and can add its own features.

✅ Why Inheritance is Important
* Avoids code duplication
* Improves reusability
* Makes programs organized and hierarchical
* Easy to extend existing code

🧪 Java Example 1: Basic Inheritance
class Vehicle {
    int speed;

    void move() {
        System.out.println("Vehicle is moving");
    }
}

class Car extends Vehicle {
    int fuel;

    void honk() {
        System.out.println("Car is honking");
    }
}

public class Main {
    public static void main(String[] args) {
        Car car = new Car();
        car.speed = 60;
        car.fuel = 10;

        car.move();  // inherited
        car.honk();  // own method
    }
}
🔍 Explanation
* Car inherits speed and move() from Vehicle
* Car adds its own property fuel and method honk()

🧪 Java Example 2: Multilevel Inheritance
class Person {
    void breathe() {
        System.out.println("Breathing...");
    }
}

class Employee extends Person {
    void work() {
        System.out.println("Working...");
    }
}

class Manager extends Employee {
    void manage() {
        System.out.println("Managing team...");
    }
}
➡️ Java supports single and multilevel inheritance, but not multiple inheritance of classes (to avoid confusion).


When Is The Best Case To Use Inheritance?

When You Have a Clear “IS-A” Relationship
📌 Best Used When:
* Multiple classes share common attributes and behavior
* You want to avoid repeating code
* There is a natural hierarchy

✅ Use Case: University Management System
Scenario
A university system handles different types of people:
* Students
* Teachers
* Staff
All of them:
* Have a name
* Have an ID
* Can log in

Why Inheritance Fits Here
➡️ A Student IS A Person ➡️ A Teacher IS A Person

Java Example
class Person {
    protected String name;
    protected String id;

    void login() {
        System.out.println(name + " logged in");
    }
}

class Student extends Person {
    void enrollSubject() {
        System.out.println(name + " enrolled in a subject");
    }
}

class Teacher extends Person {
    void gradeStudent() {
        System.out.println(name + " graded a student");
    }
}
🚀 Benefit
* login() is written once
* Easy to add future roles (e.g., Admin extends Person)


——————————————————————————————————————

2. Polymorphism
📌 Concept
Polymorphism means “many forms.” The same method name can behave differently depending on the object.

🧠 Real-Life Analogy
📺 Remote Control Analogy
* One button: Power
* TV → turns ON
* Radio → turns ON
* Aircon → turns ON
➡️ Same action, different behavior.

✅ Why Polymorphism is Important
* Makes code flexible
* Easier to extend
* Supports dynamic behavior
* Essential for real-world modeling

Types of Polymorphism in Java

A. Method Overriding (Runtime Polymorphism)
📌 Occurs when:
* A child class provides its own version of a parent’s method
* Method name and parameters must be the same

🧪 Java Example
class Shape {
    void draw() {
        System.out.println("Drawing a shape");
    }
}

class Circle extends Shape {
    @Override
    void draw() {
        System.out.println("Drawing a circle");
    }
}

class Rectangle extends Shape {
    @Override
    void draw() {
        System.out.println("Drawing a rectangle");
    }
}

public class Main {
    public static void main(String[] args) {
        Shape s;

        s = new Circle();
        s.draw();

        s = new Rectangle();
        s.draw();
    }
}
🧠 Key Idea
➡️ The method executed depends on the object type, not the reference type.

B. Method Overloading (Compile-Time Polymorphism)
📌 Occurs when:
* Methods have the same name
* But different parameters

🧪 Java Example
class Printer {
    void print(String text) {
        System.out.println(text);
    }

    void print(int number) {
        System.out.println(number);
    }

    void print(String text, int copies) {
        for (int i = 0; i < copies; i++) {
            System.out.println(text);
        }
    }
}
➡️ Compiler decides which method to call based on parameters.

🧠 Real-Life Analogy
📞 Calling someone
* Call using name
* Call using number
* Call using video call
➡️ Same action (call), different inputs.


When Is The Best Case To Use Polymorphism?

When One Action Has Many Behaviors
📌 Best Used When:
* Different objects respond differently to the same action
* You want flexible, scalable code
* You want to follow Open–Closed Principle (open for extension, closed for modification)

✅ Use Case: Online Payment System
Scenario
An e-commerce system supports:
* Credit Card
* GCash
* PayPal
User clicks “Pay Now”, but processing is different.

Why Polymorphism Fits Here
➡️ Same method: pay() ➡️ Different implementations

Java Example
abstract class Payment {
    abstract void pay(double amount);
}

class CreditCard extends Payment {
    void pay(double amount) {
        System.out.println("Paid ₱" + amount + " using Credit Card");
    }
}

class GCash extends Payment {
    void pay(double amount) {
        System.out.println("Paid ₱" + amount + " using GCash");
    }
}

class PayPal extends Payment {
    void pay(double amount) {
        System.out.println("Paid ₱" + amount + " using PayPal");
    }
}

public class Main {
    public static void main(String[] args) {
        Payment payment;

        payment = new GCash();
        payment.pay(1500);

        payment = new CreditCard();
        payment.pay(2000);
    }
}

🚀 Benefit
* No if-else or switch
* Easy to add new payment methods
* Clean, professional design

🧠 Real-World Parallel
💳 Same “Pay” button, different payment behavior


——————————————————————————————————————

3. Encapsulation
📌 Concept
Encapsulation is the practice of:
* Hiding data
* Allowing access only through controlled methods

🧠 Real-Life Analogy
🏧 ATM Machine
* You cannot access the cash directly
* You must use:
    * PIN
    * Withdraw / Balance Inquiry buttons
➡️ Data is protected and controlled.

✅ Why Encapsulation is Important
* Protects data from misuse
* Improves security
* Makes code easier to maintain
* Allows validation of data

🧪 Java Example
class Student {
    private String name;
    private int age;

    public void setName(String name) {
        this.name = name;
    }

    public void setAge(int age) {
        if (age > 0) {
            this.age = age;
        }
    }

    public String getName() {
        return name;
    }

    public int getAge() {
        return age;
    }
}

public class Main {
    public static void main(String[] args) {
        Student s = new Student();
        s.setName("Maria");
        s.setAge(20);

        System.out.println(s.getName());
        System.out.println(s.getAge());
    }
}

❌ Without Encapsulation (Bad Practice)
class Student {
    public int age;
}
➡️ Anyone can set age = -100, causing data errors.


When Is The Best Case To Use Encapsulation?

When Data Must Be Protected
📌 Best Used When:
* Data should not be accessed directly
* Values need validation
* Security and data integrity matter

✅ Use Case: Bank Account System
Scenario
A bank account has:
* Balance
* Deposit
* Withdraw
Users must NOT:
* Set balance directly
* Withdraw more than available funds

Why Encapsulation Fits Here
➡️ Protects sensitive data ➡️ Enforces rules

Java Example
class BankAccount {
    private double balance;

    public void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
        }
    }

    public void withdraw(double amount) {
        if (amount <= balance) {
            balance -= amount;
        } else {
            System.out.println("Insufficient balance");
        }
    }

    public double getBalance() {
        return balance;
    }
}

🚀 Benefit
* Prevents invalid balance values
* Improves security
* Makes system reliable


🔗 How These Concepts Work Together
class User {
    protected String role;

    void accessSystem() {
        System.out.println("User accessing system");
    }
}

class Admin extends User {
    @Override
    void accessSystem() {
        System.out.println("Admin accessing system with full rights");
    }
}
✔ Inheritance → Admin inherits from User ✔ Polymorphism → overridden method ✔ Encapsulation → controlled access via access modifiers

🧠 Quick Memory Aids
Concept	Think Of
Inheritance	Family traits
Polymorphism	One button, many actions
Encapsulation	ATM / Capsule
* Inheritance is best used when classes share common behavior and form a hierarchy.
* Polymorphism is best used when the same operation behaves differently for different objects.
* Encapsulation is best used when data must be protected and accessed in a controlled manner.


——————————————————————————————————————

Difference Between a Class and an Interface in Java

1. What is a Class?
📌 Definition
A class is a blueprint for creating objects. It can contain:
* Fields (variables)
* Methods (with implementation)
* Constructors
* State + behavior

🧠 Real-Life Analogy
🏠 House Blueprint
* Specifies rooms, doors, wiring
* You can build an actual house from it
* The house has state (color, size) and behavior (open door)

🧪 Java Class Example
class Car {
    String brand;
    int speed;

    Car(String brand, int speed) {        this.brand = brand;
       this.speed = speed;

    }

    void accelerate() {
        System.out.println("Car is accelerating");
    }
}
➡️ Objects can be created from a class:
Car c1 = new Car('Toyota', 80);
Car c2 = new Car(‘Nissan’, 200);

2. What is an Interface?
📌 Definition
An interface defines a contract or set of rules that a class must follow.
It:
* Contains method declarations (no body, by default)
* Does not contain state
* Focuses on what a class CAN DO, not how

🧠 Real-Life Analogy
📄 Job Contract
* Lists responsibilities
* Does not say how you do the job
* Anyone who signs must follow it

🧪 Java Interface Example
interface Drivable {
    void drive();
}
A class implements the interface:
class Car implements Drivable {
    public void drive() {
        System.out.println("Car is driving");
    }
}
➡️ Interface cannot create objects:
// Drivable d = new Drivable(); ❌ not allowed

3. Key Differences (Side-by-Side)
Feature	Class	Interface
Purpose	Blueprint for objects	Contract / capability
Object creation	Yes	No
Methods	With implementation	Abstract by default
Variables	Instance variables	public static final constants
Constructors	Allowed	Not allowed
Multiple inheritance	❌ No	✅ Yes (via implements)
Keyword	extends	implements
4. When to Use a Class
✅ Use a Class When:
* You want to create objects
* You need to store data
* You want to reuse code via inheritance
* You control how behavior is implemented

🧪 Use Case: Student System
class Student {
    String name;
    int id;

    void study() {
        System.out.println("Student is studying");
    }
}
➡️ A Student object has state + behavior

5. When to Use an Interface
✅ Use an Interface When:
* You want to define common behavior across unrelated classes
* You need multiple inheritance
* You want loose coupling and flexibility
* You want to define capabilities, not identity

🧪 Use Case: Payment System
interface PaymentMethod {
    void pay(double amount);
}

class GCash implements PaymentMethod {
    public void pay(double amount) {
        System.out.println("Paid using GCash");
    }
}

class CreditCard implements PaymentMethod {
    public void pay(double amount) {
        System.out.println("Paid using Credit Card");
    }
}
➡️ GCash IS NOT a PaymentMethod ➡️ GCash CAN PAY

6. Key Conceptual Difference
🧠 “IS-A” vs “CAN-DO”
Relationship	Use
IS-A	Class inheritance
CAN-DO	Interface
Example
class Student extends Person        // IS-A
class Student implements Runnable  // CAN-DO

7. Real-World Combined Example
interface Loginable {
    void login();
}

class User {
    String username;
}

class Student extends User implements Loginable {

    public void login() {
        System.out.println("You have successsfully logged in " + this.username);
    }
}
✔ What Happened Here?
* Student inherits data from User (class)
* Student follows a contract from Loginable (interface)

Summary
A class is a blueprint that defines the properties and behavior of an object and can be instantiated. An interface defines a contract that specifies what methods a class must implement, without providing the implementation. Classes support single inheritance, while interfaces allow multiple inheritance, making interfaces ideal for defining common behavior across unrelated classes.
