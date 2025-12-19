# Memory Management in OOP

## Stack vs Heap **IMP**

### Stack Memory
- Automatic memory management
- LIFO (Last In, First Out) structure
- Fast allocation and deallocation
- Limited size
- Local variables and function parameters

```cpp
void function() {
    int x = 10;        // Stack allocation
    char arr[100];     // Stack allocation
    Student s;         // Stack allocation - constructor called
} // Automatic cleanup when scope ends
```

### Heap Memory **IMP**
- Dynamic memory allocation
- Manual memory management required
- Larger memory space available
- Slower allocation/deallocation
- Objects persist beyond scope

```cpp
void function() {
    int* ptr = new int(10);           // Heap allocation
    Student* s = new Student("John"); // Heap allocation
    
    // Manual cleanup required
    delete ptr;
    delete s;
}
```

### Stack vs Heap Comparison **IMP**

| Stack | Heap |
|-------|------|
| Fast access | Slower access |
| Automatic management | Manual management |
| Limited size | Large size |
| LIFO structure | Random access |
| No fragmentation | Fragmentation possible |
| Local scope | Global access |

## Dynamic Memory Allocation **IMP**

### new and delete Operators
- `new`: Allocates memory and calls constructor
- `delete`: Calls destructor and deallocates memory
- `new[]` and `delete[]` for arrays

```cpp
class Student {
private:
    string name;
    int age;
    
public:
    Student(string n, int a) : name(n), age(a) {
        cout << "Constructor called for " << name << endl;
    }
    
    ~Student() {
        cout << "Destructor called for " << name << endl;
    }
};

// Single object
Student* s1 = new Student("Alice", 20);
delete s1; // Calls destructor then deallocates

// Array of objects
Student* students = new Student[3]{
    Student("Bob", 21),
    Student("Carol", 22),
    Student("Dave", 23)
};
delete[] students; // Calls destructors for all objects
```

### Memory Allocation Process **IMP**
1. **new operator**: 
   - Allocates memory using `operator new`
   - Calls constructor
   - Returns pointer to object

2. **delete operator**:
   - Calls destructor
   - Deallocates memory using `operator delete`

```cpp
// What happens internally
Student* s = new Student("John", 20);
// 1. operator new(sizeof(Student)) - allocate memory
// 2. Student::Student("John", 20) - call constructor
// 3. return pointer

delete s;
// 1. s->~Student() - call destructor
// 2. operator delete(s) - deallocate memory
```

## Memory Leaks and Prevention **IMP**

### Common Causes of Memory Leaks
- Forgetting to call `delete`
- Exception thrown before `delete`
- Early return from function
- Circular references

```cpp
// Memory leak examples
void memoryLeakExample() {
    Student* s = new Student("John", 20);
    
    if (someCondition) {
        return; // Memory leak! delete not called
    }
    
    delete s; // This might not be reached
}

// Exception safety issue
void riskyFunction() {
    Student* s = new Student("John", 20);
    
    riskyOperation(); // If this throws exception, delete not called
    
    delete s;
}
```

### Prevention Techniques **IMP**

#### RAII (Resource Acquisition Is Initialization)
- Acquire resources in constructor
- Release resources in destructor
- Automatic cleanup when object goes out of scope

```cpp
class StudentManager {
private:
    Student* student;
    
public:
    StudentManager(string name, int age) {
        student = new Student(name, age);
    }
    
    ~StudentManager() {
        delete student; // Automatic cleanup
    }
    
    // Prevent copying to avoid double deletion
    StudentManager(const StudentManager&) = delete;
    StudentManager& operator=(const StudentManager&) = delete;
};

void safeFunction() {
    StudentManager manager("John", 20);
    
    riskyOperation(); // Even if exception thrown, destructor called
    
} // manager destructor called automatically
```

## Smart Pointers **IMP**

### unique_ptr **IMP**
- Exclusive ownership of resource
- Cannot be copied, only moved
- Automatic cleanup when goes out of scope

