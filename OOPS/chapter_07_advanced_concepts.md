# Advanced OOP Concepts

## Design Patterns **IMP**

### Creational Patterns

#### Singleton Pattern **IMP**
- Ensures only one instance of class exists
- Global access point to instance
- Lazy initialization possible

```cpp
class Singleton {
private:
    static Singleton* instance;
    Singleton() {} // Private constructor
    
public:
    static Singleton* getInstance() {
        if (instance == nullptr) {
            instance = new Singleton();
        }
        return instance;
    }
    
    void doSomething() {
        cout << "Singleton method called";
    }
    
    // Delete copy constructor and assignment operator
    Singleton(const Singleton&) = delete;
    Singleton& operator=(const Singleton&) = delete;
};

Singleton* Singleton::instance = nullptr;
```

#### Factory Pattern **IMP**
- Creates objects without specifying exact class
- Encapsulates object creation logic
- Returns objects through common interface

```cpp
class Animal {
public:
    virtual void makeSound() = 0;
    virtual ~Animal() {}
};

class Dog : public Animal {
public:
    void makeSound() override { cout << "Woof!"; }
};

class Cat : public Animal {
public:
    void makeSound() override { cout << "Meow!"; }
};

class AnimalFactory {
public:
    static Animal* createAnimal(string type) {
        if (type == "dog") return new Dog();
        if (type == "cat") return new Cat();
        return nullptr;
    }
};
```

#### Builder Pattern
- Constructs complex objects step by step
- Separates construction from representation
- Allows different representations

```cpp
class Computer {
private:
    string cpu, ram, storage;
    
public:
    void setCPU(string c) { cpu = c; }
    void setRAM(string r) { ram = r; }
    void setStorage(string s) { storage = s; }
    
    void display() {
        cout << "CPU: " << cpu << ", RAM: " << ram << ", Storage: " << storage;
    }
};

class ComputerBuilder {
private:
    Computer* computer;
    
public:
    ComputerBuilder() { computer = new Computer(); }
    
    ComputerBuilder* setCPU(string cpu) {
        computer->setCPU(cpu);
        return this;
    }
    
    ComputerBuilder* setRAM(string ram) {
        computer->setRAM(ram);
        return this;
    }
    
    ComputerBuilder* setStorage(string storage) {
        computer->setStorage(storage);
        return this;
    }
    
    Computer* build() { return computer; }
};
```

### Structural Patterns

#### Adapter Pattern **IMP**
- Allows incompatible interfaces to work together
- Wraps existing class with new interface
- Bridge between incompatible classes

```cpp
// Existing class with incompatible interface
class OldPrinter {
public:
    void oldPrint(string text) {
        cout << "Old printer: " << text;
    }
};

// Target interface
class ModernPrinter {
public:
    virtual void print(string text) = 0;
};

// Adapter class
class PrinterAdapter : public ModernPrinter {
private:
    OldPrinter* oldPrinter;
    
public:
    PrinterAdapter(OldPrinter* op) : oldPrinter(op) {}
    
    void print(string text) override {
        oldPrinter->oldPrint(text); // Adapt the interface
    }
};
```

#### Decorator Pattern
- Adds new functionality to objects dynamically
- Alternative to subclassing
- Wraps objects with additional behavior

```cpp
class Coffee {
public:
    virtual double cost() = 0;
    virtual string description() = 0;
    virtual ~Coffee() {}
};

class SimpleCoffee : public Coffee {
public:
    double cost() override { return 2.0; }
    string description() override { return "Simple coffee"; }
};

class CoffeeDecorator : public Coffee {
protected:
    Coffee* coffee;
    
public:
    CoffeeDecorator(Coffee* c) : coffee(c) {}
};

class MilkDecorator : public CoffeeDecorator {
public:
    MilkDecorator(Coffee* c) : CoffeeDecorator(c) {}
    
    double cost() override {
        return coffee->cost() + 0.5;
    }
    
    string description() override {
        return coffee->description() + " + milk";
    }
};
```

### Behavioral Patterns

#### Observer Pattern **IMP**
- Defines one-to-many dependency between objects
- Notifies multiple objects about state changes
- Loose coupling between subject and observers

```cpp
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
        for (Observer* observer : observers) {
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
```

#### Strategy Pattern **IMP**
- Defines family of algorithms
- Makes algorithms interchangeable
- Encapsulates algorithms in separate classes

```cpp
class SortStrategy {
public:
    virtual void sort(vector<int>& data) = 0;
    virtual ~SortStrategy() {}
};

class BubbleSort : public SortStrategy {
public:
    void sort(vector<int>& data) override {
        cout << "Sorting using bubble sort";
        // Bubble sort implementation
    }
};

class QuickSort : public SortStrategy {
public:
    void sort(vector<int>& data) override {
        cout << "Sorting using quick sort";
        // Quick sort implementation
    }
};

class Sorter {
private:
    SortStrategy* strategy;
    
public:
    void setStrategy(SortStrategy* s) { strategy = s; }
    
    void sort(vector<int>& data) {
        strategy->sort(data);
    }
};
```

