# Polymorphism

## Compile-time Polymorphism **IMP**

### Function Overloading **IMP**
- Multiple functions with same name but different parameters
- Resolved at compile time
- Parameters must differ in type, number, or order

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
};
```

### Operator Overloading **IMP**
- Giving additional meanings to operators
- Allows user-defined types to use operators
- Cannot create new operators

```cpp
class Complex {
private:
    double real, imag;
    
public:
    Complex(double r = 0, double i = 0) : real(r), imag(i) {}
    
    // Operator overloading
    Complex operator+(const Complex& other) {
        return Complex(real + other.real, imag + other.imag);
    }
    
    // Friend function for << operator
    friend ostream& operator<<(ostream& os, const Complex& c) {
        os << c.real << " + " << c.imag << "i";
        return os;
    }
};
```

### Template Specialization
- Providing specific implementation for template
- Compile-time decision making
- Optimized code for specific types

```cpp
template<typename T>
class MyClass {
public:
    void func() { cout << "Generic template"; }
};

// Template specialization for int
template<>
class MyClass<int> {
public:
    void func() { cout << "Specialized for int"; }
};
```

## Runtime Polymorphism **IMP**

### Virtual Functions **IMP**
- Functions that can be overridden in derived classes
- Resolved at runtime using vtable
- Enables dynamic binding

```cpp
class Animal {
public:
    virtual void makeSound() {
        cout << "Animal makes sound";
    }
    
    virtual ~Animal() {} // Virtual destructor
};

class Dog : public Animal {
public:
    void makeSound() override {
        cout << "Dog barks";
    }
};

class Cat : public Animal {
public:
    void makeSound() override {
        cout << "Cat meows";
    }
};
```

### Pure Virtual Functions **IMP**
- Virtual functions with no implementation in base class
- Declared using `= 0`
- Makes class abstract

```cpp
class Shape {
public:
    virtual double area() = 0; // Pure virtual function
    virtual void draw() = 0;
    
    virtual ~Shape() {} // Virtual destructor
};

class Circle : public Shape {
private:
    double radius;
    
public:
    Circle(double r) : radius(r) {}
    
    double area() override {
        return 3.14159 * radius * radius;
    }
    
    void draw() override {
        cout << "Drawing circle";
    }
};
```

### Abstract Classes **IMP**
- Classes with at least one pure virtual function
- Cannot be instantiated
- Used as base classes for inheritance

```cpp
// Abstract class
class Vehicle {
protected:
    string brand;
    
public:
    Vehicle(string b) : brand(b) {}
    
    // Pure virtual functions
    virtual void start() = 0;
    virtual void stop() = 0;
    
    // Regular virtual function
    virtual void displayBrand() {
        cout << "Brand: " << brand;
    }
};

class Car : public Vehicle {
public:
    Car(string b) : Vehicle(b) {}
    
    void start() override {
        cout << "Car started";
    }
    
    void stop() override {
        cout << "Car stopped";
    }
};
```

### Dynamic Binding **IMP**
- Function call resolved at runtime
- Based on actual object type, not pointer type
- Achieved through virtual functions

```cpp
void makeAnimalSound(Animal* animal) {
    animal->makeSound(); // Dynamic binding
}

int main() {
    Animal* animals[] = {
        new Dog(),
        new Cat(),
        new Dog()
    };
    
    for (int i = 0; i < 3; i++) {
        makeAnimalSound(animals[i]); // Runtime decision
    }
    
    return 0;
}
```

## Polymorphism Implementation

### Virtual Function Tables (vtable) **IMP**
- Table of function pointers for each class
- Created at compile time
- Used for runtime function resolution

```cpp
// Conceptual vtable structure
class Animal {
    // vtable for Animal:
    // [0] -> Animal::makeSound
    // [1] -> Animal::~Animal
public:
    virtual void makeSound() { }
    virtual ~Animal() { }
};

class Dog : public Animal {
    // vtable for Dog:
    // [0] -> Dog::makeSound (overridden)
    // [1] -> Dog::~Dog
public:
    void makeSound() override { }
    ~Dog() { }
};
```

### Late Binding Mechanisms
- Function call resolved at runtime
- Overhead of vtable lookup
- Flexibility of polymorphic behavior

### Interface Implementation
- Pure abstract classes act as interfaces
- Multiple inheritance for interface implementation
- Contract for derived classes

```cpp
// Interface-like abstract class
class Drawable {
public:
    virtual void draw() = 0;
    virtual ~Drawable() {}
};

class Printable {
public:
    virtual void print() = 0;
    virtual ~Printable() {}
};

// Multiple interface implementation
class Document : public Drawable, public Printable {
public:
    void draw() override {
        cout << "Drawing document";
    }
    
    void print() override {
        cout << "Printing document";
    }
};
```

## Key Interview Points **IMP**

### Compile-time vs Runtime Polymorphism **IMP**
- **Compile-time**: Function/operator overloading, templates
- **Runtime**: Virtual functions, inheritance
- **Performance**: Compile-time faster, runtime more flexible

### Virtual Function Rules **IMP**
- Cannot be static
- Cannot be inline (usually)
- Constructors cannot be virtual
- Destructors should be virtual in base classes
- Virtual functions can be private

### Function Overriding Rules **IMP**
- Same function signature as base class
- Base function must be virtual
- Access specifier can be different
- Return type must be same or covariant

### Virtual Destructor Importance **IMP**
```cpp
class Base {
public:
    virtual ~Base() { cout << "Base destructor"; }
};

class Derived : public Base {
public:
    ~Derived() { cout << "Derived destructor"; }
};

// Without virtual destructor, only Base destructor called
Base* ptr = new Derived();
delete ptr; // Calls both destructors with virtual destructor
```

### Common Interview Questions **IMP**
- Difference between overloading and overriding
- Virtual function working mechanism
- Pure virtual functions and abstract classes
- Virtual destructor necessity
- Runtime vs compile-time polymorphism
- vtable concept and implementation
- When to use polymorphism
- Performance implications of virtual functions