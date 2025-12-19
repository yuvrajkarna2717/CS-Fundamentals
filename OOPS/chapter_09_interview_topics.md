# Interview-Specific OOP Topics

## Method Overloading vs Overriding **IMP**

### Method Overloading **IMP**
- Same method name, different parameters
- Compile-time polymorphism
- Resolved at compile time
- Can have different return types

```cpp
class Calculator {
public:
    int add(int a, int b) {
        return a + b;
    }
    
    double add(double a, double b) {
        return a + b;
    }
    
    int add(int a, int b, int c) {
        return a + b + c;
    }
    
    // Different parameter types
    string add(string a, string b) {
        return a + b;
    }
};
```

### Method Overriding **IMP**
- Same method signature in derived class
- Runtime polymorphism
- Base method must be virtual
- Same return type (or covariant)

```cpp
class Animal {
public:
    virtual void makeSound() {
        cout << "Animal makes sound";
    }
    
    virtual Animal* clone() { // Covariant return type
        return new Animal();
    }
};

class Dog : public Animal {
public:
    void makeSound() override {
        cout << "Dog barks";
    }
    
    Dog* clone() override { // Covariant return type
        return new Dog();
    }
};
```

### Key Differences **IMP**

| Overloading | Overriding |
|-------------|------------|
| Same class | Different classes (inheritance) |
| Different parameters | Same signature |
| Compile-time | Runtime |
| No virtual keyword needed | Requires virtual |
| Can have different return types | Same return type (or covariant) |

## Static vs Dynamic Binding **IMP**

### Static Binding (Early Binding)
- Function call resolved at compile time
- Used for non-virtual functions
- Faster execution
- Based on pointer/reference type

```cpp
class Base {
public:
    void display() { // Non-virtual
        cout << "Base display";
    }
    
    virtual void show() {
        cout << "Base show";
    }
};

class Derived : public Base {
public:
    void display() { // Hiding, not overriding
        cout << "Derived display";
    }
    
    void show() override {
        cout << "Derived show";
    }
};

void bindingExample() {
    Base* ptr = new Derived();
    
    ptr->display(); // Static binding - calls Base::display()
    ptr->show();    // Dynamic binding - calls Derived::show()
}
```

### Dynamic Binding (Late Binding) **IMP**
- Function call resolved at runtime
- Used for virtual functions
- Slight performance overhead
- Based on actual object type

```cpp
void polymorphicBehavior(Base* obj) {
    obj->show(); // Dynamic binding - actual object's method called
}

int main() {
    Base* b = new Base();
    Base* d = new Derived();
    
    polymorphicBehavior(b); // Calls Base::show()
    polymorphicBehavior(d); // Calls Derived::show()
    
    return 0;
}
```

## Composition vs Inheritance **IMP**

### Inheritance (Is-A Relationship)
- "Derived class IS-A base class"
- Code reuse through inheritance
- Tight coupling between classes
- Compile-time relationship

```cpp
class Vehicle {
protected:
    string brand;
    int speed;
    
public:
    void start() { cout << "Vehicle started"; }
    void stop() { cout << "Vehicle stopped"; }
};

class Car : public Vehicle { // Car IS-A Vehicle
public:
    void drive() {
        start(); // Inherited method
        cout << "Car is driving";
    }
};
```

### Composition (Has-A Relationship) **IMP**
- "Class HAS-A component"
- Code reuse through object composition
- Loose coupling between classes
- Runtime relationship

```cpp
class Engine {
public:
    void start() { cout << "Engine started"; }
    void stop() { cout << "Engine stopped"; }
};

class Transmission {
public:
    void shiftGear() { cout << "Gear shifted"; }
};

class Car { // Car HAS-A Engine and Transmission
private:
    Engine engine;
    Transmission transmission;
    
public:
    void start() {
        engine.start(); // Delegation
    }
    
    void drive() {
        start();
        transmission.shiftGear();
        cout << "Car is driving";
    }
};
```

### When to Use Which **IMP**

| Use Inheritance When | Use Composition When |
|---------------------|---------------------|
| True "is-a" relationship | "has-a" or "uses-a" relationship |
| Need polymorphic behavior | Need flexibility in relationships |
| Shared interface required | Want to change behavior at runtime |
| Stable relationship | Relationship may change |

## Shallow vs Deep Copy **IMP**

### Shallow Copy
- Copies object's immediate members
- Pointers copied as addresses
- Multiple objects share same memory
- Default copy constructor behavior

```cpp
class Student {
private:
    string name;
    int* grades; // Pointer to dynamic array
    int numGrades;
    
public:
    Student(string n, int num) : name(n), numGrades(num) {
        grades = new int[numGrades];
        for (int i = 0; i < numGrades; i++) {
            grades[i] = 0;
        }
    }
    
    // Default copy constructor (shallow copy)
    // Student(const Student& other) : name(other.name), 
    //     grades(other.grades), numGrades(other.numGrades) {}
    
    ~Student() {
        delete[] grades;
    }
};

void shallowCopyProblem() {
    Student s1("Alice", 5);
    Student s2 = s1; // Shallow copy
    
    // Both s1 and s2 point to same grades array
    // Double deletion problem when destructors called
}
```

