# Java OOP concepts overview

- **Created:** 2026-04-10 06:52:40 UTC
- **Updated:** 2026-04-10 06:54:26 UTC
- **Messages:** 4

---

### You

tell me all java oop  concept

### Claude

# Java OOP Concepts

Java's object-oriented programming rests on four main pillars, plus a few supporting concepts. Here's a walkthrough:

---

## 1. Encapsulation

Bundling data (fields) and the methods that operate on that data into a single unit (a class), while restricting direct access to internals.

**How it works:** Use `private` fields with `public` getter/setter methods.

```java
public class BankAccount {
    private double balance;

    public double getBalance() { return balance; }
    public void deposit(double amount) {
        if (amount > 0) balance += amount;
    }
}
```

**Why it matters:** You control how data is accessed and modified, preventing invalid states.

---

## 2. Inheritance

A class (child/subclass) acquires the fields and methods of another class (parent/superclass), promoting code reuse.

```java
public class Animal {
    public void eat() { System.out.println("Eating..."); }
}

public class Dog extends Animal {
    public void bark() { System.out.println("Woof!"); }
}
// Dog inherits eat() and adds bark()
```

Key points: Java supports single inheritance only (one parent class), but a class can implement multiple interfaces. The `super` keyword accesses the parent's members.

---

## 3. Polymorphism

"One interface, many forms." The same method call behaves differently depending on the actual object type.

**Compile-time (method overloading):** Same method name, different parameters.

```java
public int add(int a, int b) { return a + b; }
public double add(double a, double b) { return a + b; }
```

**Runtime (method overriding):** A subclass provides its own implementation of a parent method.

```java
Animal myDog = new Dog();  // reference type: Animal, object type: Dog
myDog.makeSound();         // calls Dog's version at runtime
```

---

## 4. Abstraction

Hiding complex implementation details and exposing only what's necessary.

**Abstract classes:** Can have both abstract (no body) and concrete methods. Cannot be instantiated.

```java
public abstract class Shape {
    abstract double area();          // subclass must implement
    public void describe() {         // concrete method
        System.out.println("I am a shape");
    }
}
```

**Interfaces:** A pure contract (before Java 8). Since Java 8+, interfaces can also have `default` and `static` methods.

```java
public interface Drawable {
    void draw();
    default void fill() { System.out.println("Filling..."); }
}
```

---

## Supporting Concepts

**Association, Aggregation, Composition** — these describe relationships between objects:

