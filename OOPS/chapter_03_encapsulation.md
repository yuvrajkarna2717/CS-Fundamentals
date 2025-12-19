# Encapsulation

## Data Hiding **IMP**

### Definition
- Bundling data and methods that operate on data within single unit
- Restricting direct access to object's internal state
- Controlling how data is accessed and modified

### Access Modifiers **IMP**

#### Private
- Accessible only within same class
- Most restrictive access level
- Used for sensitive data and internal methods

#### Protected
- Accessible within same package and subclasses
- Moderate access level
- Used for inheritance-related members

#### Public
- Accessible from anywhere
- Least restrictive access level
- Used for class interface methods

#### Default (No Access Specifier)
- Members are private by default in C++
- Classes are private by default
- Structs are public by default

### Access Modifier Comparison **IMP**
```
Modifier    | Same Class | Same Package | Subclass | Different Package
------------|------------|--------------|----------|------------------
private     |     ✓      |      ✗       |    ✗     |        ✗
default     |     ✓      |      ✓       |    ✗     |        ✗
protected   |     ✓      |      ✓       |    ✓     |        ✗
public      |     ✓      |      ✓       |    ✓     |        ✓
```

## Getter and Setter Methods **IMP**

### Purpose
- Provide controlled access to private variables
- Validate data before setting values
- Maintain data integrity
- Enable read-only or write-only properties

### Implementation Pattern
```cpp
class Student {
private:
    string name;
    int age;
    
public:
    // Getter method
    string getName() const {
        return name;
    }
    
    // Setter method with validation
    void setAge(int age) {
        if (age > 0 && age < 150) {
            this->age = age;
        }
    }
};
```

### Benefits of Getters/Setters **IMP**
- **Data Validation**: Check values before assignment
- **Data Transformation**: Modify data during get/set
- **Access Control**: Read-only or write-only properties
- **Debugging**: Add logging or breakpoints
- **Future Flexibility**: Change internal implementation

## Information Hiding Principles

### Principle of Least Privilege
- Give minimum access necessary
- Start with most restrictive access
- Gradually increase access if needed

### Interface vs Implementation **IMP**
- **Interface**: What class can do (public methods)
- **Implementation**: How class does it (private details)
- Hide implementation details from outside world

### Benefits of Information Hiding **IMP**
- **Security**: Prevents unauthorized access
- **Maintainability**: Internal changes don't affect clients
- **Modularity**: Clear separation of concerns
- **Debugging**: Easier to track data modifications
- **Code Reusability**: Well-defined interfaces

## Access Control Implementation

### Friend Functions and Classes **IMP**
- Special functions that can access private members
- Breaks encapsulation but provides flexibility
- Used for operator overloading and utility functions

```cpp
class Student {
private:
    string name;
    friend void displayName(Student s); // friend function
    friend class Teacher; // friend class
};

void displayName(Student s) {
    cout << s.name; // can access private member
}
```

### Access Control in C++
- No package concept like Java
- Uses namespaces for logical grouping
- Friend mechanism provides controlled access

## Encapsulation Best Practices **IMP**

### Design Guidelines
- Make instance variables private by default
- Provide public methods for necessary operations
- Use getters/setters judiciously (not for every field)
- Validate input in setter methods
- Consider immutable objects when possible

### Common Mistakes to Avoid **IMP**
- Making all fields public
- Providing getters/setters for every private field
- Returning mutable objects from getters
- Not validating input in setters

### Encapsulation vs Data Hiding **IMP**
- **Encapsulation**: Bundling data and methods together
- **Data Hiding**: Restricting access to internal data
- Data hiding is a subset of encapsulation
- Both work together to achieve information hiding

## Interview Questions **IMP**

### Common Topics
- Difference between encapsulation and data hiding
- Access modifier usage and visibility
- Getter/setter method benefits
- How encapsulation improves code maintainability
- Real-world examples of encapsulation

### Code Examples to Practice
- Implementing proper encapsulation in class design
- Access modifier scenarios
- Getter/setter with validation
- Breaking encapsulation examples

### Key Points to Remember **IMP**
- Encapsulation = Data + Methods in single unit
- Access modifiers control visibility
- Getters/setters provide controlled access
- Information hiding improves security and maintainability
- Balance between encapsulation and usability