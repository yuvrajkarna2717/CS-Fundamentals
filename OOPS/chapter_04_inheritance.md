# Inheritance

## Types of Inheritance **IMP**

### Single Inheritance
- One derived class inherits from one base class
- Most common and simple form
- Forms linear hierarchy

```cpp
class Animal {
public:
    void eat() { cout << "Eating..."; }
};

class Dog : public Animal {
public:
    void bark() { cout << "Barking..."; }
};
```

### Multiple Inheritance **IMP**
- One derived class inherits from multiple base classes
- Supported in C++, not in Java
- Can lead to diamond problem

```cpp
class Flyable {
public:
    void fly() { cout << "Flying..."; }
};

class Swimmable {
public:
    void swim() { cout << "Swimming..."; }
};

class Duck : public Flyable, public Swimmable {
public:
    void quack() { cout << "Quacking..."; }
};
```

### Multilevel Inheritance
- Chain of inheritance (A -> B -> C)
- Derived class becomes base for another class
- Forms hierarchical structure

```cpp
class Animal {
public:
    void eat() { cout << "Eating..."; }
};

class Mammal : public Animal {
public:
    void breathe() { cout << "Breathing..."; }
};

class Dog : public Mammal {
public:
    void bark() { cout << "Barking..."; }
};
```

### Hierarchical Inheritance
- Multiple derived classes inherit from single base class
- Tree-like structure
- Common base functionality shared

```cpp
class Shape {
public:
    void draw() { cout << "Drawing shape..."; }
};

class Circle : public Shape {
public:
    void drawCircle() { cout << "Drawing circle..."; }
};

class Rectangle : public Shape {
public:
    void drawRectangle() { cout << "Drawing rectangle..."; }
};
```

### Hybrid Inheritance
- Combination of multiple inheritance types
- Most complex form
- Can involve diamond problem

## Inheritance Implementation

### Base and Derived Classes **IMP**
- **Base Class**: Parent class being inherited from
- **Derived Class**: Child class that inherits
- **Syntax**: `class Derived : access_specifier Base`

```cpp
class Base {
protected:
    int protectedVar;
private:
    int privateVar;
public:
    int publicVar;
};

class Derived : public Base {
    // Can access protectedVar and publicVar
    // Cannot access privateVar
};
```

### Access Specifiers in Inheritance **IMP**

#### Public Inheritance
- Public members remain public
- Protected members remain protected
- Private members not accessible

#### Protected Inheritance
- Public and protected members become protected
- Private members not accessible

#### Private Inheritance
- Public and protected members become private
- Private members not accessible

```cpp
class Base {
public:    int pub;
protected: int prot;
private:   int priv;
};

class PublicDerived : public Base {
    // pub is public
    // prot is protected
    // priv is not accessible
};

class ProtectedDerived : protected Base {
    // pub is protected
    // prot is protected
    // priv is not accessible
};

class PrivateDerived : private Base {
    // pub is private
    // prot is private
    // priv is not accessible
};
```

### Constructor Chaining **IMP**
- Base class constructor called first
- Derived class constructor called next
- Use initialization list to call specific base constructor

```cpp
class Base {
public:
    Base() { cout << "Base constructor"; }
    Base(int x) { cout << "Base parameterized constructor"; }
};

class Derived : public Base {
public:
    Derived() : Base() { cout << "Derived constructor"; }
    Derived(int x) : Base(x) { cout << "Derived parameterized constructor"; }
};
```

### Method Overriding **IMP**
- Redefining base class method in derived class
- Same function signature
- Runtime polymorphism with virtual functions

```cpp
class Animal {
public:
    virtual void makeSound() {
        cout << "Animal makes sound";
    }
};

class Dog : public Animal {
public:
    void makeSound() override {
        cout << "Dog barks";
    }
};
```

## Inheritance Issues

### Diamond Problem **IMP**
- Occurs in multiple inheritance
- Same base class inherited through multiple paths
- Ambiguity in member access

```cpp
class A {
public:
    void func() { cout << "A::func"; }
};

class B : public A { };
class C : public A { };

class D : public B, public C {
    // Ambiguous: which A::func to call?
    // D obj; obj.func(); // ERROR
};
```

### Virtual Inheritance **IMP**
- Solution to diamond problem
- Ensures single copy of base class
- Uses `virtual` keyword in inheritance

```cpp
class A {
public:
    void func() { cout << "A::func"; }
};

class B : virtual public A { };
class C : virtual public A { };

class D : public B, public C {
    // Now only one copy of A exists
    // D obj; obj.func(); // OK
};
```

### Access Control in Inheritance **IMP**
- Private members never inherited
- Protected members accessible in derived class
- Public inheritance maintains access levels
- Private/Protected inheritance changes access levels

## Key Interview Points **IMP**

### Is-A vs Has-A Relationship
- **Inheritance (Is-A)**: Dog is an Animal
- **Composition (Has-A)**: Car has an Engine
- Choose inheritance for "is-a" relationships

### Constructor/Destructor Order **IMP**
- **Construction**: Base first, then derived
- **Destruction**: Derived first, then base
- Virtual destructors needed for polymorphic classes

```cpp
class Base {
public:
    Base() { cout << "Base constructor\n"; }
    virtual ~Base() { cout << "Base destructor\n"; }
};

class Derived : public Base {
public:
    Derived() { cout << "Derived constructor\n"; }
    ~Derived() { cout << "Derived destructor\n"; }
};
```

### Function Hiding vs Overriding **IMP**
- **Hiding**: Same function name, different signature
- **Overriding**: Same function signature, virtual function
- Use `override` keyword for clarity

### Common Interview Questions **IMP**
- Types of inheritance with examples
- Diamond problem and virtual inheritance
- Constructor/destructor calling order
- Access specifiers in inheritance
- When to use inheritance vs composition
- Virtual functions and overriding
- Multiple inheritance advantages/disadvantages