### Deep Copy **IMP**
- Copies object and all referenced objects
- Creates separate memory for pointers
- Each object has independent data
- Custom copy constructor needed

```cpp
class Student {
private:
    string name;
    int* grades;
    int numGrades;
    
public:
    Student(string n, int num) : name(n), numGrades(num) {
        grades = new int[numGrades];
        for (int i = 0; i < numGrades; i++) {
            grades[i] = 0;
        }
    }
    
    // Deep copy constructor
    Student(const Student& other) : name(other.name), numGrades(other.numGrades) {
        grades = new int[numGrades]; // Allocate new memory
        for (int i = 0; i < numGrades; i++) {
            grades[i] = other.grades[i]; // Copy values
        }
    }
    
    // Deep copy assignment operator
    Student& operator=(const Student& other) {
        if (this != &other) { // Self-assignment check
            delete[] grades; // Clean up existing memory
            
            name = other.name;
            numGrades = other.numGrades;
            grades = new int[numGrades];
            for (int i = 0; i < numGrades; i++) {
                grades[i] = other.grades[i];
            }
        }
        return *this;
    }
    
    ~Student() {
        delete[] grades;
    }
};
```

## Object Cloning **IMP**

### Clone Method Pattern
- Creates copy of object
- Can be shallow or deep clone
- Virtual clone method for polymorphic cloning

```cpp
class Cloneable {
public:
    virtual Cloneable* clone() const = 0;
    virtual ~Cloneable() {}
};

class Document : public Cloneable {
private:
    string title;
    string* content; // Dynamic content
    
public:
    Document(string t, string c) : title(t) {
        content = new string(c);
    }
    
    Document(const Document& other) : title(other.title) {
        content = new string(*other.content); // Deep copy
    }
    
    Document* clone() const override {
        return new Document(*this); // Uses copy constructor
    }
    
    ~Document() {
        delete content;
    }
};

void cloningExample() {
    Document original("Report", "Important data");
    Document* copy = original.clone(); // Deep copy created
    
    // original and copy are independent
    delete copy;
}
```

## Exception Handling in OOP **IMP**

### Exception Types
- Standard exceptions
- Custom exceptions
- Exception hierarchy

```cpp
#include <exception>
#include <stdexcept>

// Custom exception class
class InvalidAgeException : public std::exception {
private:
    string message;
    
public:
    InvalidAgeException(string msg) : message(msg) {}
    
    const char* what() const noexcept override {
        return message.c_str();
    }
};

class Student {
private:
    string name;
    int age;
    
public:
    void setAge(int a) {
        if (a < 0 || a > 150) {
            throw InvalidAgeException("Age must be between 0 and 150");
        }
        age = a;
    }
};
```

### Exception Handling Mechanisms **IMP**
- try-catch blocks
- Exception propagation
- RAII for exception safety

```cpp
void exceptionHandlingExample() {
    try {
        Student s;
        s.setAge(-5); // Throws exception
    }
    catch (const InvalidAgeException& e) {
        cout << "Custom exception: " << e.what() << endl;
    }
    catch (const std::exception& e) {
        cout << "Standard exception: " << e.what() << endl;
    }
    catch (...) {
        cout << "Unknown exception caught" << endl;
    }
}

// Exception-safe class using RAII
class SafeResource {
private:
    int* data;
    
public:
    SafeResource(int size) {
        data = new int[size];
        // If exception thrown here, destructor not called
        // But no memory allocated yet, so no leak
    }
    
    ~SafeResource() {
        delete[] data; // Always called for constructed objects
    }
    
    void riskyOperation() {
        // Even if exception thrown, destructor ensures cleanup
        throw std::runtime_error("Something went wrong");
    }
};
```

## Key Interview Questions **IMP**

### Fundamental Concepts **IMP**
- Explain the four pillars of OOP
- Difference between class and object
- What is polymorphism and its types?
- Explain inheritance and its types
- What is encapsulation and data hiding?
- Abstract class vs interface

### Advanced Topics **IMP**
- Virtual function working mechanism
- Constructor and destructor calling order
- Diamond problem and virtual inheritance
- SOLID principles with examples
- Design patterns (Singleton, Factory, Observer)
- Memory management and smart pointers

### Practical Scenarios **IMP**
- When to use composition over inheritance?
- How to prevent memory leaks?
- Exception handling best practices
- Thread safety in Singleton pattern
- Performance implications of virtual functions

### Code Analysis Questions **IMP**
```cpp
// What's the output?
class Base {
public:
    Base() { cout << "Base constructor\n"; }
    virtual ~Base() { cout << "Base destructor\n"; }
    virtual void func() { cout << "Base func\n"; }
};

class Derived : public Base {
public:
    Derived() { cout << "Derived constructor\n"; }
    ~Derived() { cout << "Derived destructor\n"; }
    void func() override { cout << "Derived func\n"; }
};

int main() {
    Base* ptr = new Derived();
    ptr->func();
    delete ptr;
    return 0;
}
```

### Problem-Solving Questions **IMP**
- Design a parking lot system using OOP
- Implement a library management system
- Create a shape hierarchy with area calculation
- Design a notification system using Observer pattern
- Implement a cache system with different eviction policies