```cpp
#include <memory>

void uniquePtrExample() {
    // Create unique_ptr
    unique_ptr<Student> s1 = make_unique<Student>("Alice", 20);
    
    // Transfer ownership
    unique_ptr<Student> s2 = move(s1);
    // s1 is now nullptr, s2 owns the object
    
    // Automatic cleanup when s2 goes out of scope
}

class StudentManager {
private:
    unique_ptr<Student> student;
    
public:
    StudentManager(string name, int age) 
        : student(make_unique<Student>(name, age)) {}
    
    // No need for explicit destructor
    // unique_ptr handles cleanup automatically
};
```

### shared_ptr **IMP**
- Shared ownership of resource
- Reference counting mechanism
- Object deleted when last shared_ptr destroyed

```cpp
void sharedPtrExample() {
    shared_ptr<Student> s1 = make_shared<Student>("Bob", 21);
    cout << "Reference count: " << s1.use_count() << endl; // 1
    
    {
        shared_ptr<Student> s2 = s1; // Copy, not move
        cout << "Reference count: " << s1.use_count() << endl; // 2
        
        shared_ptr<Student> s3 = s1;
        cout << "Reference count: " << s1.use_count() << endl; // 3
    } // s2 and s3 destroyed, reference count decreases
    
    cout << "Reference count: " << s1.use_count() << endl; // 1
} // s1 destroyed, object deleted
```

### weak_ptr **IMP**
- Non-owning reference to shared_ptr managed object
- Breaks circular references
- Can check if object still exists

```cpp
class Student;
class Course;

class Student {
public:
    string name;
    vector<weak_ptr<Course>> courses; // weak_ptr to break cycles
    
    Student(string n) : name(n) {}
};

class Course {
public:
    string title;
    vector<shared_ptr<Student>> students; // shared_ptr for ownership
    
    Course(string t) : title(t) {}
};

void weakPtrExample() {
    auto student = make_shared<Student>("Alice");
    auto course = make_shared<Course>("Math");
    
    // Create relationships
    student->courses.push_back(course);
    course->students.push_back(student);
    
    // Check if course still exists
    if (auto coursePtr = student->courses[0].lock()) {
        cout << "Course: " << coursePtr->title << endl;
    }
}
```

## Garbage Collection Concepts

### Reference Counting
- Count references to each object
- Delete object when count reaches zero
- Problem with circular references

### Mark and Sweep
- Mark all reachable objects
- Sweep and delete unmarked objects
- Handles circular references

### Generational Collection
- Objects divided by age
- Young objects collected more frequently
- Based on observation that most objects die young

## Key Interview Points **IMP**

### Memory Management Best Practices **IMP**
- Use RAII principle
- Prefer smart pointers over raw pointers
- Match every `new` with `delete`
- Use `new[]` with `delete[]`
- Initialize pointers to nullptr
- Set pointers to nullptr after deletion

### Smart Pointer Guidelines **IMP**
- Use `unique_ptr` by default
- Use `shared_ptr` when shared ownership needed
- Use `weak_ptr` to break circular references
- Prefer `make_unique` and `make_shared`
- Don't mix smart pointers with raw pointers

### Common Memory Issues **IMP**
- **Memory leaks**: Allocated memory not freed
- **Dangling pointers**: Pointers to deallocated memory
- **Double deletion**: Deleting same memory twice
- **Buffer overflow**: Writing beyond allocated memory
- **Use after free**: Accessing deallocated memory

### Interview Questions **IMP**
- Difference between stack and heap memory
- How to prevent memory leaks
- Smart pointer types and usage
- RAII principle explanation
- Memory allocation process in C++
- Circular reference problem and solution
- When to use each type of smart pointer
- Memory management in inheritance hierarchies

```cpp
// Memory management in inheritance
class Base {
public:
    virtual ~Base() { cout << "Base destructor"; }
};

class Derived : public Base {
public:
    ~Derived() { cout << "Derived destructor"; }
};

// Proper cleanup with virtual destructor
unique_ptr<Base> ptr = make_unique<Derived>();
// When ptr goes out of scope:
// 1. Derived destructor called
// 2. Base destructor called
// 3. Memory deallocated
```