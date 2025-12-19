# Classes and Objects

## Class Definition

### What is a Class? **IMP**
- Blueprint or template for creating objects
- Defines structure and behavior of objects
- Contains attributes (data) and methods (functions)
- Does not consume memory until instantiated

### Class Syntax and Structure
```cpp
class ClassName {
private:
    dataType attribute1;
    
public:
    // Constructor
    ClassName() { }
    
    // Methods
    returnType methodName() { }
    
    // Destructor
    ~ClassName() { }
};
```

### Class Members **IMP**
- **Attributes/Fields**: Store object state
- **Methods**: Define object behavior
- **Constructors**: Initialize objects
- **Static members**: Belong to class, not instance

### Class vs Object Distinction **IMP**
- **Class**: Template/blueprint (no memory allocation)
- **Object**: Instance of class (memory allocated)
- One class can create multiple objects
- Each object has its own copy of instance variables

## Object Creation

### Instantiation Process **IMP**
- Memory allocation on heap
- Constructor execution
- Reference assignment
- Object initialization

```cpp
// Stack allocation
ClassName obj;  // Constructor called automatically

// Heap allocation
ClassName* obj = new ClassName();  // Manual memory management
delete obj;  // Must delete manually
```

### Object Lifecycle **IMP**
1. **Creation**: `new` keyword allocates memory
2. **Usage**: Object methods and attributes accessed
3. **Destruction**: Garbage collection when no references

### Memory Allocation for Objects
- **Stack**: Stores object references
- **Heap**: Stores actual object data
- **Method Area**: Stores class metadata

## Constructor and Destructor

### Default Constructors **IMP**
- Provided by compiler if no constructor defined
- No parameters, no return type
- Initializes instance variables to default values

```cpp
class Student {
public:
    string name;
    int age;
    
    // Default constructor (implicit)
    // Student() { }
};
```

### Parameterized Constructors **IMP**
- Accept parameters to initialize object
- Can have multiple constructors (overloading)
- Must call using `new` keyword

```cpp
Student(string name, int age) {
    this->name = name;
    this->age = age;
}

// Or using initialization list (preferred)
Student(string name, int age) : name(name), age(age) { }
```

### Copy Constructors **IMP**
- Creates object by copying another object
- Not available in Java (manual implementation needed)
- Available in C++

```cpp
// C++ copy constructor
Student(const Student& other) {
    name = other.name;
    age = other.age;
}
```

### Constructor Chaining **IMP**
- One constructor calling another
- Use `this()` for same class
- Use `super()` for parent class

```cpp
Student() : Student("Unknown", 0) { } // delegating constructor (C++11)
```

### Destructor Functionality **IMP**
- Explicit destructors with `~ClassName()`
- Called automatically when object goes out of scope
- Used for cleanup: deallocate memory, close files, release resources
- Virtual destructor needed for polymorphic classes

```cpp
class Student {
public:
    Student() { cout << "Constructor called"; }
    ~Student() { cout << "Destructor called"; }
};
```

## Key Interview Points **IMP**

### Object Creation vs Class Loading
- **Class Loading**: When class first referenced
- **Object Creation**: When `new` keyword used
- Class loaded once, objects created multiple times

### this Keyword **IMP**
- References current object instance
- Used to resolve naming conflicts
- Cannot be used in static context

### static vs Instance Members **IMP**
- **Static**: Belongs to class, shared by all objects
- **Instance**: Belongs to individual objects
- Static methods cannot access instance variables directly

### Object Initialization Order **IMP**
1. Static variables and blocks
2. Instance variables
3. Constructor execution

### Common Interview Questions **IMP**
- Difference between class and object
- Constructor types and rules
- Object creation process
- Memory allocation for objects
- this keyword usage
- static vs non-static members