## SOLID Principles **IMP**

### Single Responsibility Principle (SRP) **IMP**
- Class should have only one reason to change
- Each class should have single responsibility
- Promotes high cohesion

```cpp
// Violates SRP
class Employee {
public:
    void calculatePay() { /* calculate salary */ }
    void saveToDatabase() { /* database operations */ }
    void generateReport() { /* report generation */ }
};

// Follows SRP
class Employee {
public:
    void calculatePay() { /* calculate salary */ }
};

class EmployeeRepository {
public:
    void save(Employee& emp) { /* database operations */ }
};

class EmployeeReportGenerator {
public:
    void generateReport(Employee& emp) { /* report generation */ }
};
```

### Open/Closed Principle (OCP) **IMP**
- Open for extension, closed for modification
- Use inheritance and polymorphism
- Add new functionality without changing existing code

```cpp
class Shape {
public:
    virtual double area() = 0;
    virtual ~Shape() {}
};

class AreaCalculator {
public:
    double totalArea(vector<Shape*>& shapes) {
        double total = 0;
        for (Shape* shape : shapes) {
            total += shape->area(); // No modification needed for new shapes
        }
        return total;
    }
};
```

### Liskov Substitution Principle (LSP) **IMP**
- Derived classes must be substitutable for base classes
- Behavior should remain consistent
- Preconditions cannot be strengthened, postconditions cannot be weakened

```cpp
class Bird {
public:
    virtual void fly() { cout << "Flying"; }
};

// Violates LSP
class Penguin : public Bird {
public:
    void fly() override {
        throw runtime_error("Penguins can't fly!"); // Breaks substitutability
    }
};

// Better design
class Bird {
public:
    virtual void move() = 0;
};

class FlyingBird : public Bird {
public:
    virtual void fly() = 0;
    void move() override { fly(); }
};

class Penguin : public Bird {
public:
    void move() override { cout << "Swimming"; }
};
```

### Interface Segregation Principle (ISP) **IMP**
- Clients shouldn't depend on interfaces they don't use
- Many specific interfaces better than one general interface
- Avoid fat interfaces

```cpp
// Violates ISP
class Worker {
public:
    virtual void work() = 0;
    virtual void eat() = 0;
    virtual void sleep() = 0;
};

// Follows ISP
class Workable {
public:
    virtual void work() = 0;
};

class Eatable {
public:
    virtual void eat() = 0;
};

class Sleepable {
public:
    virtual void sleep() = 0;
};

class Human : public Workable, public Eatable, public Sleepable {
public:
    void work() override { cout << "Working"; }
    void eat() override { cout << "Eating"; }
    void sleep() override { cout << "Sleeping"; }
};

class Robot : public Workable {
public:
    void work() override { cout << "Working"; }
    // Robot doesn't need to eat or sleep
};
```

### Dependency Inversion Principle (DIP) **IMP**
- High-level modules shouldn't depend on low-level modules
- Both should depend on abstractions
- Abstractions shouldn't depend on details

```cpp
// Violates DIP
class MySQLDatabase {
public:
    void save(string data) { cout << "Saving to MySQL"; }
};

class UserService {
private:
    MySQLDatabase db; // Depends on concrete class
    
public:
    void saveUser(string userData) {
        db.save(userData);
    }
};

// Follows DIP
class Database {
public:
    virtual void save(string data) = 0;
    virtual ~Database() {}
};

class MySQLDatabase : public Database {
public:
    void save(string data) override { cout << "Saving to MySQL"; }
};

class UserService {
private:
    Database* db; // Depends on abstraction
    
public:
    UserService(Database* database) : db(database) {}
    
    void saveUser(string userData) {
        db->save(userData);
    }
};
```

## Key Interview Points **IMP**

### Design Pattern Categories **IMP**
- **Creational**: Object creation (Singleton, Factory, Builder)
- **Structural**: Object composition (Adapter, Decorator, Facade)
- **Behavioral**: Object interaction (Observer, Strategy, Command)

### SOLID Benefits **IMP**
- Maintainable code
- Extensible design
- Testable components
- Reduced coupling
- Increased cohesion

### Common Interview Questions **IMP**
- Explain Singleton pattern and its thread safety
- Difference between Factory and Abstract Factory
- Observer pattern implementation
- SOLID principles with examples
- When to use which design pattern
- Strategy vs State pattern
- Decorator vs Inheritance
- Dependency injection implementation