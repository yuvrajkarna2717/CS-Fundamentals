# Abstraction

## Abstract Classes **IMP**

### Definition
- Classes that cannot be instantiated
- Contain at least one pure virtual function
- Used as base classes for inheritance
- Provide common interface for derived classes

### Pure Virtual Functions **IMP**
- Virtual functions with no implementation
- Declared using `= 0`
- Must be implemented by derived classes
- Make the class abstract

```cpp
class Shape {
protected:
    string color;
    
public:
    Shape(string c) : color(c) {}
    
    // Pure virtual functions
    virtual double area() = 0;
    virtual double perimeter() = 0;
    virtual void draw() = 0;
    
    // Regular function
    void setColor(string c) { color = c; }
    string getColor() { return color; }
    
    // Virtual destructor
    virtual ~Shape() {}
};
```

### Abstract Class Design **IMP**
- Define common interface
- Provide some concrete functionality
- Force derived classes to implement specific methods
- Cannot create objects of abstract class

```cpp
// Cannot do: Shape s; // ERROR - abstract class
// Can do: Shape* ptr = new Circle(5); // OK - pointer to derived object

class Circle : public Shape {
private:
    double radius;
    
public:
    Circle(double r, string c) : Shape(c), radius(r) {}
    
    // Must implement all pure virtual functions
    double area() override {
        return 3.14159 * radius * radius;
    }
    
    double perimeter() override {
        return 2 * 3.14159 * radius;
    }
    
    void draw() override {
        cout << "Drawing " << color << " circle";
    }
};
```

### Implementation Requirements
- All pure virtual functions must be implemented
- Can have mix of pure virtual and regular functions
- Derived class becomes concrete when all pure virtuals implemented
- Can have constructors and destructors

## Interfaces

### Interface Definition
- Pure abstract classes (all functions are pure virtual)
- No data members (except static const)
- Define contract for implementing classes
- Multiple inheritance possible

```cpp
// Interface example
class Drawable {
public:
    virtual void draw() = 0;
    virtual void resize(double factor) = 0;
    virtual ~Drawable() {}
};

class Movable {
public:
    virtual void move(int x, int y) = 0;
    virtual void rotate(double angle) = 0;
    virtual ~Movable() {}
};

// Class implementing multiple interfaces
class GraphicObject : public Drawable, public Movable {
private:
    int x, y;
    double angle;
    
public:
    // Implement Drawable interface
    void draw() override {
        cout << "Drawing graphic object";
    }
    
    void resize(double factor) override {
        cout << "Resizing by factor: " << factor;
    }
    
    // Implement Movable interface
    void move(int newX, int newY) override {
        x = newX;
        y = newY;
    }
    
    void rotate(double newAngle) override {
        angle = newAngle;
    }
};
```

### Multiple Interface Implementation
- Class can implement multiple interfaces
- Must implement all pure virtual functions
- Provides flexibility in design
- Avoids diamond problem issues

### Interface vs Abstract Class **IMP**

| Interface | Abstract Class |
|-----------|----------------|
| All methods pure virtual | Mix of pure virtual and concrete methods |
| No data members | Can have data members |
| Multiple inheritance safe | Diamond problem possible |
| Pure contract definition | Partial implementation possible |
| No constructors needed | Can have constructors |

```cpp
// Interface (pure abstract class)
class Serializable {
public:
    virtual string serialize() = 0;
    virtual void deserialize(string data) = 0;
    virtual ~Serializable() {}
};

// Abstract class (mixed)
class Document {
protected:
    string title;
    string content;
    
public:
    Document(string t) : title(t) {}
    
    // Concrete methods
    void setTitle(string t) { title = t; }
    string getTitle() { return title; }
    
    // Pure virtual methods
    virtual void save() = 0;
    virtual void load() = 0;
    
    virtual ~Document() {}
};
```

## Abstraction Benefits **IMP**

### Code Organization
- Clear separation of interface and implementation
- Hierarchical class structure
- Common base for related classes
- Enforced implementation contracts

### Maintainability
- Changes to implementation don't affect interface
- Easy to add new derived classes
- Consistent interface across implementations
- Reduced coupling between classes

### Polymorphism Support
- Base class pointers to derived objects
- Runtime method resolution
- Flexible and extensible design
- Plugin-like architecture possible

```cpp
// Polymorphic usage
vector<Shape*> shapes;
shapes.push_back(new Circle(5, "red"));
shapes.push_back(new Rectangle(4, 6, "blue"));
shapes.push_back(new Triangle(3, 4, 5, "green"));

// Process all shapes uniformly
for (Shape* shape : shapes) {
    cout << "Area: " << shape->area() << endl;
    cout << "Perimeter: " << shape->perimeter() << endl;
    shape->draw();
    cout << "Color: " << shape->getColor() << endl;
}
```

## Design Patterns with Abstraction

### Template Method Pattern
- Abstract class defines algorithm skeleton
- Derived classes implement specific steps
- Common structure, variable implementation

```cpp
class DataProcessor {
public:
    // Template method
    void processData() {
        readData();
        processSpecific();
        writeData();
    }
    
protected:
    virtual void readData() = 0;
    virtual void processSpecific() = 0;
    virtual void writeData() = 0;
};

class CSVProcessor : public DataProcessor {
protected:
    void readData() override {
        cout << "Reading CSV data";
    }
    
    void processSpecific() override {
        cout << "Processing CSV format";
    }
    
    void writeData() override {
        cout << "Writing CSV data";
    }
};
```

### Strategy Pattern
- Abstract strategy interface
- Concrete strategy implementations
- Context uses strategy interface

## Key Interview Points **IMP**

### Abstraction vs Encapsulation **IMP**
- **Abstraction**: Hiding complexity, showing essential features
- **Encapsulation**: Bundling data and methods, controlling access
- Both work together for better design
- Abstraction focuses on "what", encapsulation on "how"

### When to Use Abstract Classes **IMP**
- Common functionality among related classes
- Partial implementation with enforced contracts
- Template method pattern implementation
- Hierarchical class relationships

### When to Use Interfaces **IMP**
- Pure contracts without implementation
- Multiple inheritance requirements
- Plugin architecture
- Loose coupling between components

### Common Interview Questions **IMP**
- Difference between abstract class and interface
- Pure virtual function concept
- When to use abstraction
- Abstract class vs concrete class
- Multiple interface implementation
- Template method pattern
- Abstraction benefits in OOP design
- Real-world examples of abstraction