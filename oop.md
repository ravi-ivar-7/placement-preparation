# Object-Oriented Programming (OOP) - Interview Guide

## Table of Contents
1. [Core Concepts](#core-concepts)
2. [The Four Pillars of OOP](#four-pillars)
3. [Advanced OOP Concepts](#advanced-oop-concepts)
4. [Object Relationships](#object-relationships)
5. [SOLID Principles](#solid-principles)
6. [Common Interview Questions](#common-interview-questions)
7. [Design Patterns](#design-patterns)
8. [Practical Examples](#practical-examples)

---

## Core Concepts

### What is OOP?
Object-Oriented Programming is a programming paradigm based on the concept of "objects" that contain data (attributes/properties) and code (methods/functions). It organizes software design around data and objects rather than functions and logic.

### Class vs Object
- **Class**: A blueprint or template for creating objects
- **Object**: An instance of a class with actual values

```cpp
#include <iostream>
#include <string>
using namespace std;

// Class definition
class Car {
private:
    string brand;
    string model;

public:
    // Constructor
    Car(string b, string m) : brand(b), model(m) {}

    void start() {
        cout << brand << " " << model << " is starting" << endl;
    }
};

int main() {
    // Object creation
    Car myCar("Toyota", "Camry");
    myCar.start();  // Output: Toyota Camry is starting
    return 0;
}
```

---

## Four Pillars of OOP

### 1. Encapsulation
**Definition**: Bundling data and methods that operate on that data within a single unit (class), and restricting direct access to some components.

**Key Points**:
- Data hiding using access modifiers (private, protected, public)
- Provides controlled access through getters/setters
- Reduces complexity and increases reusability

```cpp
class BankAccount {
private:
    double balance;  // Private data member

public:
    // Constructor
    BankAccount(double initialBalance) : balance(initialBalance) {}

    // Getter method
    double getBalance() const {
        return balance;
    }

    // Setter with validation
    void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
        }
    }

    bool withdraw(double amount) {
        if (amount > 0 && amount <= balance) {
            balance -= amount;
            return true;
        }
        return false;
    }
};

int main() {
    BankAccount account(1000);
    // account.balance = 5000;  // ERROR: Cannot access private member
    cout << account.getBalance() << endl;  // Correct way: 1000
    account.deposit(500);
    cout << account.getBalance() << endl;  // 1500
}
```

**Access Modifiers in C++**:
- **Public**: Accessible from anywhere
- **Private**: Accessible only within the class
- **Protected**: Accessible within the class and derived classes

**Interview Question**: Why use encapsulation?
- **Answer**: Protects data integrity, prevents unauthorized access, makes code maintainable, allows implementation changes without affecting external code, provides better control over data.

---

### 2. Inheritance
**Definition**: Mechanism where a new class (child/derived) derives properties and behaviors from an existing class (parent/base).

**Key Points**:
- Promotes code reusability
- Establishes IS-A relationship
- Supports hierarchical classification
- Uses `virtual` keyword for polymorphic behavior

```cpp
// Base class
class Animal {
protected:
    string name;

public:
    Animal(string n) : name(n) {}

    void eat() {
        cout << name << " is eating" << endl;
    }

    // Virtual function for polymorphism
    virtual void speak() {
        cout << "Some sound" << endl;
    }
};

// Derived class
class Dog : public Animal {
public:
    Dog(string n) : Animal(n) {}

    // Override base class method
    void speak() override {
        cout << name << " says Woof!" << endl;
    }
};

class Cat : public Animal {
public:
    Cat(string n) : Animal(n) {}

    void speak() override {
        cout << name << " says Meow!" << endl;
    }
};

int main() {
    Dog dog("Buddy");
    dog.speak();  // Buddy says Woof!
    dog.eat();    // Buddy is eating

    Cat cat("Whiskers");
    cat.speak();  // Whiskers says Meow!
}
```

**Types of Inheritance**:
1. **Single Inheritance**: Class inherits from one base class
```cpp
class B : public A { };
```

2. **Multiple Inheritance**: Class inherits from multiple base classes
```cpp
class C : public A, public B { };
```

3. **Multilevel Inheritance**: Chain of inheritance (A → B → C)
```cpp
class A { };
class B : public A { };
class C : public B { };
```

4. **Hierarchical Inheritance**: Multiple classes inherit from one base
```cpp
class A { };
class B : public A { };
class C : public A { };
```

5. **Hybrid Inheritance**: Combination of multiple types

---

### 3. Polymorphism
**Definition**: Ability of objects to take multiple forms. Same interface, different implementations.

This is THE MOST IMPORTANT concept for interviews!

**Types**:

#### A. Compile-time Polymorphism (Static Binding/Early Binding)

**1. Function Overloading**: Same function name, different parameters

```cpp
class Calculator {
public:
    // Different number of parameters
    int add(int a, int b) {
        return a + b;
    }

    // Different types of parameters
    double add(double a, double b) {
        return a + b;
    }

    // Different number AND types
    int add(int a, int b, int c) {
        return a + b + c;
    }
};

int main() {
    Calculator calc;
    cout << calc.add(5, 3) << endl;        // Calls int version: 8
    cout << calc.add(5.5, 3.2) << endl;    // Calls double version: 8.7
    cout << calc.add(1, 2, 3) << endl;     // Calls 3-param version: 6
}
```

**2. Operator Overloading**: Customizing operators for user-defined types

```cpp

// return_type operator+(const Type& other)


class Complex {
private:
    double real, imag;

public:
    Complex(double r = 0, double i = 0) : real(r), imag(i) {}

    // Overload + operator
    Complex operator+(const Complex& obj) {
        return Complex(real + obj.real, imag + obj.imag);
    }

    // Overload << operator for cout
    friend ostream& operator<<(ostream& out, const Complex& c) {
        out << c.real << " + " << c.imag << "i";
        return out;
    }
};

int main() {
    Complex c1(3.0, 4.0);
    Complex c2(1.0, 2.0);
    Complex c3 = c1 + c2;  // Uses overloaded + operator
    cout << c3 << endl;     // Uses overloaded << operator
    // Output: 4 + 6i
}
```

**Common Operators to Overload**:
- Arithmetic: `+, -, *, /, %`
- Comparison: `==, !=, <, >, <=, >=`
- Assignment: `=, +=, -=, *=, /=`
- Stream: `<<, >>`
- Increment/Decrement: `++, --`
- Subscript: `[]`

#### B. Runtime Polymorphism (Dynamic Binding/Late Binding)

**Method Overriding with Virtual Functions**

**CRITICAL CONCEPT**: Virtual Table (vtable) and Virtual Pointer (vptr)

```cpp
class Shape {
public:
    // Virtual function - enables runtime polymorphism
    virtual double area() {
        return 0;
    }

    // Virtual destructor - IMPORTANT for proper cleanup
    virtual ~Shape() {
        cout << "Shape destructor" << endl;
    }
};

class Circle : public Shape {
private:
    double radius;

public:
    Circle(double r) : radius(r) {}

    // Override base class method
    double area() override {
        return 3.14159 * radius * radius;
    }

    ~Circle() {
        cout << "Circle destructor" << endl;
    }
};

class Rectangle : public Shape {
private:
    double width, height;

public:
    Rectangle(double w, double h) : width(w), height(h) {}

    double area() override {
        return width * height;
    }

    ~Rectangle() {
        cout << "Rectangle destructor" << endl;
    }
};

int main() {
    // Polymorphism in action
    Shape* shape1 = new Circle(5.0);
    Shape* shape2 = new Rectangle(4.0, 6.0);

    // Runtime polymorphism - correct function called based on actual object type
    cout << shape1->area() << endl;  // Calls Circle::area()
    cout << shape2->area() << endl;  // Calls Rectangle::area()

    delete shape1;  // Calls Circle destructor then Shape destructor
    delete shape2;  // Calls Rectangle destructor then Shape destructor

    return 0;
}
```

**How Virtual Functions Work (vtable & vptr) - INTERVIEW FAVORITE!**

#### 1. vtable (Virtual Table)

A **vtable** is a hidden lookup table created by the compiler for each class that has virtual functions.

**It contains**:
- Pointers to the class's virtual functions
- One entry per virtual function
- Each derived class gets its own vtable with overridden entries pointing to their own implementations

**Conceptually**:
```cpp
// Shape class vtable:
Shape_vtable:
    [0] → Shape::area
    [1] → Shape::~Shape

// Circle class vtable:
Circle_vtable:
    [0] → Circle::area    // Overridden!
    [1] → Circle::~Circle // Overridden!

// Rectangle class vtable:
Rectangle_vtable:
    [0] → Rectangle::area    // Overridden!
    [1] → Rectangle::~Rectangle
```

#### 2. vptr (Virtual Pointer)

Every object of a class with virtual functions contains a **hidden pointer**, called **vptr**, stored inside the object.

**Key Points**:
- The vptr points to that class's vtable
- It is automatically added by the compiler (you don't declare it)
- It is initialized in the constructor
- Each object has its own vptr, but objects of the same class point to the same vtable

```cpp
// Memory representation:
Circle obj;
   └─ vptr → Circle_vtable
```

#### 3. How a Virtual Call Works (Step-by-Step)

**Example**:
```cpp
Shape* s = new Circle();
s->area();   // Virtual function call
```

**Execution Flow (Dynamic Dispatch)**:

1. `s` is a base pointer pointing to a `Circle` object
2. The `Circle` object contains a hidden `vptr` member
3. `vptr` points to the `Circle_vtable`
4. The compiler looks up the entry for `area()` in the vtable
5. It calls the function pointer found there: `Circle::area()`

**This is runtime polymorphism/dynamic dispatch.**

**Without the `virtual` keyword**, the compiler binds calls at compile-time and would call `Shape::area()` (static binding), even though the object is actually a `Circle`.

**Complete Memory Layout**:
```cpp
/*
Shape* s = new Circle();

Memory Layout:

Circle object (pointed by s):
+--------+
| vptr   | ──┐
+--------+   │
| radius |   │
+--------+   │
             │
             └──> Circle_vtable:
                  +------------------+
                  | Circle::area     |
                  | Circle::~Circle  |
                  +------------------+

When s->area() is called:
1. Access s (points to Circle object)
2. Access object's vptr (first member of object)
3. vptr leads to Circle_vtable
4. Look up area() at index [0] in vtable
5. Call Circle::area() via function pointer

Cost: 2 extra pointer dereferences compared to direct call
*/
```

**Pure Virtual Functions (Abstract Classes)**

**Key Terminology**:

1. **Abstract Class** (Official Term)
   - A class becomes abstract when it has at least one pure virtual function
   - Cannot be instantiated

2. **Pure Virtual Function**
   - A function declared with `= 0`
   - Provides no implementation in the base class
   - Must be overridden by derived classes to make them concrete

3. **Pure Abstract Class** (Informal Term)
   - Some developers use this phrase to mean an abstract class containing:
     - Only pure virtual functions
     - No data members
     - No constructors
     - No implemented methods
   - Similar to interfaces in Java or C#, but C++ doesn't define this as a special category

```cpp
class Shape {
public:
    // Pure virtual function - makes Shape abstract
    virtual double area() = 0;
    virtual void draw() = 0;

    virtual ~Shape() {}
};

// Cannot instantiate: Shape s;  // ERROR!

class Circle : public Shape {
private:
    double radius;

public:
    Circle(double r) : radius(r) {}

    // Must implement all pure virtual functions
    double area() override {
        return 3.14159 * radius * radius;
    }

    void draw() override {
        cout << "Drawing Circle" << endl;
    }
};
```

---

### 4. Abstraction
**Definition**: Hiding complex implementation details and showing only essential features.

**Key Points**:
- Achieved through abstract classes and interfaces
- Focuses on WHAT an object does, not HOW
- Reduces complexity
- Uses pure virtual functions in C++

```cpp
// Abstract class (has at least one pure virtual function)
class Vehicle {
protected:
    string brand;

public:
    Vehicle(string b) : brand(b) {}

    // Pure virtual functions - must be implemented by derived classes
    virtual void startEngine() = 0;
    virtual void stopEngine() = 0;

    // Concrete method
    void honk() {
        cout << "Beep beep!" << endl;
    }

    virtual ~Vehicle() {}
};

class Car : public Vehicle {
public:
    Car(string b) : Vehicle(b) {}

    void startEngine() override {
        cout << brand << " car engine started with key" << endl;
    }

    void stopEngine() override {
        cout << "Car engine stopped" << endl;
    }
};

class Motorcycle : public Vehicle {
public:
    Motorcycle(string b) : Vehicle(b) {}

    void startEngine() override {
        cout << brand << " motorcycle started with button" << endl;
    }

    void stopEngine() override {
        cout << "Motorcycle engine stopped" << endl;
    }
};

int main() {
    // Vehicle v("Generic");  // ERROR: Cannot instantiate abstract class

    Vehicle* v1 = new Car("Toyota");
    Vehicle* v2 = new Motorcycle("Harley");

    v1->startEngine();  // Toyota car engine started with key
    v2->startEngine();  // Harley motorcycle started with button

    delete v1;
    delete v2;
}
```

**Abstract Class vs Interface (C++ Context)**:

| Abstract Class | Interface (Pure Abstract Class) |
|---------------|--------------------------------|
| Has at least one pure virtual function | All functions are pure virtual |
| Can have data members | Typically no data members |
| Can have concrete methods | No concrete methods |
| Can have constructors | Can have constructors |
| Provides partial abstraction | Provides complete abstraction |

```cpp
// Interface example (pure abstract class)
class Printable {
public:
    virtual void print() = 0;
    virtual ~Printable() {}
};

class Serializable {
public:
    virtual string serialize() = 0;
    virtual ~Serializable() {}
};

// Multiple inheritance of interfaces
class Document : public Printable, public Serializable {
private:
    string content;

public:
    Document(string c) : content(c) {}

    void print() override {
        cout << "Printing: " << content << endl;
    }

    string serialize() override {
        return "{\"content\":\"" + content + "\"}";
    }
};
```

---

## Advanced OOP Concepts

### 1. Constructors & Destructors

#### Types of Constructors:

```cpp
class Student {
private:
    string name;
    int age;
    int* grades;

public:
    // 1. Default Constructor
    Student() : name("Unknown"), age(0), grades(nullptr) {
        cout << "Default constructor" << endl;
    }

    // 2. Parameterized Constructor
    Student(string n, int a) : name(n), age(a) {
        grades = new int[5];
        cout << "Parameterized constructor" << endl;
    }

    // 3. Copy Constructor (VERY IMPORTANT!)
    Student(const Student& other) {
        name = other.name;
        age = other.age;

        // Deep copy - allocate new memory
        if (other.grades != nullptr) {
            grades = new int[5];
            for (int i = 0; i < 5; i++) {
                grades[i] = other.grades[i];
            }
        } else {
            grades = nullptr;
        }
        cout << "Copy constructor (Deep copy)" << endl;
    }

    // 4. Move Constructor (C++11)
    Student(Student&& other) noexcept {
        name = other.name;
        age = other.age;
        grades = other.grades;  // Steal the pointer

        // Leave other in valid state
        other.grades = nullptr;
        cout << "Move constructor" << endl;
    }

    // Destructor - called when object is destroyed
    ~Student() {
        delete[] grades;
        cout << "Destructor called for " << name << endl;
    }

    // Copy Assignment Operator
    Student& operator=(const Student& other) {
        if (this != &other) {  // Self-assignment check
            delete[] grades;  // Free existing resource

            name = other.name;
            age = other.age;

            if (other.grades != nullptr) {
                grades = new int[5];
                for (int i = 0; i < 5; i++) {
                    grades[i] = other.grades[i];
                }
            } else {
                grades = nullptr;
            }
        }
        cout << "Copy assignment operator" << endl;
        return *this;
    }
};
```

**Shallow Copy vs Deep Copy - CRITICAL INTERVIEW TOPIC!**

### Shallow Copy

**Definition**: A shallow copy copies the object's member variables exactly as they are, including copying pointers by value (i.e., copying addresses, not the memory they point to).

**Result**: Both objects end up sharing the same dynamically allocated memory.

**Consequences**:
- Changing one object's pointed data affects the other
- Deleting one object can break the other (double free risk)
- Memory corruption and crashes

**Memory Diagram**:
```
Original obj -------> [Heap Data]
                         ↑
Shallow copy -----------' (same pointer - PROBLEM!)
```

**Code Example**:
```cpp
class ShallowExample {
private:
    int* data;

public:
    ShallowExample(int val) {
        data = new int;
        *data = val;
    }

    // Compiler-generated copy constructor (Shallow Copy)
    // ShallowExample(const ShallowExample& other) : data(other.data) {}
    // PROBLEM: Both objects point to SAME memory!

    ~ShallowExample() {
        delete data;  // Double deletion problem!
    }
};

int main() {
    ShallowExample obj1(42);
    ShallowExample obj2 = obj1;  // Shallow copy (compiler-generated)

    // Problem 1: Shared memory
    // Both obj1.data and obj2.data point to same address

    // Problem 2: Modifying one affects the other
    *(obj1.data) = 100;
    cout << *(obj2.data);  // Also 100! (unexpected side effect)

    // Problem 3: Double deletion
    // When obj1 destructor runs: delete data
    // When obj2 destructor runs: delete data (SAME address!)
    // Result: CRASH or undefined behavior
}
```

### Deep Copy

**Definition**: A deep copy creates a completely independent clone of both the object and the dynamically allocated memory it owns.

**Result**: Pointers are not shared; new memory is allocated and values are copied.

**Consequences**:
- Objects are independent (no side effects)
- Safe destruction (no double free)
- More expensive (extra allocation & copying)

**Memory Diagram**:
```
Original obj -------> [Heap Data A]

Deep copy ----------> [Heap Data B] (separate copy - SAFE!)
```

**Code Example**:
```cpp
class DeepExample {
private:
    int* data;

public:
    DeepExample(int val) {
        data = new int;
        *data = val;
    }

    // Custom copy constructor (Deep Copy)
    DeepExample(const DeepExample& other) {
        data = new int;        // Allocate NEW memory
        *data = *(other.data); // Copy the VALUE
    }

    ~DeepExample() {
        delete data;  // Safe - each object has own memory
    }
};

int main() {
    DeepExample obj1(42);
    DeepExample obj2 = obj1;  // Deep copy (custom constructor)

    // Benefit 1: Independent memory
    // obj1.data points to address 0x1000
    // obj2.data points to address 0x2000 (different!)

    // Benefit 2: No side effects
    *(obj1.data) = 100;
    cout << *(obj2.data);  // Still 42 (independent)

    // Benefit 3: Safe destruction
    // When obj1 destructor runs: delete data at 0x1000
    // When obj2 destructor runs: delete data at 0x2000
    // Result: No crash, clean exit
}
```

### Comparison Table

| Aspect | Shallow Copy | Deep Copy |
|--------|--------------|-----------|
| Memory | Shares same memory | Allocates new memory |
| Pointers | Copies address | Copies value to new address |
| Independence | Objects are linked | Objects are independent |
| Performance | Fast (just copy pointers) | Slower (allocate + copy) |
| Safety | Dangerous (double free) | Safe (separate memory) |
| Use Case | Objects without pointers | Objects with dynamic memory |

### Interview Question: When does the compiler generate a shallow copy?

**Answer**: The compiler generates a default copy constructor and assignment operator that perform **shallow (memberwise) copy**. This is problematic when your class contains:
- Pointers to dynamically allocated memory
- File handles
- Network connections
- Any resource that requires ownership management

**Rule of Three**: If your class manages resources (pointers, file handles, etc.), you must define:
1. Copy constructor (deep copy)
2. Copy assignment operator (deep copy)
3. Destructor (release resources)

**Modern C++ Rule of Five** (C++11+): Add:
4. Move constructor
5. Move assignment operator

### 2. Static Members

#### Static Data Members

**Definition**: A static data member is created once and shared by all objects of the class.

**Key Features**:
- Stored in global/static memory, **not inside each object**
- Same value is shared among all instances
- **Must be defined outside the class** (declaration vs definition)
- Exists even if no objects are created
- Belongs to the class, not to individual objects

**Memory Layout**:
```
Regular (Non-static) Data Member:
Object 1: [id=1]  [count=5]  (each object has its own copy)
Object 2: [id=2]  [count=5]
Object 3: [id=3]  [count=5]

Static Data Member:
Object 1: [id=1]  ----
Object 2: [id=2]  ----┬---> [count=3] (single shared copy)
Object 3: [id=3]  ----
```

**Code Example**:
```cpp
class Counter {
private:
    static int count;  // Static data member (declaration)
    int id;            // Regular data member

public:
    Counter() {
        id = ++count;  // All objects share the same 'count'
    }

    static int getCount() {  // Static member function
        // Can only access static members
        return count;
        // return id;  // ERROR! Cannot access non-static members
    }

    int getID() {  // Instance method
        return id;         // Can access non-static members
        return count;      // Can also access static members
    }

    void incrementCount() {
        count++;  // Non-static function can access static members
    }
};

// CRITICAL: Must define static member outside class
int Counter::count = 0;  // Definition and initialization

int main() {
    // Access static method without creating object
    cout << Counter::getCount() << endl;  // 0

    Counter c1, c2, c3;

    // All objects share the same static variable
    cout << Counter::getCount() << endl;  // 3 (no object needed)
    cout << c1.getCount() << endl;        // 3 (can also call via object)

    cout << c1.getID() << endl;           // 1
    cout << c2.getID() << endl;           // 2
    cout << c3.getID() << endl;           // 3

    // Modifying static member affects all objects
    c1.incrementCount();
    cout << Counter::getCount() << endl;  // 4 (shared by all)
}
```

#### Static Member Functions

**Definition**: Functions that belong to the class, not to any specific object.

**Key Features**:
- Can be called without creating an object: `ClassName::staticFunction()`
- Can only access static data members and other static functions
- **Cannot access non-static members** (no `this` pointer!)
- Cannot be `const` or `virtual`

**Why the restriction?**
```cpp
class MyClass {
private:
    static int staticVar;
    int instanceVar;

public:
    static void staticFunc() {
        staticVar = 10;    // OK - static member
        // instanceVar = 5; // ERROR! Which object's instanceVar?
        // this->instanceVar = 5; // ERROR! No 'this' pointer
    }
};
```

Since static functions can be called without an object (`MyClass::staticFunc()`), there's no `this` pointer, so they can't access instance-specific data.

#### Common Use Cases

**1. Object Counting**:
```cpp
class Database {
private:
    static int connectionCount;

public:
    Database() {
        connectionCount++;
    }

    ~Database() {
        connectionCount--;
    }

    static int getActiveConnections() {
        return connectionCount;
    }
};

int Database::connectionCount = 0;
```

**2. Singleton Pattern**:
```cpp
class Singleton {
private:
    static Singleton* instance;

    Singleton() {}  // Private constructor

public:
    static Singleton* getInstance() {
        if (instance == nullptr) {
            instance = new Singleton();
        }
        return instance;
    }
};

Singleton* Singleton::instance = nullptr;
```

**3. Utility Functions**:
```cpp
class MathUtils {
public:
    static int max(int a, int b) {
        return (a > b) ? a : b;
    }

    static double square(double x) {
        return x * x;
    }
};

// Usage: MathUtils::max(5, 10)
```

#### Interview Questions

**Q1: Why must static members be defined outside the class?**

**Answer**:
- **Declaration** inside the class tells the compiler that the member exists
- **Definition** outside the class allocates actual memory
- This ensures only one copy exists across all translation units

```cpp
// header.h
class MyClass {
    static int count;  // Declaration only
};

// source.cpp
int MyClass::count = 0;  // Definition - allocates memory
```

**Q2: Can static members be accessed via objects?**

**Answer**: Yes, but it's not recommended.
```cpp
Counter c1;
c1.getCount();      // Works, but confusing
Counter::getCount(); // Better - shows it's class-level
```

**Q3: What's the difference between static member variables and global variables?**

**Answer**:
- **Static members**: Belong to the class, respect access modifiers (private/public), encapsulated
- **Global variables**: Belong to global scope, always public, no encapsulation

**Q4: Can static functions be virtual?**

**Answer**: **No**. Virtual functions require an object (vtable pointer). Static functions don't have `this`, so they can't be virtual.

### 3. Friend Functions and Classes

#### 1. Friend Function

**Definition**: A friend function is a **non-member function** that is allowed to access the private and protected members of a class.

**Key Points**:
- It is **not part of the class**, but the class exposes its internals to this function
- Declared inside the class with the `friend` keyword
- Defined outside the class (like a regular function)
- Not a member function, so no `this` pointer

**Why Friend Functions Are Used**:

1. **Operator overloading** where the left operand is not a class object (`operator<<`, `operator>>`, arithmetic between two objects)
2. **Two classes need intimate access** to each other's internal data
3. **Helper functions** that need private access but should not be class members

**Example: Basic Friend Function**
```cpp
class A {
private:
    int x;

public:
    A(int val) : x(val) {}

    // Friend function declaration
    friend void print(const A& obj);
};

// Friend function definition (outside class)
void print(const A& obj) {
    cout << obj.x;  // Can access private member x
}

int main() {
    A obj(42);
    print(obj);  // Output: 42
}
```

**Example: Operator Overloading (Most Common Use Case)**
```cpp
class Complex {
private:
    double real, imag;

public:
    Complex(double r = 0, double i = 0) : real(r), imag(i) {}

    // Friend function for operator<<
    friend ostream& operator<<(ostream& out, const Complex& c);

    // Friend function for operator+
    friend Complex operator+(const Complex& c1, const Complex& c2);
};

// Why friend? Because 'out' (left operand) is not a Complex object
ostream& operator<<(ostream& out, const Complex& c) {
    out << c.real << " + " << c.imag << "i";
    return out;
}

// Friend allows symmetric addition: c1 + c2
Complex operator+(const Complex& c1, const Complex& c2) {
    return Complex(c1.real + c2.real, c1.imag + c2.imag);
}

int main() {
    Complex c1(3, 4);
    Complex c2(1, 2);
    Complex c3 = c1 + c2;
    cout << c3 << endl;  // Output: 4 + 6i
}
```

**Why not make it a member function?**
```cpp
// Member function approach (doesn't work for <<)
class Complex {
    ostream& operator<<(ostream& out) {  // Wrong!
        // Usage would be: c1 << cout (backward!)
    }
};

// Friend function approach (correct)
friend ostream& operator<<(ostream& out, const Complex& c);
// Usage: cout << c1 (natural!)
```

#### 2. Friend Class

**Definition**: A friend class allows **all member functions** of one class to access the private/protected members of another class.

**Purpose**:
- When two classes are tightly coupled
- When an internal data structure (like `Node`) needs access to private members of another class (like `LinkedList`)
- Useful in operator overloading involving two classes

**Example: Friend Class**
```cpp
class B;  // Forward declaration

class A {
private:
    int a;

public:
    A(int x) : a(x) {}

    friend class B;  // B has full access to A's private members
};

class B {
public:
    void showA(const A& obj) {
        cout << obj.a;  // Allowed due to friendship
    }

    void modifyA(A& obj, int newVal) {
        obj.a = newVal;  // Can modify private member
    }
};

int main() {
    A objA(100);
    B objB;

    objB.showA(objA);     // Output: 100
    objB.modifyA(objA, 200);
    objB.showA(objA);     // Output: 200
}
```

**Real-World Example: LinkedList and Node**
```cpp
class LinkedList;  // Forward declaration

class Node {
private:
    int data;
    Node* next;

    Node(int val) : data(val), next(nullptr) {}

    friend class LinkedList;  // LinkedList can access private members
};

class LinkedList {
private:
    Node* head;

public:
    LinkedList() : head(nullptr) {}

    void insert(int val) {
        Node* newNode = new Node(val);  // Can call private constructor
        newNode->next = head;            // Can access private members
        head = newNode;
    }

    void display() {
        Node* temp = head;
        while (temp != nullptr) {
            cout << temp->data << " ";  // Can access private data
            temp = temp->next;           // Can access private next
        }
    }
};
```

#### 3. Key Properties of Friends

| Property | Explanation | Example |
|----------|-------------|---------|
| **Not inherited** | Friendship does not pass to derived classes | If A is friend of B, derived class of A is not friend of B |
| **Not reciprocal** | If A is friend of B, B is not automatically friend of A | One-way relationship |
| **Not transitive** | If A is friend of B and B is friend of C, A is not friend of C | Not a chain |
| **Breaks encapsulation** | Friendship allows access to private members, so use carefully | Violates data hiding |
| **Declared inside class** | Friendship is granted by the class, not taken by the friend | Class controls who is friend |

**Code Demonstration of Properties**:
```cpp
class Base {
private:
    int x = 10;
    friend class Friend1;
};

class Derived : public Base {
private:
    int y = 20;
};

class Friend1 {
public:
    void accessBase(Base& b) {
        cout << b.x;  // OK - Friend1 is friend of Base
    }

    void accessDerived(Derived& d) {
        // cout << d.x;  // ERROR! Friendship not inherited
    }
};
```

#### 4. Friend vs Member Function

| Aspect | Friend Function | Member Function |
|--------|-----------------|-----------------|
| **Belongs to** | Not part of the class | Part of the class |
| **this pointer** | No `this` pointer | Has `this` pointer |
| **Access** | Can access private members | Can access private members |
| **Called with** | `friend_func(obj)` | `obj.member_func()` |
| **Scope** | Global or namespace scope | Class scope |
| **Use case** | Binary operators, symmetric operations | Unary operators, class-specific operations |

#### 5. When to Use Friends

**Use Friends When**:
✓ Overloading `<<` and `>>` operators
✓ Binary operators need to be symmetric (both operands can be user-defined types)
✓ Two classes need tight coupling (e.g., Container and Iterator)
✓ Testing framework needs access to private members

**Avoid Friends When**:
✗ Getter/setter methods would suffice
✗ Encapsulation is critical
✗ The function doesn't truly need private access
✗ You can use inheritance instead

#### 6. Interview Questions

**Q1: Why are friend functions needed for operator<< and operator>>?**

**Answer**: Because the left operand is a stream (`ostream` or `istream`), not our class object. We can't add member functions to standard library classes.

```cpp
// If we make it a member:
class MyClass {
    ostream& operator<<(ostream& out) {  // Wrong approach
        // Usage: obj << cout (backwards!)
    }
};

// Friend function (correct):
friend ostream& operator<<(ostream& out, const MyClass& obj);
// Usage: cout << obj (natural!)
```

**Q2: Does friend break encapsulation?**

**Answer**: Yes, friends break encapsulation by allowing external functions/classes to access private members. However, they are necessary in some cases (like operator overloading) and are still controlled by the class (the class explicitly grants friendship).

**Q3: Can a friend function be a friend of multiple classes?**

**Answer**: Yes!
```cpp
class A {
    int a;
    friend void common(A&, B&);
};

class B {
    int b;
    friend void common(A&, B&);
};

void common(A& objA, B& objB) {
    cout << objA.a << " " << objB.b;  // Access both
}
```

**Q4: What's the difference between friend function and friend class?**

**Answer**:
- **Friend function**: Only that specific function can access private members
- **Friend class**: **All** member functions of the friend class can access private members

### 4. The Diamond Problem

**CRITICAL INTERVIEW QUESTION!**

Occurs in multiple inheritance when a class inherits from two classes that have a common ancestor.

```cpp
// The Diamond Problem
class A {
public:
    void show() {
        cout << "Class A" << endl;
    }
};

class B : public A {
};

class C : public A {
};

class D : public B, public C {
    // Now D has TWO copies of A!
    // Ambiguity: Which A::show() should D inherit?
};

int main() {
    D obj;
    // obj.show();  // ERROR: Ambiguous!
    obj.B::show();   // Must specify which path
    obj.C::show();
}
```

**Solution: Virtual Inheritance**

```cpp
class A {
public:
    void show() {
        cout << "Class A" << endl;
    }
};

class B : virtual public A {  // Virtual inheritance
};

class C : virtual public A {  // Virtual inheritance
};

class D : public B, public C {
    // Now D has only ONE copy of A
};

int main() {
    D obj;
    obj.show();  // No ambiguity!
}
```

---

## Object Relationships

Understanding how objects interact is crucial for System Design interviews.

### 1. Association
A loose relationship between two objects. Objects can exist independently.

```cpp
class Teacher {
private:
    string name;

public:
    Teacher(string n) : name(n) {}

    void teach(class Student& student);  // Forward declaration
};

class Student {
private:
    string name;

public:
    Student(string n) : name(n) {}

    string getName() { return name; }
};

void Teacher::teach(Student& student) {
    cout << "Teaching " << student.getName() << endl;
}

int main() {
    Teacher teacher("Mr. Smith");
    Student student("John");

    teacher.teach(student);  // Association - both can exist independently
}
```

### 2. Aggregation (HAS-A - Weak)
The child can exist without the parent. If parent is destroyed, child survives.

```cpp
class Teacher {
private:
    string name;

public:
    Teacher(string n) : name(n) {}
    string getName() { return name; }
};

class Department {
private:
    string deptName;
    vector<Teacher*> teachers;  // Pointers/references - weak relationship

public:
    Department(string name) : deptName(name) {}

    void addTeacher(Teacher* t) {
        teachers.push_back(t);
    }

    ~Department() {
        // Do NOT delete teachers - they exist independently
        cout << "Department destroyed, but teachers still exist" << endl;
    }
};

int main() {
    Teacher* t1 = new Teacher("Prof. Smith");
    Teacher* t2 = new Teacher("Prof. Jones");

    {
        Department dept("Computer Science");
        dept.addTeacher(t1);
        dept.addTeacher(t2);
    }  // Department destroyed, but teachers still exist

    cout << t1->getName() << endl;  // Still accessible

    delete t1;
    delete t2;
}
```

### 3. Composition (HAS-A - Strong)
The child cannot exist without the parent. If parent is destroyed, child is destroyed too.

```cpp
class Room {
private:
    string name;
    int area;

public:
    Room(string n, int a) : name(n), area(a) {}

    void display() {
        cout << name << ": " << area << " sq ft" << endl;
    }
};

class House {
private:
    string address;
    vector<Room> rooms;  // Objects themselves - strong ownership

public:
    House(string addr) : address(addr) {
        // Create rooms as part of the house
        rooms.push_back(Room("Living Room", 200));
        rooms.push_back(Room("Bedroom", 150));
        rooms.push_back(Room("Kitchen", 120));
    }

    void showRooms() {
        cout << "House at " << address << endl;
        for (auto& room : rooms) {
            room.display();
        }
    }

    ~House() {
        cout << "House destroyed - all rooms destroyed too" << endl;
        // Rooms automatically destroyed
    }
};

int main() {
    {
        House myHouse("123 Main St");
        myHouse.showRooms();
    }  // House destroyed - Rooms cannot exist without House
}
```

### 4. Inheritance (IS-A)

```cpp
class Vehicle {
protected:
    string brand;

public:
    Vehicle(string b) : brand(b) {}

    virtual void start() {
        cout << brand << " starting" << endl;
    }
};

class Car : public Vehicle {  // Car IS-A Vehicle
private:
    int numDoors;

public:
    Car(string b, int doors) : Vehicle(b), numDoors(doors) {}

    void start() override {
        cout << brand << " car with " << numDoors << " doors starting" << endl;
    }
};
```

**Relationship Summary**:

| Relationship | Dependency | Lifetime | Example |
|-------------|-----------|----------|---------|
| Association | Weakest | Independent | Teacher uses Student |
| Aggregation | Weak | Independent | Department has Teachers |
| Composition | Strong | Dependent | House has Rooms |
| Inheritance | Strongest | N/A | Car is a Vehicle |

---

## SOLID Principles

### S - Single Responsibility Principle (SRP)

**Rule**: A class should have **one and only one reason to change**.

**Meaning**: A class must focus on a **single task**. Combining multiple responsibilities creates coupling and makes maintenance harder.

**Bad Example** (Multiple responsibilities):
```cpp
class Report {
private:
    string content;

public:
    void generate() {
        // Generate report logic
        content = "Report data...";
    }

    void saveToFile() {  // Storage responsibility - WRONG!
        // File I/O logic
        ofstream file("report.txt");
        file << content;
        file.close();
    }

    void sendEmail() {  // Email responsibility - WRONG!
        // Email sending logic
    }
};
```
**Problem**: `Report` class has 3 reasons to change:
1. Report generation algorithm changes
2. Storage mechanism changes (file → database)
3. Email sending changes

**Good Example** (Split responsibilities):
```cpp
class Report {
private:
    string content;

public:
    void generate() {
        content = "Report data...";
    }

    string getContent() const {
        return content;
    }
};

class ReportSaver {
public:
    void saveToFile(const Report& report) {
        ofstream file("report.txt");
        file << report.getContent();
        file.close();
    }
};

class EmailService {
public:
    void sendReport(const Report& report) {
        // Email sending logic
    }
};
```
**Benefits**: Each class has **one reason to change**, easier to test and maintain.

### O - Open/Closed Principle (OCP)

**Rule**: Software entities should be **open for extension** but **closed for modification**.

**Meaning**: You should be able to **add new features without modifying existing code**, typically achieved using inheritance or interfaces.

**Bad Example** (Must modify for new features):
```cpp
class AreaCalculator {
public:
    double area(Shape* s) {
        if (Circle* c = dynamic_cast<Circle*>(s)) {
            return 3.14159 * c->radius * c->radius;
        }
        if (Square* q = dynamic_cast<Square*>(s)) {
            return q->side * q->side;
        }
        // Adding Triangle? Must MODIFY this function! ❌
        // if (Triangle* t = dynamic_cast<Triangle*>(s)) { ... }
    }
};
```
**Problem**: Every time you add a new shape, you must modify `AreaCalculator`.

**Good Example** (Extend without modifying):
```cpp
class Shape {
public:
    virtual double area() = 0;  // Pure virtual function
    virtual ~Shape() {}
};

class Circle : public Shape {
private:
    double radius;

public:
    Circle(double r) : radius(r) {}

    double area() override {
        return 3.14159 * radius * radius;
    }
};

class Square : public Shape {
private:
    double side;

public:
    Square(double s) : side(s) {}

    double area() override {
        return side * side;
    }
};

// Adding new shape? Just extend Shape - no modification needed!
class Triangle : public Shape {
private:
    double base, height;

public:
    Triangle(double b, double h) : base(b), height(h) {}

    double area() override {
        return 0.5 * base * height;
    }
};

// AreaCalculator never needs modification
class AreaCalculator {
public:
    double calculateArea(Shape& shape) {
        return shape.area();  // Works for any Shape subclass! ✓
    }
};
```
**Benefits**: You **extend behavior by adding new subclasses**, not editing existing code.

### L - Liskov Substitution Principle (LSP)

**Rule**: Objects of a derived class should be **usable in place of objects of the base class** without altering program correctness.

**Meaning**: **Subclass must not break base-class expectations**. If `Derived` inherits from `Base`, you should be able to use `Derived` wherever `Base` is expected.

**Violation Example** (Breaks LSP):
```cpp
class Bird {
public:
    virtual void fly() {
        cout << "Flying" << endl;
    }
};

class Ostrich : public Bird {
public:
    void fly() override {
        throw runtime_error("Ostriches can't fly!");  // Violates LSP! ❌
    }
};

void makeBirdFly(Bird& bird) {
    bird.fly();  // Will CRASH if bird is an Ostrich!
}

int main() {
    Bird* sparrow = new Bird();
    Bird* ostrich = new Ostrich();

    makeBirdFly(*sparrow);  // Works fine
    makeBirdFly(*ostrich);  // CRASH! Violates LSP
}
```
**Problem**: `Ostrich` **is a** `Bird`, but cannot fly → violates LSP. Replacing `Bird` with `Ostrich` breaks the program.

**Correct Approach** (Follows LSP):
```cpp
class Bird {
public:
    virtual void move() = 0;  // Generic movement
    virtual ~Bird() {}
};

class FlyingBird : public Bird {
public:
    void move() override {
        cout << "Flying" << endl;
    }
};

class Ostrich : public Bird {  // Separate hierarchy
public:
    void move() override {
        cout << "Running" << endl;  // Ostriches run, not fly
    }
};

void makeBirdMove(Bird& bird) {
    bird.move();  // Works for ALL birds! ✓
}

int main() {
    Bird* sparrow = new FlyingBird();
    Bird* ostrich = new Ostrich();

    makeBirdMove(*sparrow);  // Output: Flying
    makeBirdMove(*ostrich);  // Output: Running (no crash!)
}
```
**Benefits**: Any `Bird` subclass can be used safely without breaking expectations.

### I - Interface Segregation Principle (ISP)

**Rule**: Clients should not be **forced to depend on interfaces they do not use**.

**Meaning**: Create **small, focused interfaces** instead of large "fat" interfaces.

**Bad Example** (Fat interface):
```cpp
class IMachine {
public:
    virtual void print() = 0;
    virtual void scan() = 0;
    virtual void fax() = 0;
    virtual ~IMachine() {}
};

class SimplePrinter : public IMachine {
public:
    void print() override {
        cout << "Printing..." << endl;
    }

    void scan() override {
        // Simple printer can't scan!
        throw runtime_error("Not supported");  // Forced to implement! ❌
    }

    void fax() override {
        // Simple printer can't fax!
        throw runtime_error("Not supported");  // Forced to implement! ❌
    }
};
```
**Problem**: A simple printer is **forced to implement** `scan()` and `fax()` even though it doesn't support them.

**Good Example** (Segregated interfaces):
```cpp
class IPrinter {
public:
    virtual void print() = 0;
    virtual ~IPrinter() {}
};

class IScanner {
public:
    virtual void scan() = 0;
    virtual ~IScanner() {}
};

class IFax {
public:
    virtual void fax() = 0;
    virtual ~IFax() {}
};

// Simple printer - implements only what it needs
class SimplePrinter : public IPrinter {
public:
    void print() override {
        cout << "Printing..." << endl;
    }
};

// Multi-function printer - implements all interfaces
class MultiFunctionPrinter : public IPrinter, public IScanner, public IFax {
public:
    void print() override {
        cout << "Printing..." << endl;
    }

    void scan() override {
        cout << "Scanning..." << endl;
    }

    void fax() override {
        cout << "Faxing..." << endl;
    }
};
```
**Benefits**: Classes only implement what they **actually need**. No dummy implementations!

### D - Dependency Inversion Principle (DIP)

**Rule**:
1. High-level modules should **not depend** on low-level modules.
2. Both should depend on **abstractions**.

**Meaning**: Use **interfaces instead of concrete classes**; avoids tight coupling.

**Bad Example** (Direct dependency):
```cpp
class MySQL {
public:
    void connect() {
        cout << "Connecting to MySQL..." << endl;
    }
};

class Application {
private:
    MySQL db;  // Directly depends on MySQL implementation! ❌

public:
    void start() {
        db.connect();
    }
};
```
**Problem**: `Application` is **tightly coupled** to `MySQL`. If you want to switch to PostgreSQL, you must **modify** `Application`.

**Good Example** (Depend on abstraction):
```cpp
// Abstraction (interface)
class IDatabase {
public:
    virtual void connect() = 0;
    virtual ~IDatabase() {}
};

// Low-level module
class MySQL : public IDatabase {
public:
    void connect() override {
        cout << "Connecting to MySQL..." << endl;
    }
};

// Low-level module
class PostgreSQL : public IDatabase {
public:
    void connect() override {
        cout << "Connecting to PostgreSQL..." << endl;
    }
};

// High-level module
class Application {
private:
    IDatabase* db;  // Depends on abstraction! ✓

public:
    Application(IDatabase* database) : db(database) {}

    void start() {
        db->connect();
    }
};

int main() {
    // Can easily switch databases without modifying Application
    IDatabase* mysql = new MySQL();
    Application app1(mysql);
    app1.start();  // Output: Connecting to MySQL...

    IDatabase* postgres = new PostgreSQL();
    Application app2(postgres);
    app2.start();  // Output: Connecting to PostgreSQL...

    delete mysql;
    delete postgres;
}
```
**Benefits**: You can **replace MySQL with PostgreSQL** without modifying the `Application` logic!

---

### SOLID Principles Summary Table

| Principle | Meaning | Key Takeaway |
|-----------|---------|--------------|
| **SRP** | One class = one responsibility | A class should have only **one reason to change** |
| **OCP** | Open for extension, closed for modification | **Extend behavior** without modifying existing code |
| **LSP** | Subclasses must behave like base class | Derived classes should be **substitutable** for base classes |
| **ISP** | Prefer small, specific interfaces | Don't force classes to implement **unused methods** |
| **DIP** | Depend on abstractions, not implementations | Use **interfaces**, not concrete classes |

**Interview Tip**: SOLID principles promote **maintainability, scalability, and testability** in OOP design!

---

## Common Interview Questions

### 1. Explain the difference between Abstraction and Encapsulation
**Answer**:
- **Abstraction**: Hiding complexity by showing only essential features (WHAT an object does). Achieved through abstract classes and interfaces.
- **Encapsulation**: Hiding data by bundling it with methods and restricting access (HOW data is protected). Achieved through access modifiers.

Example: A TV remote (abstraction - you see only buttons, not internal circuits) vs. making those circuits private (encapsulation).

### 2. What is function overloading vs function overriding?
**Answer**:
- **Overloading** (Compile-time polymorphism): Same function name, different parameters (number, type, or order) in the same or different scope
- **Overriding** (Runtime polymorphism): Derived class redefines base class's virtual function with same signature

### 3. Can you override a private or static method?
**Answer**:
- **Private methods**: No, they are not inherited, so cannot be overridden
- **Static methods**: No, they belong to the class, not objects. They are resolved at compile-time (no polymorphism)

### 4. What is the diamond problem and how is it solved?
**Answer**: Occurs in multiple inheritance when a class inherits from two classes that have a common ancestor, creating ambiguity.

**Solution in C++**: Virtual inheritance - ensures only one copy of the base class exists in the inheritance hierarchy.

### 5. What is composition vs inheritance? When to use each?
**Answer**:
- **Inheritance** (IS-A): Dog IS-A Animal. Use when there's a clear hierarchical relationship.
- **Composition** (HAS-A): Car HAS-A Engine. Use when you want to use functionality of another class.

**Prefer composition over inheritance** for flexibility and to avoid tight coupling.

### 6. What is virtual destructor and why is it needed?
**Answer**: When you delete a derived class object through a base class pointer, without a virtual destructor, only the base class destructor is called, causing memory leaks.

```cpp
class Base {
public:
    ~Base() { /* cleanup */ }  // NOT virtual - PROBLEM!
};

class Derived : public Base {
private:
    int* data;
public:
    Derived() { data = new int[100]; }
    ~Derived() { delete[] data; }  // Never called if Base destructor is not virtual!
};

Base* ptr = new Derived();
delete ptr;  // Only Base destructor called - MEMORY LEAK!
```

**Solution**: Always make base class destructor virtual when using polymorphism.

### 7. What is a pure virtual function?
**Answer**: A virtual function that has no implementation and is declared with `= 0`. Classes with pure virtual functions are abstract and cannot be instantiated.

### 8. Difference between struct and class in C++?
**Answer**:
- **struct**: Members are public by default
- **class**: Members are private by default

Both can have constructors, destructors, inheritance, etc.

### 9. What is constructor chaining?
**Answer**: Calling one constructor from another constructor in the same class.

```cpp
class Student {
private:
    string name;
    int age;

public:
    Student() : Student("Unknown", 0) {  // Delegate to parameterized constructor
    }

    Student(string n, int a) : name(n), age(a) {
    }
};
```

### 10. Can constructor be virtual? Can destructor be virtual?
**Answer**:
- **Constructor**: NO. Object doesn't exist yet, so vtable pointer can't be set.
- **Destructor**: YES, and should be virtual in base classes for proper cleanup.

### 11. What is the 'this' pointer?
**Answer**: A hidden pointer available in non-static member functions that points to the object for which the function is called.

```cpp
class MyClass {
private:
    int value;

public:
    void setValue(int value) {
        this->value = value;  // Distinguish between parameter and member
    }

    MyClass& returnThis() {
        return *this;  // Return reference to current object
    }
};
```

### 12. What is object slicing?
**Answer**: When a derived class object is assigned to a base class object, the derived class-specific data is "sliced off."

```cpp
class Base {
    int x;
};

class Derived : public Base {
    int y;  // This will be lost!
};

Derived d;
Base b = d;  // Object slicing - y is lost!
```

---

## Design Patterns

### 1. Singleton Pattern
Ensures only one instance of a class exists.

```cpp
class Singleton {
private:
    static Singleton* instance;

    // Private constructor
    Singleton() {
        cout << "Singleton created" << endl;
    }

public:
    // Delete copy constructor and assignment
    Singleton(const Singleton&) = delete;
    Singleton& operator=(const Singleton&) = delete;

    static Singleton* getInstance() {
        if (instance == nullptr) {
            instance = new Singleton();
        }
        return instance;
    }
};

// Initialize static member
Singleton* Singleton::instance = nullptr;

int main() {
    Singleton* s1 = Singleton::getInstance();
    Singleton* s2 = Singleton::getInstance();

    cout << (s1 == s2) << endl;  // True - same instance
}
```

### 2. Factory Pattern
Creates objects without specifying exact class.

```cpp
class Animal {
public:
    virtual void speak() = 0;
    virtual ~Animal() {}
};

class Dog : public Animal {
public:
    void speak() override {
        cout << "Woof!" << endl;
    }
};

class Cat : public Animal {
public:
    void speak() override {
        cout << "Meow!" << endl;
    }
};

class AnimalFactory {
public:
    static Animal* createAnimal(string type) {
        if (type == "dog") {
            return new Dog();
        } else if (type == "cat") {
            return new Cat();
        }
        return nullptr;
    }
};

int main() {
    Animal* animal = AnimalFactory::createAnimal("dog");
    animal->speak();  // Woof!
    delete animal;
}
```

### 3. Observer Pattern
One-to-many dependency between objects.

```cpp
#include <vector>
#include <algorithm>

class Observer {
public:
    virtual void update(string message) = 0;
    virtual ~Observer() {}
};

class Subject {
private:
    vector<Observer*> observers;

public:
    void attach(Observer* observer) {
        observers.push_back(observer);
    }

    void detach(Observer* observer) {
        observers.erase(remove(observers.begin(), observers.end(), observer), observers.end());
    }

    void notify(string message) {
        for (auto observer : observers) {
            observer->update(message);
        }
    }
};

class ConcreteObserver : public Observer {
private:
    string name;

public:
    ConcreteObserver(string n) : name(n) {}

    void update(string message) override {
        cout << name << " received: " << message << endl;
    }
};

int main() {
    Subject subject;

    ConcreteObserver obs1("Observer1");
    ConcreteObserver obs2("Observer2");

    subject.attach(&obs1);
    subject.attach(&obs2);

    subject.notify("Hello Observers!");
}
```

---

## Practical Examples

### Example 1: Banking System

```cpp
#include <iostream>
#include <string>
#include <map>
using namespace std;

class Account {
protected:
    string accountNumber;
    double balance;

public:
    Account(string accNum, double bal) : accountNumber(accNum), balance(bal) {}

    virtual void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
            cout << "Deposited: $" << amount << endl;
        }
    }

    virtual bool withdraw(double amount) = 0;  // Pure virtual

    double getBalance() const {
        return balance;
    }

    string getAccountNumber() const {
        return accountNumber;
    }

    virtual ~Account() {}
};

class SavingsAccount : public Account {
private:
    double interestRate;

public:
    SavingsAccount(string accNum, double bal, double rate)
        : Account(accNum, bal), interestRate(rate) {}

    bool withdraw(double amount) override {
        if (amount > 0 && amount <= balance) {
            balance -= amount;
            cout << "Withdrawn: $" << amount << endl;
            return true;
        }
        cout << "Insufficient funds!" << endl;
        return false;
    }

    void addInterest() {
        double interest = balance * interestRate / 100;
        balance += interest;
        cout << "Interest added: $" << interest << endl;
    }
};

class CheckingAccount : public Account {
private:
    double overdraftLimit;

public:
    CheckingAccount(string accNum, double bal, double limit)
        : Account(accNum, bal), overdraftLimit(limit) {}

    bool withdraw(double amount) override {
        if (amount > 0 && (balance + overdraftLimit) >= amount) {
            balance -= amount;
            cout << "Withdrawn: $" << amount << endl;
            return true;
        }
        cout << "Overdraft limit exceeded!" << endl;
        return false;
    }
};

class Bank {
private:
    map<string, Account*> accounts;

public:
    void addAccount(Account* account) {
        accounts[account->getAccountNumber()] = account;
    }

    Account* getAccount(string accNum) {
        return accounts[accNum];
    }

    ~Bank() {
        for (auto& pair : accounts) {
            delete pair.second;
        }
    }
};

int main() {
    Bank bank;

    SavingsAccount* savings = new SavingsAccount("SAV001", 1000, 5.0);
    CheckingAccount* checking = new CheckingAccount("CHK001", 500, 200);

    bank.addAccount(savings);
    bank.addAccount(checking);

    savings->deposit(500);
    savings->addInterest();
    cout << "Savings balance: $" << savings->getBalance() << endl;

    checking->withdraw(600);  // Uses overdraft
    cout << "Checking balance: $" << checking->getBalance() << endl;

    return 0;
}
```

### Example 2: Vehicle Management System

```cpp
#include <iostream>
#include <vector>
using namespace std;

// Interface
class Drivable {
public:
    virtual void drive() = 0;
    virtual ~Drivable() {}
};

// Another interface
class Fuelable {
public:
    virtual void refuel(double liters) = 0;
    virtual ~Fuelable() {}
};

// Abstract base class
class Vehicle {
protected:
    string brand;
    string model;
    int year;

public:
    Vehicle(string b, string m, int y) : brand(b), model(m), year(y) {}

    virtual void displayInfo() {
        cout << year << " " << brand << " " << model << endl;
    }

    virtual double calculateMaintenanceCost() = 0;

    virtual ~Vehicle() {}
};

class Car : public Vehicle, public Drivable, public Fuelable {
private:
    double fuelLevel;
    int numDoors;

public:
    Car(string b, string m, int y, int doors)
        : Vehicle(b, m, y), fuelLevel(0), numDoors(doors) {}

    void drive() override {
        if (fuelLevel > 0) {
            cout << "Driving the car..." << endl;
            fuelLevel -= 5;
        } else {
            cout << "No fuel!" << endl;
        }
    }

    void refuel(double liters) override {
        fuelLevel += liters;
        cout << "Refueled " << liters << " liters" << endl;
    }

    double calculateMaintenanceCost() override {
        return 500 + (numDoors * 50);
    }

    void displayInfo() override {
        Vehicle::displayInfo();
        cout << "Doors: " << numDoors << ", Fuel: " << fuelLevel << "L" << endl;
    }
};

class ElectricCar : public Vehicle, public Drivable {
private:
    double batteryLevel;

public:
    ElectricCar(string b, string m, int y)
        : Vehicle(b, m, y), batteryLevel(100) {}

    void drive() override {
        if (batteryLevel > 0) {
            cout << "Silently driving electric car..." << endl;
            batteryLevel -= 10;
        } else {
            cout << "Battery empty!" << endl;
        }
    }

    void charge() {
        batteryLevel = 100;
        cout << "Battery fully charged!" << endl;
    }

    double calculateMaintenanceCost() override {
        return 300;  // Electric cars have lower maintenance
    }

    void displayInfo() override {
        Vehicle::displayInfo();
        cout << "Battery: " << batteryLevel << "%" << endl;
    }
};

class Garage {
private:
    vector<Vehicle*> vehicles;

public:
    void addVehicle(Vehicle* v) {
        vehicles.push_back(v);
    }

    void showAllVehicles() {
        for (auto v : vehicles) {
            v->displayInfo();
            cout << "Maintenance cost: $" << v->calculateMaintenanceCost() << endl;
            cout << "---" << endl;
        }
    }

    ~Garage() {
        for (auto v : vehicles) {
            delete v;
        }
    }
};

int main() {
    Garage garage;

    Car* car1 = new Car("Toyota", "Camry", 2022, 4);
    ElectricCar* car2 = new ElectricCar("Tesla", "Model 3", 2023);

    garage.addVehicle(car1);
    garage.addVehicle(car2);

    car1->refuel(50);
    car1->drive();

    car2->drive();
    car2->charge();

    cout << "\n=== All Vehicles ===" << endl;
    garage.showAllVehicles();

    return 0;
}
```

---

## Key Takeaways for Interviews

### Must Know Concepts:
1. **Four Pillars**: Encapsulation, Inheritance, Polymorphism, Abstraction
2. **Virtual Functions**: Understand vtable and vptr mechanism
3. **Constructors**: Default, Parameterized, Copy, Move
4. **Copy Types**: Deep copy vs Shallow copy
5. **Relationships**: Association, Aggregation, Composition, Inheritance
6. **SOLID Principles**: All 5 principles with examples
7. **Diamond Problem**: Virtual inheritance solution
8. **Design Patterns**: Singleton, Factory, Observer

### Common Mistakes to Avoid:
- Forgetting virtual destructor in base classes
- Not understanding the difference between compile-time and runtime polymorphism
- Confusing aggregation with composition
- Not knowing when to use abstract classes vs interfaces
- Shallow copying objects with dynamic memory

### Interview Strategy:
1. Start with a clear, concise definition
2. Give a simple code example
3. Explain real-world use cases
4. Discuss advantages and disadvantages
5. Compare with related concepts
6. Be ready to write code on the spot

### Practice Questions:
- Implement a class hierarchy with virtual functions
- Design a parking lot system (uses multiple OOP concepts)
- Explain polymorphism with code
- Solve the diamond problem
- Implement deep copy constructor
- Design a library management system
- Apply SOLID principles to refactor bad code

---