- **Association:** A general "uses-a" relationship (Teacher ↔ Student).
- **Aggregation:** A "has-a" relationship where the child can exist independently (Department has Employees — employees survive if the department is dissolved).
- **Composition:** A strong "has-a" where the child cannot exist without the parent (House has Rooms — rooms don't exist without the house).

**Other important OOP ideas in Java:**

- **Constructors** — special methods for initializing objects (`this()` and `super()` chaining).
- **`this` and `super`** — refer to the current object and the parent class, respectively.
- **`static`** — belongs to the class itself, not any instance.
- **`final`** — prevents overriding (methods), inheritance (classes), or reassignment (variables).
- **Coupling & Cohesion** — good OOP aims for low coupling (classes are independent) and high cohesion (a class does one thing well).

---

These concepts work together: you **encapsulate** data in classes, use **inheritance** to share behavior, leverage **polymorphism** for flexibility, and apply **abstraction** to manage complexity. That's the core of Java OOP. Let me know if you want to dive deeper into any of these.

### You

example each

### Claude

Here are practical examples for every OOP concept:

---

## 1. Encapsulation

```java
public class Employee {
    private String name;
    private double salary;

    public Employee(String name, double salary) {
        this.name = name;
        setSalary(salary);
    }

    public String getName() { return name; }

    public double getSalary() { return salary; }

    public void setSalary(double salary) {
        if (salary > 0) {           // validation logic hidden inside
            this.salary = salary;
        } else {
            System.out.println("Salary must be positive!");
        }
    }

    public void displayInfo() {
        System.out.println(name + " earns $" + salary);
    }
}

// Usage
public class Main {
    public static void main(String[] args) {
        Employee emp = new Employee("Sokha", 1200);
        emp.setSalary(-500);   // rejected — "Salary must be positive!"
        emp.setSalary(1500);   // accepted
        emp.displayInfo();     // Sokha earns $1500.0
    }
}
```

---

## 2. Inheritance

```java
// Parent
public class Vehicle {
    protected String brand;
    protected int speed;

    public Vehicle(String brand, int speed) {
        this.brand = brand;
        this.speed = speed;
    }

    public void start() {
        System.out.println(brand + " is starting...");
    }

    public void info() {
        System.out.println("Brand: " + brand + ", Speed: " + speed + " km/h");
    }
}

// Child
public class Car extends Vehicle {
    private int doors;

    public Car(String brand, int speed, int doors) {
        super(brand, speed);       // call parent constructor
        this.doors = doors;
    }

    public void openTrunk() {
        System.out.println(brand + " trunk is open.");
    }
}

// Grandchild
public class ElectricCar extends Car {
    private int batteryCapacity;

    public ElectricCar(String brand, int speed, int doors, int battery) {
        super(brand, speed, doors);
        this.batteryCapacity = battery;
    }

    public void charge() {
        System.out.println(brand + " is charging. Battery: " + batteryCapacity + " kWh");
    }
}

// Usage
public class Main {
    public static void main(String[] args) {
        ElectricCar tesla = new ElectricCar("Tesla", 200, 4, 100);
        tesla.start();       // inherited from Vehicle
        tesla.openTrunk();   // inherited from Car
        tesla.charge();      // own method
        tesla.info();        // Brand: Tesla, Speed: 200 km/h
    }
}
```

---

## 3. Polymorphism

### a) Compile-time (Overloading)

```java
public class Calculator {
    public int add(int a, int b) {
        return a + b;
    }

    public double add(double a, double b) {
        return a + b;
    }

    public int add(int a, int b, int c) {
        return a + b + c;
    }

    public String add(String a, String b) {
        return a + b;   // string concatenation
    }
}

// Usage
public class Main {
    public static void main(String[] args) {
        Calculator calc = new Calculator();
        System.out.println(calc.add(5, 3));           // 8
        System.out.println(calc.add(2.5, 3.5));       // 6.0
        System.out.println(calc.add(1, 2, 3));        // 6
        System.out.println(calc.add("Hello ", "OOP")); // Hello OOP
    }
}
```

### b) Runtime (Overriding)

```java
public class Animal {
    public void makeSound() {
        System.out.println("Some generic sound...");
    }
}

public class Dog extends Animal {
    @Override
    public void makeSound() {
        System.out.println("Woof! Woof!");
    }
}

public class Cat extends Animal {
    @Override
    public void makeSound() {
        System.out.println("Meow!");
    }
}

public class Duck extends Animal {
    @Override
    public void makeSound() {
        System.out.println("Quack!");
    }
}

// Usage — same reference type, different behavior
public class Main {
    public static void main(String[] args) {
        Animal[] animals = {
            new Dog(),
            new Cat(),
            new Duck(),
            new Animal()
        };

        for (Animal a : animals) {
            a.makeSound();
            // Woof! Woof!
            // Meow!
            // Quack!
            // Some generic sound...
        }
    }
}
```

---

## 4. Abstraction

### a) Abstract Class

```java
public abstract class Shape {
    protected String color;

    public Shape(String color) {
        this.color = color;
    }

    // abstract — every shape MUST implement this
    public abstract double area();
    public abstract double perimeter();

    // concrete — shared by all shapes
    public void describe() {
        System.out.println(color + " shape | Area: " + area()
            + " | Perimeter: " + perimeter());
    }
}

public class Circle extends Shape {
    private double radius;

    public Circle(String color, double radius) {
        super(color);
        this.radius = radius;
    }

    @Override
    public double area() {
        return Math.PI * radius * radius;
    }

    @Override
    public double perimeter() {
        return 2 * Math.PI * radius;
    }
}

public class Rectangle extends Shape {
    private double width, height;

    public Rectangle(String color, double width, double height) {
        super(color);
        this.width = width;
        this.height = height;
    }

    @Override
    public double area() {
        return width * height;
    }

    @Override
    public double perimeter() {
        return 2 * (width + height);
    }
}

// Usage
public class Main {
    public static void main(String[] args) {
        Shape c = new Circle("Red", 5);
        Shape r = new Rectangle("Blue", 4, 6);

        c.describe();  // Red shape | Area: 78.54 | Perimeter: 31.42
        r.describe();  // Blue shape | Area: 24.0  | Perimeter: 20.0
    }
}
```

### b) Interface

```java
public interface Payable {
    double calculatePay();
}

public interface Printable {
    void printDetails();
}

// A class implementing MULTIPLE interfaces
public class FreelanceWorker implements Payable, Printable {
    private String name;
    private double hourlyRate;
    private int hoursWorked;

    public FreelanceWorker(String name, double hourlyRate, int hoursWorked) {
        this.name = name;
        this.hourlyRate = hourlyRate;
        this.hoursWorked = hoursWorked;
    }

    @Override
    public double calculatePay() {
        return hourlyRate * hoursWorked;
    }

    @Override
    public void printDetails() {
        System.out.println("Freelancer: " + name
            + " | Pay: $" + calculatePay());
    }
}

// Usage
public class Main {
    public static void main(String[] args) {
        FreelanceWorker fw = new FreelanceWorker("Dara", 25.0, 40);
        fw.printDetails();  // Freelancer: Dara | Pay: $1000.0
    }
}
```

---

## 5. Association, Aggregation, Composition

```java
// ===== ASSOCIATION (Teacher <-> Student — loose relationship) =====
public class Student {
    private String name;
    public Student(String name) { this.name = name; }
    public String getName() { return name; }
}

public class Teacher {
    private String name;
    private List<Student> students = new ArrayList<>();

    public Teacher(String name) { this.name = name; }

    public void addStudent(Student s) { students.add(s); }

    public void showStudents() {
        System.out.println(name + " teaches:");
        for (Student s : students) {
            System.out.println("  - " + s.getName());
        }
    }
}

// ===== AGGREGATION (Department has Employees — employees survive independently) =====
public class Department {
    private String name;
    private List<Employee> employees;

    public Department(String name, List<Employee> employees) {
        this.employees = employees;   // passed in from outside
    }
    // If Department is destroyed, Employee objects still exist
}

// ===== COMPOSITION (House owns Rooms — rooms die with the house) =====
public class Room {
    private String type;
    public Room(String type) { this.type = type; }
    public String getType() { return type; }
}

public class House {
    private List<Room> rooms = new ArrayList<>();

    public House() {
        // Rooms are created INSIDE the House
        rooms.add(new Room("Bedroom"));
        rooms.add(new Room("Kitchen"));
        rooms.add(new Room("Bathroom"));
    }

    public void showRooms() {
        System.out.println("House has:");
        for (Room r : rooms) {
            System.out.println("  - " + r.getType());
        }
    }
    // If House is destroyed, Rooms are gone too
}

// Usage
public class Main {
    public static void main(String[] args) {
        // Association
        Teacher t = new Teacher("Mr. Visal");
        t.addStudent(new Student("Sokha"));
        t.addStudent(new Student("Dara"));
        t.showStudents();

        // Composition
        House h = new House();
        h.showRooms();
    }
}
```

---

The key difference to remember: in **aggregation** the parts are passed in from outside (they have their own lifecycle), while in **composition** the parts are created inside the owner (they live and die together).

Let me know if you want me to go deeper into any concept or create a visual diagram of these relationships.
