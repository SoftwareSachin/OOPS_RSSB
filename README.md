# 🎯 OOP Zero to Hero — Exam Edition (Rajasthan Senior Computer Instructor)

> **THE definitive OOP sheet covering C++, Java, and Python.**
> Exam-pattern: MCQ + theory + output prediction + comparisons + numerical.
> Every OOP concept covered with code examples in all 3 languages.

---

## 📑 Table of Contents

**PART 1 — OOP FOUNDATIONS (1-12)**
1. What is OOP?
2. OOP vs Procedural Programming
3. Advantages of OOP
4. Disadvantages of OOP
5. Four Pillars of OOP
6. Object-Oriented Languages Comparison
7. Class vs Object
8. Object Properties (State, Behavior, Identity)
9. Message Passing
10. Dynamic Binding
11. Persistence
12. OOP Terminology Glossary

**PART 2 — CLASSES & OBJECTS (13-30)**
13. Class Definition (C++, Java, Python)
14. Object Creation / Instantiation
15. Members: Data + Methods
16. Access Modifiers: public, private, protected
17. Default Access Modifier per Language
18. Constructors — Types
19. Default Constructor
20. Parameterized Constructor
21. Copy Constructor (C++)
22. Constructor Overloading
23. Destructors (C++)
24. Finalize / __del__ / Garbage Collection
25. Static Members
26. this / self Pointer
27. Friend Functions (C++)
28. Inner Classes / Nested Classes
29. Anonymous Classes
30. Class Members vs Instance Members

**PART 3 — ENCAPSULATION (31-40)**
31. What is Encapsulation?
32. Data Hiding
33. Getters and Setters
34. Encapsulation Benefits
35. Access Specifier Comparison
36. Read-only / Write-only Properties
37. Information Hiding vs Encapsulation
38. Encapsulation in C++
39. Encapsulation in Java
40. Encapsulation in Python

**PART 4 — INHERITANCE (41-60)**
41. What is Inheritance?
42. Base Class vs Derived Class
43. IS-A Relationship
44. Single Inheritance
45. Multiple Inheritance
46. Multilevel Inheritance
47. Hierarchical Inheritance
48. Hybrid Inheritance
49. Diamond Problem
50. Virtual Inheritance (C++)
51. Inheritance Access Modes (public/private/protected)
52. Constructor Inheritance & Order
53. Destructor Order in Inheritance
54. super / parent Keyword
55. Method Resolution Order (MRO) Python
56. Inheritance in C++
57. Inheritance in Java
58. Inheritance in Python
59. Inheritance vs Composition
60. Final / Sealed Classes

**PART 5 — POLYMORPHISM (61-78)**
61. What is Polymorphism?
62. Types of Polymorphism
63. Compile-time Polymorphism (Static)
64. Runtime Polymorphism (Dynamic)
65. Function/Method Overloading
66. Function Overriding
67. Overloading vs Overriding
68. Virtual Functions (C++)
69. Pure Virtual Functions
70. VTable & VPointer
71. Dynamic Binding vs Static Binding
72. Operator Overloading (C++, Python)
73. Operator Overloading Rules
74. Polymorphism in Java
75. Polymorphism in Python (Duck Typing)
76. Method Hiding vs Overriding
77. Covariant Return Types
78. Polymorphism Examples

**PART 6 — ABSTRACTION (79-90)**
79. What is Abstraction?
80. Abstract Classes
81. Pure Virtual Functions (C++)
82. Abstract Methods (Java)
83. @abstractmethod (Python)
84. Interfaces (Java)
85. Interface vs Abstract Class
86. Multiple Interface Implementation
87. Default Methods in Interface (Java 8+)
88. Abstraction in C++
89. Abstraction in Java
90. Abstraction in Python

**PART 7 — CLASS RELATIONSHIPS (91-96)**
91. Association
92. Aggregation
93. Composition
94. Dependency
95. Generalization vs Specialization
96. UML Class Diagrams

**PART 8 — ADVANCED OOP (97-115)**
97. Templates (C++)
98. Generics (Java)
99. Exception Handling (try-catch-finally)
100. try-except in Python
101. Custom Exceptions
102. Namespaces (C++) / Packages (Java) / Modules (Python)
103. Static vs Non-Static Methods
104. Final Keyword
105. Const Keyword (C++)
106. Static Polymorphism
107. RAII (C++)
108. Smart Pointers (C++)
109. Garbage Collection
110. Memory Management
111. Reflection / Introspection
112. Decorators (Python)
113. Properties (Python @property)
114. Magic / Dunder Methods (Python)
115. Multiple Inheritance MRO

**PART 9 — DESIGN PATTERNS (116-122)**
116. What are Design Patterns?
117. Singleton Pattern
118. Factory Pattern
119. Observer Pattern
120. Iterator Pattern
121. Adapter Pattern
122. MVC Architecture

**PART 10 — EXAM PRACTICE (123-160)**
123. Quick Reference: All Languages
124. 150 Practice MCQs
125. Final Cheat Sheet

---

# 🔥 EXAM PATTERN ANALYSIS

**What this exam asks (NOT interview style):**
- ✅ "Which is NOT a feature of OOP?"
- ✅ "Output of polymorphism code"
- ✅ "Default constructor properties"
- ✅ "Diamond problem solved by?"
- ✅ "Access modifier scope"
- ✅ "Static vs instance differences"
- ✅ "Compile-time vs Runtime polymorphism"
- ✅ Pure virtual function syntax
- ✅ Interface vs Abstract class
- ✅ Multiple inheritance rules per language
- ❌ NOT: Write complete OOP system
- ❌ NOT: Design real-world system

---

# 1️⃣ OOP FOUNDATIONS

---

## 1. What is OOP?

**Object-Oriented Programming (OOP)** = a programming paradigm based on the concept of **"objects"** which contain data (attributes/fields) and code (methods/functions).

### Core Idea
Real-world entities → Software objects with state + behavior.

### Examples of OOP languages
- **Pure OOP**: Smalltalk, Eiffel
- **Hybrid OOP**: C++, Java, Python, C#, Ruby, JavaScript
- **Procedural (not OOP)**: C, Pascal, FORTRAN

### Key Note
- **Java**: Almost pure OOP (primitives exist but everything else is object)
- **Python**: Multi-paradigm (everything IS an object!)
- **C++**: Hybrid (supports both procedural + OOP)

---

## 2. OOP vs Procedural Programming

| Feature | Procedural (C) | OOP (C++/Java/Python) |
|---------|---------------|----------------------|
| **Approach** | Top-down | Bottom-up |
| **Focus** | Functions/procedures | Objects/data |
| **Data security** | Less (global data) | High (encapsulation) |
| **Code reusability** | Limited | High (inheritance) |
| **Real-world mapping** | Poor | Excellent |
| **Maintenance** | Hard for large code | Easier |
| **Examples** | C, Pascal | Java, C++, Python |

---

## 3. Advantages of OOP

1. **Modularity** — Code split into objects
2. **Reusability** — Inheritance enables reuse
3. **Encapsulation** — Data hiding for security
4. **Polymorphism** — Same interface, different implementations
5. **Abstraction** — Hide complexity, show essentials
6. **Maintainability** — Easier to debug and modify
7. **Real-world modeling** — Maps to natural entities
8. **Code organization** — Better structure
9. **Scalability** — Suited for large projects
10. **Data integrity** — Controlled access via getters/setters

---

## 4. Disadvantages of OOP

1. **Steeper learning curve**
2. **Larger program size** (more code initially)
3. **Slower execution** (overhead of method calls, vtable lookups)
4. **More memory usage**
5. **Not suitable for all problems** (some are better procedural)
6. **Over-engineering** risk

---

## 5. Four Pillars of OOP ⭐ EXAM CRITICAL!

```
┌─────────────────────────────────────────────────┐
│              FOUR PILLARS OF OOP                │
├─────────────────────────────────────────────────┤
│  1. ENCAPSULATION  → Data hiding & bundling     │
│  2. INHERITANCE    → IS-A relationship, reuse   │
│  3. POLYMORPHISM   → Many forms, same interface │
│  4. ABSTRACTION    → Hide implementation        │
└─────────────────────────────────────────────────┘
```

### Mnemonic: **"APIE"** — Abstraction, Polymorphism, Inheritance, Encapsulation

**Some sources** add a 5th pillar:
- **Modularity** or **Message Passing**

> **EXAM TIP**: 4 pillars is the standard answer. If 5 options, look for these 4.

---

## 6. Object-Oriented Languages Comparison

| Feature | C++ | Java | Python |
|---------|-----|------|--------|
| **Pure OOP** | No (hybrid) | Almost (primitives exist) | Yes (everything is object) |
| **Multiple inheritance** | ✅ Yes | ❌ Classes No, Interfaces Yes | ✅ Yes |
| **Operator overloading** | ✅ Yes | ❌ No (only `+` for String) | ✅ Yes |
| **Pointers** | ✅ Explicit | ❌ References | ❌ References |
| **Garbage Collection** | ❌ Manual | ✅ Automatic | ✅ Automatic |
| **Compilation** | Compiled | Compiled to bytecode | Interpreted |
| **Memory model** | Stack + heap | Heap (mostly) | Heap |
| **Friend keyword** | ✅ | ❌ | ❌ |
| **Virtual functions** | ✅ Explicit | All non-final by default | All by default |
| **Access modifiers** | public/private/protected | public/private/protected/default | _name / __name (convention) |
| **Static methods** | ✅ | ✅ | ✅ (@staticmethod) |
| **Abstract class** | Pure virtual | abstract keyword | ABC module |
| **Templates/Generics** | Templates | Generics (type erasure) | Duck typing |

---

## 7. Class vs Object — CRITICAL!

### Class
**A blueprint/template** for creating objects.

### Object
**An instance** of a class. A real entity in memory.

### Analogy
- **Class** = Architectural blueprint of a house
- **Object** = Actual house built from blueprint

### Code Examples

**C++:**
```cpp
class Car {
public:
    string brand;
    int year;
    void start() { cout << "Car started"; }
};

Car myCar;          // Object creation
myCar.brand = "BMW";
myCar.start();
```

**Java:**
```java
class Car {
    String brand;
    int year;
    void start() { System.out.println("Car started"); }
}

Car myCar = new Car();   // Object creation
myCar.brand = "BMW";
myCar.start();
```

**Python:**
```python
class Car:
    def __init__(self):
        self.brand = ""
        self.year = 0
    def start(self):
        print("Car started")

my_car = Car()           # Object creation
my_car.brand = "BMW"
my_car.start()
```

> **EXAM Q**: "Class is a ___ and Object is an ___."
> **Answer**: Blueprint / Instance

---

## 8. Object Properties

Every object has **3 properties**:

1. **State** — Data/attributes (e.g., car's color, speed)
2. **Behavior** — Methods/actions (e.g., start(), stop())
3. **Identity** — Unique reference (memory address)

### Example
```cpp
Car car1, car2;          // Two distinct objects
car1.brand = "BMW";      // car1's state
car2.brand = "Audi";     // car2's state
&car1 != &car2;          // Different identities
```

---

## 9. Message Passing

**Objects communicate via messages.** Calling a method = sending a message.

```cpp
obj.method(args);        // Sending message "method" with args to obj
```

### Components
- **Receiver** — the object receiving
- **Selector** — method name
- **Arguments** — parameters

---

## 10. Dynamic Binding

**Decision of which method to call is made at RUNTIME** (not compile-time).

### Static Binding (Early)
- Decision at compile time
- Faster
- Function overloading, normal functions

### Dynamic Binding (Late)
- Decision at runtime
- Slower (vtable lookup)
- Virtual functions, method overriding

```cpp
Animal* a = new Dog();
a->makeSound();    // Dynamic binding: calls Dog::makeSound() at runtime
```

---

## 11. Persistence

**Ability of object to exist beyond program execution.**

### Methods
- **Serialization** (Java Serializable, Python pickle, C++ binary I/O)
- **Database storage** (ORM frameworks)
- **File storage**

---

## 12. OOP Terminology Glossary

| Term | Definition |
|------|-----------|
| **Class** | Blueprint/template |
| **Object** | Instance of class |
| **Method** | Function inside class |
| **Field/Attribute** | Variable inside class |
| **Constructor** | Special method to create objects |
| **Destructor** | Special method when object destroyed |
| **Inheritance** | IS-A relationship |
| **Polymorphism** | Many forms, one interface |
| **Encapsulation** | Data + methods bundled |
| **Abstraction** | Hide implementation |
| **Overloading** | Same name, different params |
| **Overriding** | Redefine inherited method |
| **Virtual** | Function bound at runtime |
| **Abstract** | Has unimplemented methods |
| **Interface** | Pure abstract type |
| **Friend** | Non-member with access |
| **Static** | Class-level (not instance) |
| **this/self** | Reference to current object |
| **Super/parent** | Reference to base class |

---

# 2️⃣ CLASSES & OBJECTS

---

## 13. Class Definition

### C++
```cpp
class Student {
private:
    int id;
    string name;
public:
    Student(int i, string n) { id = i; name = n; }
    void display() { cout << id << " " << name; }
};
```

### Java
```java
class Student {
    private int id;
    private String name;
    
    public Student(int i, String n) {
        id = i;
        name = n;
    }
    public void display() {
        System.out.println(id + " " + name);
    }
}
```

### Python
```python
class Student:
    def __init__(self, id, name):
        self.id = id
        self.name = name
    
    def display(self):
        print(self.id, self.name)
```

---

## 14. Object Creation / Instantiation

| Language | Syntax |
|----------|--------|
| **C++** | `Student s(1, "Ram");` (stack) OR `Student* s = new Student(1, "Ram");` (heap) |
| **Java** | `Student s = new Student(1, "Ram");` (always heap) |
| **Python** | `s = Student(1, "Ram")` (always heap, no `new`) |

### Memory location
- **C++**: Stack OR Heap (your choice)
- **Java**: Always heap
- **Python**: Always heap

---

## 15. Members: Data + Methods

### Data Members
**Variables defined inside class.** Hold state of objects.

### Method Members
**Functions defined inside class.** Define behavior.

### Categories
- **Instance members** — unique per object
- **Static/Class members** — shared across all objects

---

## 16. Access Modifiers — EXAM CRITICAL!

### C++ / Java
| Modifier | Same Class | Subclass | Same Package | Other |
|----------|-----------|----------|--------------|-------|
| **public** | ✅ | ✅ | ✅ | ✅ |
| **protected** | ✅ | ✅ | ✅ (Java) | ❌ |
| **private** | ✅ | ❌ | ❌ | ❌ |
| **default (Java only)** | ✅ | ❌ | ✅ | ❌ |

### Python (Convention-based)
| Convention | Meaning |
|-----------|---------|
| `name` | Public |
| `_name` | Protected (convention) |
| `__name` | Private (name mangling) |
| `__name__` | Dunder (built-in) |

> Python doesn't enforce access, just by convention!

---

## 17. Default Access Modifier per Language

| Language | Class Default | Struct Default |
|----------|--------------|---------------|
| **C++** | private | public |
| **Java** | package-private (default) | N/A |
| **Python** | public (everything) | N/A |

> **EXAM Q**: In C++ class, default access is ___?
> **Answer**: private

---

## 18. Constructors — Types

**Constructor** = special method called automatically when object is created.

### Properties
1. Same name as class
2. No return type (not even void)
3. Called automatically on object creation
4. Can be overloaded
5. Cannot be inherited (constructor not inherited; called)
6. Cannot be virtual (C++) — except in some advanced cases
7. Cannot be static

### Types
- **Default constructor** (no parameters)
- **Parameterized constructor** (with parameters)
- **Copy constructor** (C++ only, copies from another object)
- **Move constructor** (C++11+)
- **Static constructor** (C# concept)

---

## 19. Default Constructor

**No-argument constructor.** Auto-generated if no constructors defined.

### C++
```cpp
class Box {
public:
    Box() { length = 0; }  // Default constructor
};
```

### Java
```java
class Box {
    public Box() {        // Default constructor
        length = 0;
    }
}
```

### Python
```python
class Box:
    def __init__(self):    # Default-like constructor
        self.length = 0
```

> **EXAM Q**: If no constructor is provided, compiler creates ___?
> **Answer**: Default constructor (with no parameters)

---

## 20. Parameterized Constructor

**Constructor that accepts arguments.**

### C++
```cpp
Box(int l, int b) { length = l; breadth = b; }
```

### Java
```java
Box(int l, int b) { length = l; breadth = b; }
```

### Python
```python
def __init__(self, l, b):
    self.length = l
    self.breadth = b
```

---

## 21. Copy Constructor (C++)

**Creates a new object from an existing object.**

```cpp
class Box {
    int length;
public:
    Box(int l) { length = l; }
    Box(const Box& other) {     // Copy constructor
        length = other.length;
    }
};

Box b1(10);
Box b2(b1);          // Copy constructor invoked!
Box b3 = b1;         // Also copy constructor!
```

### When called?
1. When object is initialized from another object
2. When object passed by value to function
3. When function returns object by value

### Java & Python equivalent
- **Java**: No direct copy constructor; use `clone()` or copy constructor manually
- **Python**: `copy.copy()` for shallow, `copy.deepcopy()` for deep

---

## 22. Constructor Overloading

**Multiple constructors with different parameters.**

```cpp
class Box {
public:
    Box() { length = 0; }            // Default
    Box(int l) { length = l; }       // Parameterized
    Box(int l, int b) { ... }        // Two-arg
};
```

> **EXAM Q**: Constructor overloading is example of ___ polymorphism?
> **Answer**: Compile-time / static

---

## 23. Destructors (C++)

**Special method called when object is destroyed.**

### Properties
1. Same name as class but prefixed with `~`
2. No return type
3. No parameters
4. Cannot be overloaded
5. Called automatically (when object goes out of scope or `delete` called)
6. Order: REVERSE of construction

```cpp
class Box {
public:
    Box() { cout << "Constructed"; }
    ~Box() { cout << "Destructed"; }   // Destructor
};
```

### Java / Python
- **Java**: No destructor. `finalize()` (deprecated) called by GC.
- **Python**: `__del__()` method (not guaranteed to be called).

> **EXAM Q**: Destructor in C++ is preceded by ___?
> **Answer**: Tilde `~`

---

## 24. Finalize / __del__ / Garbage Collection

| Language | Mechanism |
|----------|-----------|
| **C++** | Manual `delete` + destructor |
| **Java** | Automatic GC, `finalize()` (deprecated) |
| **Python** | Reference counting + GC, `__del__()` |

### Java GC types
- Serial GC, Parallel GC, CMS, G1, ZGC

---

## 25. Static Members

**Belong to CLASS, not instance.** Shared across all objects.

### C++
```cpp
class Counter {
public:
    static int count;      // Static data member
    static void show() { cout << count; }
};
int Counter::count = 0;   // Define outside class
```

### Java
```java
class Counter {
    static int count = 0;
    static void show() { System.out.println(count); }
}
```

### Python
```python
class Counter:
    count = 0    # Class variable (static)
    
    @staticmethod
    def show():
        print(Counter.count)
```

### Access
```cpp
Counter::count       // C++
Counter.count        // Java/Python
```

### Properties
- Initialized once
- Cannot access instance members directly
- Can be called without object

---

## 26. this / self Pointer

**Reference to current object.**

| Language | Keyword | Required? |
|----------|---------|-----------|
| **C++** | `this` | Optional |
| **Java** | `this` | Optional (sometimes required for clarity) |
| **Python** | `self` | **REQUIRED** as first parameter |

### Usage
```cpp
class Box {
    int length;
public:
    Box(int length) { this->length = length; }
};
```

```python
class Box:
    def __init__(self, length):
        self.length = length
```

---

## 27. Friend Functions (C++ Only!)

**Non-member functions that have access to private members.**

```cpp
class Box {
    int length;
    friend void display(Box b);
};

void display(Box b) {
    cout << b.length;    // Access private!
}
```

### Friend Class
```cpp
class Box {
    friend class Inspector;   // Inspector has full access
};
```

### Properties
- Breaks encapsulation (use carefully!)
- Not symmetric (A friend of B ≠ B friend of A)
- Not transitive (A friend B, B friend C ≠ A friend C)
- **NOT in Java or Python**

> **EXAM Q**: Friend function in C++ is ___?
> **Answer**: A non-member function with access to private/protected members.

---

## 28. Inner Classes / Nested Classes

**Class defined inside another class.**

### C++
```cpp
class Outer {
    class Inner { /* ... */ };
};
```

### Java
```java
class Outer {
    class Inner { }              // Inner class
    static class StaticInner { } // Static nested class
}
```

### Python
```python
class Outer:
    class Inner:
        pass
```

### Java has 4 types of nested classes:
1. **Static nested class** — like static member
2. **Inner class (non-static)** — has reference to outer
3. **Local class** — defined inside method
4. **Anonymous class** — no name, single-use

---

## 29. Anonymous Classes (Java)

**Class without a name, defined inline.**

```java
Runnable r = new Runnable() {
    public void run() {
        System.out.println("Running");
    }
};
```

### Modern alternative (Java 8+)
```java
Runnable r = () -> System.out.println("Running");  // Lambda
```

---

## 30. Class Members vs Instance Members

| Aspect | Class (Static) | Instance |
|--------|---------------|----------|
| **Belongs to** | Class itself | Object |
| **Created** | Once | Per object |
| **Memory** | Shared | Per object |
| **Access** | ClassName.member | object.member |
| **Modified by** | All objects see same value | Only that object |

---

# 3️⃣ ENCAPSULATION

---

## 31. What is Encapsulation?

**Wrapping data + methods together in a single unit (class).** Hiding internal state.

### Two parts
1. **Data hiding** (private fields)
2. **Bundling** (data + methods together)

### Real-world example
**TV Remote**: You see buttons (interface), but don't see internal circuit (data hidden).

---

## 32. Data Hiding

**Restricting direct access to internal data.** Achieved via `private` access modifier.

```cpp
class BankAccount {
private:
    double balance;       // HIDDEN!
public:
    void deposit(double amt) { balance += amt; }   // Controlled access
    double getBalance() { return balance; }
};
```

---

## 33. Getters and Setters

**Methods to read/modify private data.**

### Naming convention
- **Getter**: `getX()` returns X
- **Setter**: `setX(value)` sets X

```java
public class Person {
    private String name;
    
    public String getName() { return name; }
    public void setName(String n) { 
        if (n != null) name = n;     // Validation!
    }
}
```

### Python — uses @property decorator
```python
class Person:
    def __init__(self):
        self._name = ""
    
    @property
    def name(self):           # Getter
        return self._name
    
    @name.setter
    def name(self, value):    # Setter
        if value:
            self._name = value
```

---

## 34. Encapsulation Benefits

1. **Data security** — can't be modified directly
2. **Controlled access** — validation in setters
3. **Modularity** — internal changes don't affect external code
4. **Reusability** — bundled units
5. **Maintainability** — easier to debug
6. **Read-only / write-only** properties possible

---

## 35. Access Specifier Comparison

| Specifier | C++ | Java | Python |
|-----------|-----|------|--------|
| **public** | `public:` | `public` | (default) |
| **protected** | `protected:` | `protected` | `_name` (convention) |
| **private** | `private:` | `private` | `__name` (mangled) |
| **package** | N/A | (default, no keyword) | N/A |

---

## 36. Read-only / Write-only Properties

### Read-only
```java
public int getId() { return id; }  // Only getter, no setter
```

### Write-only (rare)
```java
public void setPassword(String p) { password = p; }  // Only setter
```

---

## 37. Information Hiding vs Encapsulation

- **Encapsulation** = bundling data + methods
- **Information hiding** = hiding implementation details

> They're related but NOT identical. Encapsulation is the mechanism; information hiding is the goal.

---

## 38. Encapsulation in C++

```cpp
class Account {
private:
    double balance;
public:
    Account() : balance(0) {}
    void deposit(double amt) {
        if (amt > 0) balance += amt;
    }
    double getBalance() const { return balance; }
};
```

---

## 39. Encapsulation in Java

```java
public class Account {
    private double balance = 0;
    
    public void deposit(double amt) {
        if (amt > 0) balance += amt;
    }
    public double getBalance() { return balance; }
}
```

---

## 40. Encapsulation in Python

```python
class Account:
    def __init__(self):
        self.__balance = 0    # Name mangled to _Account__balance
    
    def deposit(self, amt):
        if amt > 0:
            self.__balance += amt
    
    def get_balance(self):
        return self.__balance
```

### Name Mangling
`__name` becomes `_ClassName__name` to prevent accidental access.

---

# 4️⃣ INHERITANCE ⭐ EXAM HEAVY!

---

## 41. What is Inheritance?

**Mechanism where one class acquires properties of another class.**

### Terms
- **Base/Parent/Super class** — class being inherited from
- **Derived/Child/Sub class** — class that inherits

### Real-world
- Animal → Dog, Cat, Cow (all are Animals)
- Vehicle → Car, Bike, Truck

---

## 42. Base Class vs Derived Class

```cpp
class Animal {           // Base class
public:
    void eat() { ... }
};

class Dog : public Animal {   // Derived class
public:
    void bark() { ... }
};
```

Dog **inherits** `eat()` from Animal.

---

## 43. IS-A Relationship

Inheritance models **"IS-A"** relationship.
- A Dog IS-A Animal ✓
- A Car IS-A Vehicle ✓
- A Square IS-A Shape ✓

If it's NOT "IS-A", use composition (HAS-A).

---

## 44. Single Inheritance

**One derived class inherits from ONE base class.**

```
   Animal
     │
     ▼
   Dog
```

```cpp
class Animal { };
class Dog : public Animal { };
```

---

## 45. Multiple Inheritance

**One class inherits from MORE THAN ONE base class.**

```
   Animal    Pet
      \     /
       \   /
        Dog
```

```cpp
class Dog : public Animal, public Pet { };
```

### Language Support
| Language | Multiple Inheritance |
|----------|---------------------|
| **C++** | ✅ Yes |
| **Java** | ❌ NO (Classes); ✅ Yes (Interfaces) |
| **Python** | ✅ Yes |

> **EXAM Q**: Multiple inheritance is NOT supported by Java for ___?
> **Answer**: Classes (only interfaces support it).

---

## 46. Multilevel Inheritance

**Chain of inheritance.**

```
   Animal
     │
     ▼
   Dog
     │
     ▼
   Puppy
```

```cpp
class Animal { };
class Dog : public Animal { };
class Puppy : public Dog { };
```

---

## 47. Hierarchical Inheritance

**One base, multiple derived classes.**

```
        Animal
       /  |   \
      ▼   ▼    ▼
    Dog  Cat  Cow
```

```cpp
class Animal { };
class Dog : public Animal { };
class Cat : public Animal { };
class Cow : public Animal { };
```

---

## 48. Hybrid Inheritance

**Combination of two or more types** (e.g., multiple + multilevel).

```
    Animal
     /  \
    ▼    ▼
   Pet  Wild
     \  /
      ▼
     Dog
```

Can lead to **Diamond Problem!**

---

## 49. Diamond Problem ⭐

**Ambiguity when class inherits from two classes that share a common base.**

```
       A
      / \
     B   C
      \ /
       D
```

If both B and C inherit from A, and D inherits from both B and C, then D has 2 copies of A!

### C++ Solution: Virtual Inheritance
```cpp
class A { };
class B : virtual public A { };
class C : virtual public A { };
class D : public B, public C { };   // Only ONE copy of A!
```

### Java Solution
No multiple inheritance for classes! Use interfaces.

### Python Solution
**Method Resolution Order (MRO)** using C3 linearization.

```python
class A: pass
class B(A): pass
class C(A): pass
class D(B, C): pass

print(D.__mro__)
# Order: D, B, C, A, object
```

---

## 50. Virtual Inheritance (C++)

**Prevents duplicate base class instances in diamond.**

```cpp
class Base { int x; };
class Left : virtual public Base { };
class Right : virtual public Base { };
class Final : public Left, public Right { };

Final f;
f.x;    // No ambiguity! Single copy.
```

---

## 51. Inheritance Access Modes (C++)

```cpp
class Derived : <mode> Base { };
```

### Modes and effects

| Mode | public members of Base | protected | private |
|------|----------------------|-----------|---------|
| **public** | public | protected | inaccessible |
| **protected** | protected | protected | inaccessible |
| **private** | private | private | inaccessible |

### Default
- **C++ class**: `private` (rarely useful)
- **C++ struct**: `public`

> **EXAM Q**: Default inheritance access in C++ class is ___?
> **Answer**: private

---

## 52. Constructor Inheritance & Order

**Constructors are NOT inherited but ARE called.**

### Order of execution
1. **Base class constructor** (first!)
2. **Derived class constructor**

### Example
```cpp
class A {
public:
    A() { cout << "A "; }
};
class B : public A {
public:
    B() { cout << "B "; }
};

B obj;    // Output: "A B"
```

### Multiple Inheritance Order
**Order specified in class definition (left to right).**

```cpp
class D : public A, public B, public C { };
// Order: A, B, C, then D
```

---

## 53. Destructor Order in Inheritance

**REVERSE of constructor order.**

```cpp
class A { ~A() { cout << "~A "; } };
class B : public A { ~B() { cout << "~B "; } };

B obj;    // At end: "~B ~A"
```

---

## 54. super / parent Keyword

| Language | Keyword |
|----------|---------|
| **C++** | Use `BaseClass::method()` |
| **Java** | `super.method()` or `super()` |
| **Python** | `super().method()` |

### C++
```cpp
class Dog : public Animal {
public:
    void eat() {
        Animal::eat();   // Call parent's method
        cout << " Dog way";
    }
};
```

### Java
```java
class Dog extends Animal {
    void eat() {
        super.eat();      // Call parent's method
        System.out.println("Dog way");
    }
}
```

### Python
```python
class Dog(Animal):
    def eat(self):
        super().eat()
        print("Dog way")
```

---

## 55. Method Resolution Order (MRO) — Python ⭐

**Python's algorithm to determine method lookup order in multiple inheritance.**

Uses **C3 Linearization** algorithm.

```python
class A: pass
class B(A): pass
class C(A): pass
class D(B, C): pass

print(D.__mro__)
# (D, B, C, A, object)
```

### Rules
1. A class precedes its parents
2. Multiple parents: order they appear
3. Maintain monotonicity

---

## 56. Inheritance in C++

```cpp
class Animal {
public:
    void eat() { cout << "Eating"; }
};

class Dog : public Animal {
public:
    void bark() { cout << "Woof"; }
};

Dog d;
d.eat();    // Inherited
d.bark();   // Own
```

### Syntax
```cpp
class Child : <mode> Parent { };
```

---

## 57. Inheritance in Java

```java
class Animal {
    void eat() { System.out.println("Eating"); }
}

class Dog extends Animal {
    void bark() { System.out.println("Woof"); }
}

Dog d = new Dog();
d.eat();    // Inherited
```

### Keyword: `extends` (classes), `implements` (interfaces)

---

## 58. Inheritance in Python

```python
class Animal:
    def eat(self):
        print("Eating")

class Dog(Animal):
    def bark(self):
        print("Woof")

d = Dog()
d.eat()    # Inherited
```

### Multiple inheritance
```python
class Dog(Animal, Pet):
    pass
```

---

## 59. Inheritance vs Composition

| Aspect | Inheritance | Composition |
|--------|------------|-------------|
| **Relationship** | IS-A | HAS-A |
| **Coupling** | Tight | Loose |
| **Flexibility** | Less | More |
| **Code reuse** | Via base class | Via objects |
| **Example** | Dog IS-A Animal | Car HAS-A Engine |

### Composition Example
```cpp
class Engine { };
class Car {
    Engine engine;     // Composition (HAS-A)
};
```

> **Favor composition over inheritance** — modern design principle.

---

## 60. Final / Sealed Classes

**Cannot be inherited.**

| Language | Keyword |
|----------|---------|
| **C++** | `final` (C++11+) |
| **Java** | `final class` |
| **Python** | No built-in (use `@final` from typing) |
| **C#** | `sealed` |

```java
public final class String { }   // Cannot extend String
```

---

# 5️⃣ POLYMORPHISM ⭐ EXAM CRITICAL!

---

## 61. What is Polymorphism?

**Greek: "Poly" (many) + "Morph" (form) = many forms.**

**Same interface, different implementations.**

### Real-world
- `+` operator: adds integers, concatenates strings
- `area()` method: computes area for Circle, Square, Triangle differently

---

## 62. Types of Polymorphism

```
              Polymorphism
              /         \
             /           \
   Compile-time       Runtime
   (Static)         (Dynamic)
       |                 |
   Function/Op        Function
   Overloading        Overriding
                          |
                    Virtual functions
```

---

## 63. Compile-time Polymorphism (Static)

**Method to call is decided at COMPILE TIME.**

### Examples
1. **Function overloading**
2. **Operator overloading**
3. **Templates** (C++ generics)

### Faster (no runtime overhead)

---

## 64. Runtime Polymorphism (Dynamic)

**Method to call is decided at RUNTIME.**

### Achieved by
- **Function overriding**
- **Virtual functions** (C++)
- **Abstract methods** (Java)

### Slower (vtable lookup) but flexible

---

## 65. Function/Method Overloading

**Same name, DIFFERENT parameters (count or type).**

```cpp
int add(int a, int b) { return a + b; }
double add(double a, double b) { return a + b; }
int add(int a, int b, int c) { return a + b + c; }
```

### Java
```java
class Calculator {
    int add(int a, int b) { return a + b; }
    int add(int a, int b, int c) { return a + b + c; }
}
```

### Python
**Python does NOT support traditional overloading!**
- Latest definition wins (overwrites earlier)
- Use default args or `*args` instead

```python
def add(a, b, c=0):     # Effectively "overloaded"
    return a + b + c
```

> **EXAM Q**: Function overloading is example of ___?
> **Answer**: Compile-time / static polymorphism

---

## 66. Function Overriding

**Same name, same parameters, but in CHILD class.**

```cpp
class Animal {
public:
    virtual void sound() { cout << "Some sound"; }
};

class Dog : public Animal {
public:
    void sound() override { cout << "Woof"; }   // Overrides
};

Animal* a = new Dog();
a->sound();    // "Woof" — dynamic dispatch!
```

### Java
```java
@Override
void sound() { System.out.println("Woof"); }
```

### Python
```python
def sound(self):
    print("Woof")    # Overrides automatically
```

---

## 67. Overloading vs Overriding — ⭐ EXAM CRITICAL!

| Aspect | Overloading | Overriding |
|--------|------------|-----------|
| **Scope** | Same class | Different (parent-child) |
| **Parameters** | DIFFERENT | SAME |
| **Return type** | Can differ | Same (or covariant) |
| **Binding** | Compile-time | Runtime |
| **Inheritance** | Not required | Required |
| **Polymorphism** | Static | Dynamic |
| **Access modifier** | Anything | Same or less restrictive |
| **Python support** | Not native | Yes |
| **Operator overload** | C++/Python yes | N/A |

---

## 68. Virtual Functions (C++)

**Functions that can be OVERRIDDEN in derived classes.**

```cpp
class Animal {
public:
    virtual void sound() { cout << "Sound"; }
};

class Dog : public Animal {
public:
    void sound() override { cout << "Woof"; }
};

Animal* a = new Dog();
a->sound();    // "Woof" (dynamic dispatch via vtable)
```

### Without `virtual`
**Static binding** — calls Animal::sound() even if pointing to Dog!

### Properties
- Must be declared in base class
- Resolved at runtime
- Slower than non-virtual
- Cannot be `static` or `friend`

> **EXAM Q**: Virtual functions enable ___?
> **Answer**: Runtime polymorphism / dynamic binding

---

## 69. Pure Virtual Functions

**Virtual function with NO implementation.**

```cpp
class Shape {
public:
    virtual void draw() = 0;    // Pure virtual!
};
```

### Class with pure virtual = **Abstract Class**

### Properties
- Cannot instantiate Shape directly
- Derived classes MUST implement `draw()`

### Syntax: `= 0` makes it pure

---

## 70. VTable & VPointer

**Mechanism C++ uses for virtual function dispatch.**

### VTable (Virtual Table)
- Array of function pointers
- One per class with virtual functions

### VPointer (Virtual Pointer)
- Hidden pointer in each object
- Points to class's vtable

### Process
1. Object created → vptr set to class's vtable
2. Virtual function call → use vptr to look up in vtable
3. Correct override called

### Cost
- Extra memory: 1 pointer per object
- Slight runtime overhead per virtual call

---

## 71. Dynamic Binding vs Static Binding

| Aspect | Static (Early) | Dynamic (Late) |
|--------|---------------|----------------|
| **When decided** | Compile time | Runtime |
| **Speed** | Faster | Slower |
| **Examples** | Function overload | Virtual functions |
| **Memory** | Less | More (vtable) |
| **Flexibility** | Less | More |

---

## 72. Operator Overloading (C++, Python)

**Redefine operators for custom types.**

### C++
```cpp
class Complex {
    int real, imag;
public:
    Complex operator+(const Complex& c) {
        return Complex(real + c.real, imag + c.imag);
    }
};
```

### Python (using dunder methods)
```python
class Complex:
    def __init__(self, r, i):
        self.real = r
        self.imag = i
    
    def __add__(self, other):
        return Complex(self.real + other.real, self.imag + other.imag)
```

### Java
**Java does NOT support operator overloading** (except `+` for String).

---

## 73. Operator Overloading Rules (C++)

### Operators that CAN be overloaded
Most operators: `+`, `-`, `*`, `/`, `<`, `>`, `==`, `[]`, `()`, `<<`, `>>`, `=`, `->`, `++`, `--`, etc.

### Operators that CANNOT be overloaded
1. `.` (member access)
2. `::` (scope resolution)
3. `?:` (ternary)
4. `sizeof`
5. `.*`
6. `typeid`
7. `#` and `##` (preprocessor)

> **EXAM Q**: Which operator cannot be overloaded in C++?
> **Answer**: `::`, `.`, `?:`, `sizeof`

### Other Rules
1. Cannot create new operators
2. Cannot change precedence
3. Cannot change number of operands
4. Cannot overload for built-in types only

---

## 74. Polymorphism in Java

**All non-static, non-final, non-private methods are virtual by default!**

```java
class Animal {
    void sound() { System.out.println("Sound"); }
}

class Dog extends Animal {
    @Override
    void sound() { System.out.println("Woof"); }
}

Animal a = new Dog();
a.sound();    // "Woof" — runtime polymorphism
```

### Java has NO operator overloading (except `+` for String).

---

## 75. Polymorphism in Python (Duck Typing)

**"If it walks like a duck and quacks like a duck, it IS a duck."**

```python
class Duck:
    def sound(self):
        print("Quack")

class Dog:
    def sound(self):
        print("Woof")

def make_sound(animal):
    animal.sound()   # Works for ANY object with sound() method!

make_sound(Duck())   # Quack
make_sound(Dog())    # Woof
```

### Python doesn't require inheritance for polymorphism!

---

## 76. Method Hiding vs Overriding

### Method Hiding (Static methods, Java)
```java
class Parent {
    static void show() { System.out.println("Parent"); }
}
class Child extends Parent {
    static void show() { System.out.println("Child"); }  // HIDING
}
```

### Method Overriding (Instance methods)
```java
class Parent {
    void show() { System.out.println("Parent"); }
}
class Child extends Parent {
    @Override
    void show() { System.out.println("Child"); }  // OVERRIDING
}
```

### Key Difference
- **Hiding**: based on REFERENCE type
- **Overriding**: based on OBJECT type

---

## 77. Covariant Return Types

**Overridden method can return a SUBTYPE of original return type.**

```java
class Animal { }
class Dog extends Animal { }

class AnimalShelter {
    Animal getAnimal() { return new Animal(); }
}

class DogShelter extends AnimalShelter {
    @Override
    Dog getAnimal() { return new Dog(); }   // Covariant!
}
```

### Languages
- **Java**: Yes (since 1.5)
- **C++**: Yes
- **Python**: Yes (dynamic typing)

---

## 78. Polymorphism Examples

### Example 1: Shape Hierarchy
```cpp
class Shape {
public:
    virtual double area() = 0;
};

class Circle : public Shape {
    double r;
public:
    Circle(double radius) : r(radius) {}
    double area() override { return 3.14 * r * r; }
};

class Square : public Shape {
    double s;
public:
    Square(double side) : s(side) {}
    double area() override { return s * s; }
};

vector<Shape*> shapes;
shapes.push_back(new Circle(5));
shapes.push_back(new Square(4));
for (auto s : shapes) cout << s->area() << endl;
```

---

# 6️⃣ ABSTRACTION

---

## 79. What is Abstraction?

**Showing essential features, hiding complex implementation.**

### Real-world
- **Car**: Drive without knowing engine internals
- **Phone**: Make calls without knowing antenna physics

### Achieved by
1. **Abstract classes**
2. **Interfaces** (Java)
3. **Pure virtual functions** (C++)

---

## 80. Abstract Classes

**Class that cannot be instantiated.** Must be inherited.

### Properties
1. May have abstract methods
2. May have concrete methods
3. Cannot create object directly
4. Subclass must implement all abstract methods (or be abstract too)
5. Can have constructors (called by subclasses)
6. Can have member variables

---

## 81. Pure Virtual Functions (C++)

**Function declared but not defined in base class.**

```cpp
class Shape {
public:
    virtual void draw() = 0;     // Pure virtual
    virtual double area() = 0;
    void common() { ... }         // Concrete method allowed
};

// Shape s;        // ERROR! Cannot instantiate abstract class
```

### Make any class abstract by adding `= 0` to at least one virtual function.

---

## 82. Abstract Methods (Java)

```java
abstract class Shape {
    abstract void draw();         // Abstract method
    abstract double area();
    
    void common() { ... }         // Concrete OK
}

// Shape s = new Shape();    // ERROR!
```

### Rules
1. `abstract` keyword for class AND methods
2. Abstract method has no body
3. Class with abstract method MUST be abstract
4. Subclass must override all OR be abstract

---

## 83. @abstractmethod (Python)

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def draw(self):
        pass
    
    @abstractmethod
    def area(self):
        pass

# Shape()    # ERROR!
```

### Import from `abc` module — **A**bstract **B**ase **C**lass

---

## 84. Interfaces (Java)

**Pure abstract type with only abstract methods (pre-Java 8).**

```java
interface Drawable {
    void draw();        // Implicitly public abstract
    double area();
}

class Circle implements Drawable {
    public void draw() { ... }
    public double area() { return ...; }
}
```

### Properties
1. All methods abstract by default (pre-Java 8)
2. All fields `public static final` (constants)
3. Cannot have constructors
4. Class uses `implements` keyword
5. Class can implement MULTIPLE interfaces

### Java 8+ additions
- **Default methods** (with implementation)
- **Static methods**
- Java 9+: **Private methods**

---

## 85. Interface vs Abstract Class ⭐

| Feature | Interface | Abstract Class |
|---------|-----------|---------------|
| **Multiple inheritance** | Yes | No (in Java) |
| **Methods** | All abstract (pre-J8) | Can have concrete |
| **Variables** | public static final | Any |
| **Constructor** | NO | YES |
| **Access** | public methods | Any |
| **Inheritance** | implements | extends |
| **Speed** | Slower | Faster |
| **When to use** | Common behavior | Common state |

---

## 86. Multiple Interface Implementation

```java
interface Walks { void walk(); }
interface Swims { void swim(); }

class Duck implements Walks, Swims {
    public void walk() { ... }
    public void swim() { ... }
}
```

> **EXAM Q**: Java allows multiple inheritance through ___?
> **Answer**: Interfaces

---

## 87. Default Methods in Interface (Java 8+)

```java
interface Drawable {
    void draw();
    
    default void show() {           // Default method with body!
        System.out.println("Showing");
    }
}
```

### Solves "interface evolution" problem.

---

## 88. Abstraction in C++

```cpp
class Vehicle {
public:
    virtual void start() = 0;    // Pure virtual
    virtual void stop() = 0;
    void displayBrand() {        // Concrete
        cout << "Generic brand";
    }
};

class Car : public Vehicle {
public:
    void start() override { cout << "Car starting"; }
    void stop() override { cout << "Car stopping"; }
};
```

---

## 89. Abstraction in Java

```java
abstract class Vehicle {
    abstract void start();
    abstract void stop();
    
    void displayBrand() {
        System.out.println("Generic brand");
    }
}

class Car extends Vehicle {
    void start() { System.out.println("Car starting"); }
    void stop() { System.out.println("Car stopping"); }
}
```

---

## 90. Abstraction in Python

```python
from abc import ABC, abstractmethod

class Vehicle(ABC):
    @abstractmethod
    def start(self):
        pass
    
    @abstractmethod
    def stop(self):
        pass
    
    def display_brand(self):
        print("Generic brand")

class Car(Vehicle):
    def start(self):
        print("Car starting")
    def stop(self):
        print("Car stopping")
```

---

# 7️⃣ CLASS RELATIONSHIPS

---

## 91. Association

**General relationship between two classes.** Both objects can exist independently.

```
Student -------- Teacher
```

- Student has a teacher
- Teacher has students
- Both can exist independently

---

## 92. Aggregation

**"HAS-A" relationship with INDEPENDENT lifetimes.** Weaker than composition.

```cpp
class Department {
    vector<Professor*> profs;   // Doesn't own profs
};
```

If Department is destroyed, Professor objects still exist.

---

## 93. Composition

**"HAS-A" with DEPENDENT lifetime.** Stronger.

```cpp
class Car {
    Engine engine;    // Car OWNS engine
};
```

If Car is destroyed, Engine is destroyed.

### Aggregation vs Composition
- **Aggregation**: weak ownership (UML: empty diamond ◇)
- **Composition**: strong ownership (UML: filled diamond ♦)

---

## 94. Dependency

**A class USES another temporarily** (not stored as member).

```cpp
class Calculator {
public:
    int compute(Logger logger) {   // Calculator USES Logger
        logger.log("Computing");
    }
};
```

---

## 95. Generalization vs Specialization

- **Generalization**: extract common features → parent class
- **Specialization**: child class adds specific features

```
       Vehicle (generalized)
       /     \
   Car       Bike (specialized)
```

---

## 96. UML Class Diagrams

```
+-------------------+
|     Student       |
+-------------------+
| - id: int         |
| - name: String    |
+-------------------+
| + getId(): int    |
| + setName(String) |
+-------------------+
```

### Symbols
- `+` public
- `-` private
- `#` protected
- `~` package

### Relationships
- **Inheritance**: ◁───── (hollow arrow)
- **Composition**: ♦───── (filled diamond)
- **Aggregation**: ◇───── (empty diamond)
- **Association**: ────── (line)
- **Dependency**: - - - -> (dashed arrow)

---

# 8️⃣ ADVANCED OOP

---

## 97. Templates (C++)

**Generic programming.** Write code once for any type.

```cpp
template <typename T>
T add(T a, T b) {
    return a + b;
}

add(1, 2);          // int
add(1.5, 2.5);      // double
add("a", "b");      // string
```

### Class template
```cpp
template <typename T>
class Box {
    T value;
public:
    Box(T v) : value(v) {}
};

Box<int> b1(5);
Box<string> b2("hi");
```

---

## 98. Generics (Java)

**Like C++ templates but with type erasure.**

```java
class Box<T> {
    T value;
    public Box(T v) { value = v; }
    public T getValue() { return value; }
}

Box<Integer> b1 = new Box<>(5);
Box<String> b2 = new Box<>("hi");
```

### Type erasure
- Java erases generic types at runtime
- `Box<Integer>` and `Box<String>` are same class at runtime

---

## 99. Exception Handling (try-catch-finally)

### C++
```cpp
try {
    throw runtime_error("Error!");
}
catch (exception& e) {
    cout << e.what();
}
// No finally in C++ (use RAII)
```

### Java
```java
try {
    throw new RuntimeException("Error!");
}
catch (RuntimeException e) {
    System.out.println(e.getMessage());
}
finally {
    // Always executes
}
```

### Python
```python
try:
    raise Exception("Error!")
except Exception as e:
    print(e)
finally:
    pass
```

---

## 100. try-except in Python

```python
try:
    x = 10 / 0
except ZeroDivisionError:
    print("Can't divide by zero")
except Exception as e:
    print(f"Other error: {e}")
else:
    print("No error")    # Runs if no exception
finally:
    print("Cleanup")     # Always runs
```

---

## 101. Custom Exceptions

### C++
```cpp
class MyException : public exception {
public:
    const char* what() const noexcept override {
        return "Custom error";
    }
};
```

### Java
```java
class MyException extends Exception {
    public MyException(String msg) { super(msg); }
}
```

### Python
```python
class MyException(Exception):
    pass
```

---

## 102. Namespaces / Packages / Modules

| Concept | C++ | Java | Python |
|---------|-----|------|--------|
| **Name** | namespace | package | module/package |
| **Syntax** | `namespace N { }` | `package N;` | `import M` |

### C++
```cpp
namespace Math {
    int add(int a, int b);
}
Math::add(1, 2);
```

### Java
```java
package com.example.app;
import java.util.List;
```

### Python
```python
import math
from math import sqrt
```

---

## 103. Static vs Non-Static Methods

| Static | Non-Static (Instance) |
|--------|----------------------|
| Belongs to class | Belongs to object |
| Called via ClassName | Called via object |
| Cannot access instance members | Can access both |
| Cannot use this | Can use this |
| Cannot be overridden (Java) | Can be overridden |

---

## 104. Final Keyword (Java)

- **final variable**: Constant (cannot reassign)
- **final method**: Cannot be overridden
- **final class**: Cannot be inherited

```java
final int MAX = 100;
final class String { }    // Cannot extend
public final void show() { }   // Cannot override
```

---

## 105. Const Keyword (C++)

- **const variable**: Cannot modify
- **const method**: Cannot modify object state
- **const parameter**: Cannot modify parameter
- **const return**: Cannot modify return

```cpp
class Box {
    int length;
public:
    int getLength() const { return length; }  // const method
};
```

---

## 106. Static Polymorphism

**Achieved via templates or function overloading.** Same as compile-time polymorphism.

```cpp
template<typename T>
T max(T a, T b) {
    return (a > b) ? a : b;
}
```

---

## 107. RAII (C++)

**Resource Acquisition Is Initialization.**

Acquire resource in constructor, release in destructor.

```cpp
class FileHandle {
    FILE* f;
public:
    FileHandle(const char* name) { f = fopen(name, "r"); }
    ~FileHandle() { if (f) fclose(f); }
};
```

**Java/Python equivalent**: try-with-resources / `with` statement.

---

## 108. Smart Pointers (C++)

**Automatic memory management.**

### Types
- `unique_ptr` — single owner
- `shared_ptr` — reference counted
- `weak_ptr` — weak reference (no count)
- `auto_ptr` — deprecated

```cpp
unique_ptr<int> p(new int(5));
shared_ptr<int> sp = make_shared<int>(10);
```

---

## 109. Garbage Collection

| Language | GC |
|----------|-----|
| **C++** | Manual (no GC; smart pointers help) |
| **Java** | Automatic (multiple GC algorithms) |
| **Python** | Reference counting + cycle detection |

---

## 110. Memory Management

| Aspect | C++ | Java | Python |
|--------|-----|------|--------|
| **Stack** | Yes | Methods only | Internal |
| **Heap** | `new` / `delete` | `new` / GC | All objects |
| **Manual** | Yes | No | No |
| **Leaks possible** | Yes | Rare | Rare (cycles) |

---

## 111. Reflection / Introspection

**Inspect class structure at runtime.**

### Java
```java
Class<?> cls = obj.getClass();
Method[] methods = cls.getMethods();
```

### Python
```python
type(obj)
dir(obj)
vars(obj)
isinstance(obj, Class)
```

### C++
Limited (RTTI: `typeid`, `dynamic_cast`)

---

## 112. Decorators (Python)

**Function that modifies another function.**

```python
def my_decorator(func):
    def wrapper():
        print("Before")
        func()
        print("After")
    return wrapper

@my_decorator
def hello():
    print("Hello")

hello()
# Output:
# Before
# Hello
# After
```

### Built-in decorators
- `@staticmethod`
- `@classmethod`
- `@property`
- `@abstractmethod`

---

## 113. Properties (Python @property)

**Getter/setter via decorators.**

```python
class Person:
    def __init__(self, name):
        self._name = name
    
    @property
    def name(self):
        return self._name
    
    @name.setter
    def name(self, value):
        if not value: raise ValueError()
        self._name = value
    
    @name.deleter
    def name(self):
        del self._name

p = Person("Ram")
print(p.name)        # Uses getter
p.name = "Sham"      # Uses setter
del p.name           # Uses deleter
```

---

## 114. Magic / Dunder Methods (Python)

**Double-underscore methods.**

| Method | Purpose |
|--------|---------|
| `__init__` | Constructor |
| `__del__` | Destructor |
| `__str__` | String representation |
| `__repr__` | Developer representation |
| `__add__` | + operator |
| `__sub__` | - operator |
| `__mul__` | * operator |
| `__eq__` | == operator |
| `__lt__` | < operator |
| `__len__` | len() function |
| `__getitem__` | obj[key] |
| `__setitem__` | obj[key] = val |
| `__iter__` | for loop |
| `__call__` | obj() callable |

### Example
```python
class Point:
    def __init__(self, x, y):
        self.x = x; self.y = y
    
    def __add__(self, other):
        return Point(self.x + other.x, self.y + other.y)
    
    def __str__(self):
        return f"({self.x}, {self.y})"

p1 = Point(1, 2)
p2 = Point(3, 4)
p3 = p1 + p2          # Uses __add__
print(p3)             # Uses __str__ → "(4, 6)"
```

---

## 115. Multiple Inheritance MRO (Python)

**Method Resolution Order using C3 linearization.**

```python
class A:
    def hello(self): print("A")

class B(A):
    def hello(self): print("B")

class C(A):
    def hello(self): print("C")

class D(B, C):
    pass

d = D()
d.hello()             # Prints "B"
print(D.__mro__)      # (D, B, C, A, object)
```

---

# 9️⃣ DESIGN PATTERNS

---

## 116. What are Design Patterns?

**Reusable solutions to common software design problems.**

### Categories (Gang of Four)
1. **Creational** — Object creation (Singleton, Factory, Builder)
2. **Structural** — Class composition (Adapter, Decorator, Facade)
3. **Behavioral** — Object interaction (Observer, Strategy, Iterator)

---

## 117. Singleton Pattern

**Ensure only ONE instance of class exists.**

### C++
```cpp
class Singleton {
private:
    Singleton() { }
    static Singleton* instance;
public:
    static Singleton* getInstance() {
        if (!instance)
            instance = new Singleton();
        return instance;
    }
};
```

### Java
```java
class Singleton {
    private static Singleton instance;
    private Singleton() { }
    public static Singleton getInstance() {
        if (instance == null) instance = new Singleton();
        return instance;
    }
}
```

### Python
```python
class Singleton:
    _instance = None
    def __new__(cls):
        if not cls._instance:
            cls._instance = super().__new__(cls)
        return cls._instance
```

---

## 118. Factory Pattern

**Creates objects without specifying exact class.**

```cpp
class Shape {
public:
    virtual void draw() = 0;
};

class Circle : public Shape { void draw() { ... } };
class Square : public Shape { void draw() { ... } };

class ShapeFactory {
public:
    static Shape* create(string type) {
        if (type == "circle") return new Circle();
        if (type == "square") return new Square();
        return nullptr;
    }
};
```

---

## 119. Observer Pattern

**One-to-many notification system.**

Used in: GUI events, event listeners, model-view systems.

---

## 120. Iterator Pattern

**Access elements sequentially without exposing structure.**

```python
for item in collection:    # Uses __iter__
    print(item)
```

---

## 121. Adapter Pattern

**Bridge between incompatible interfaces.**

```cpp
class OldAPI { void oldMethod() { ... } };
class NewAPI { virtual void newMethod() = 0; };

class Adapter : public NewAPI {
    OldAPI* old;
public:
    Adapter(OldAPI* o) : old(o) {}
    void newMethod() override { old->oldMethod(); }
};
```

---

## 122. MVC Architecture

```
   User ←→ View ←→ Controller ←→ Model
```

- **Model**: Data and business logic
- **View**: UI presentation
- **Controller**: Handles input, updates model/view

Used in: web frameworks (Django, Spring), GUI apps.

---

# 🔟 EXAM PRACTICE

---

## 123. Quick Reference: All Languages

### Constructor Names
| Language | Constructor |
|----------|-------------|
| C++ | Same as class name |
| Java | Same as class name |
| Python | `__init__` |

### Destructor Names
| Language | Destructor |
|----------|-----------|
| C++ | `~ClassName` |
| Java | `finalize()` (deprecated) |
| Python | `__del__` |

### Inheritance Syntax
| Language | Syntax |
|----------|--------|
| C++ | `class D : public B` |
| Java | `class D extends B` |
| Python | `class D(B)` |

### Parent Reference
| Language | Keyword |
|----------|---------|
| C++ | `BaseClass::` |
| Java | `super.` |
| Python | `super().` |

### Self Reference
| Language | Keyword |
|----------|---------|
| C++ | `this->` |
| Java | `this.` |
| Python | `self.` |

---

## 124. 150 Practice MCQs — EXAM STYLE

### SECTION A: Foundations (Q1-25)

**Q1.** OOP stands for:
(A) Object Oriented Programming  (B) Object Optional Programming  (C) Operator Oriented Programming  (D) Object Origin Programming
**Ans: A**

**Q2.** Four pillars of OOP are:
(A) Class, Object, Method, Field  (B) Encapsulation, Inheritance, Polymorphism, Abstraction  (C) Public, Private, Protected, Default  (D) C++, Java, Python, C#
**Ans: B**

**Q3.** Which is NOT a feature of OOP?
(A) Encapsulation  (B) Inheritance  (C) Compilation  (D) Polymorphism
**Ans: C**

**Q4.** Which is pure OOP language?
(A) C  (B) C++  (C) Smalltalk  (D) FORTRAN
**Ans: C**

**Q5.** Class is a:
(A) Object  (B) Blueprint  (C) Function  (D) Variable
**Ans: B**

**Q6.** Object is:
(A) Blueprint  (B) Class  (C) Instance of class  (D) Method
**Ans: C**

**Q7.** Which language does NOT support multiple inheritance for classes?
(A) C++  (B) Python  (C) Java  (D) Perl
**Ans: C**

**Q8.** OOP focuses on:
(A) Functions  (B) Procedures  (C) Objects/Data  (D) Algorithms
**Ans: C**

**Q9.** Procedural programming is:
(A) Top-down  (B) Bottom-up  (C) Both  (D) Neither
**Ans: A**

**Q10.** OOP is:
(A) Top-down  (B) Bottom-up  (C) Both  (D) Neither
**Ans: B**

**Q11.** Polymorphism means:
(A) Many classes  (B) Many forms  (C) Many objects  (D) Many functions
**Ans: B**

**Q12.** Hiding internal details is called:
(A) Encapsulation  (B) Inheritance  (C) Abstraction  (D) Polymorphism
**Ans: C**

**Q13.** Object has:
(A) State only  (B) Behavior only  (C) State + Behavior + Identity  (D) Methods only
**Ans: C**

**Q14.** Method invocation is also called:
(A) Function call  (B) Message passing  (C) Both A and B  (D) Property access
**Ans: C**

**Q15.** Dynamic binding occurs at:
(A) Compile time  (B) Run time  (C) Link time  (D) Design time
**Ans: B**

**Q16.** Which is OOP language?
(A) COBOL  (B) BASIC  (C) Java  (D) FORTRAN
**Ans: C**

**Q17.** Static binding occurs at:
(A) Compile time  (B) Run time  (C) Link time  (D) Load time
**Ans: A**

**Q18.** In Python, everything is:
(A) Class  (B) Function  (C) Object  (D) Variable
**Ans: C**

**Q19.** Bundling data and methods is:
(A) Inheritance  (B) Polymorphism  (C) Encapsulation  (D) Abstraction
**Ans: C**

**Q20.** "Many forms" of polymorphism comes from:
(A) Greek  (B) Latin  (C) German  (D) French
**Ans: A**

**Q21.** Persistence in OOP means:
(A) Speed  (B) Object lifetime beyond program  (C) Storage type  (D) Class type
**Ans: B**

**Q22.** Object identity refers to:
(A) Name  (B) Class  (C) Unique reference  (D) Behavior
**Ans: C**

**Q23.** Which is NOT advantage of OOP?
(A) Reusability  (B) Modularity  (C) Slow execution  (D) Maintainability
**Ans: C**

**Q24.** First popular OOP language was:
(A) Java  (B) Smalltalk  (C) Simula  (D) C++
**Ans: C** (Simula 67)

**Q25.** Java was developed by:
(A) Microsoft  (B) Sun Microsystems  (C) Apple  (D) IBM
**Ans: B**

---

### SECTION B: Classes & Objects (Q26-50)

**Q26.** Default access modifier in C++ class is:
(A) public  (B) protected  (C) private  (D) default
**Ans: C**

**Q27.** Default access modifier in C++ struct is:
(A) public  (B) protected  (C) private  (D) default
**Ans: A**

**Q28.** Default access modifier in Java class is:
(A) public  (B) protected  (C) private  (D) package-private
**Ans: D**

**Q29.** Constructor has return type:
(A) void  (B) int  (C) Same as class  (D) No return type
**Ans: D**

**Q30.** Constructor with no parameters:
(A) Parameterized  (B) Default  (C) Copy  (D) Static
**Ans: B**

**Q31.** Copy constructor exists in:
(A) C++  (B) Java  (C) Python  (D) All
**Ans: A**

**Q32.** Destructor in C++ is preceded by:
(A) `*`  (B) `&`  (C) `~`  (D) `#`
**Ans: C**

**Q33.** Java garbage collector handles:
(A) Variables  (B) Memory deallocation  (C) Threads  (D) Files
**Ans: B**

**Q34.** Static member belongs to:
(A) Object  (B) Class  (C) Both  (D) Neither
**Ans: B**

**Q35.** `this` pointer refers to:
(A) Base class  (B) Current object  (C) Static member  (D) Parent
**Ans: B**

**Q36.** Python's `self` is similar to C++'s:
(A) static  (B) this  (C) base  (D) virtual
**Ans: B**

**Q37.** Friend function in C++:
(A) Member of class  (B) Non-member with access to private  (C) Public function  (D) Static function
**Ans: B**

**Q38.** Friend keyword exists in:
(A) C++  (B) Java  (C) Python  (D) All
**Ans: A**

**Q39.** Constructor is called:
(A) Manually  (B) Automatically on object creation  (C) Only with new  (D) After destructor
**Ans: B**

**Q40.** Constructor can be:
(A) Static  (B) Virtual  (C) Overloaded  (D) Friend
**Ans: C**

**Q41.** Object creation in Java uses:
(A) new  (B) create  (C) instance  (D) build
**Ans: A**

**Q42.** Number of constructors a class can have:
(A) 1  (B) 2  (C) Any (overloaded)  (D) 0
**Ans: C**

**Q43.** In Python, private variable convention:
(A) `private name`  (B) `__name`  (C) `*name`  (D) `&name`
**Ans: B**

**Q44.** Name mangling in Python:
(A) Renames vars  (B) Encrypts  (C) Removes spaces  (D) None
**Ans: A**

**Q45.** Class without any object created uses:
(A) Static memory only  (B) No memory for instance vars  (C) Heap  (D) Stack
**Ans: B**

**Q46.** `nullptr` in C++ is equivalent to:
(A) NULL  (B) 0  (C) Both  (D) None
**Ans: C**

**Q47.** Java's `null` corresponds to Python's:
(A) None  (B) Null  (C) Empty  (D) 0
**Ans: A**

**Q48.** Anonymous class is in:
(A) C++  (B) Java  (C) Python  (D) All
**Ans: B**

**Q49.** A class without name in Java is called:
(A) Static class  (B) Anonymous class  (C) Nested class  (D) Abstract class
**Ans: B**

**Q50.** Number of times destructor is called:
(A) Once per object  (B) Once per class  (C) Multiple times  (D) Never
**Ans: A**

---

### SECTION C: Encapsulation (Q51-65)

**Q51.** Encapsulation is achieved using:
(A) Inheritance  (B) Access modifiers  (C) Templates  (D) Polymorphism
**Ans: B**

**Q52.** Most restrictive access modifier:
(A) public  (B) protected  (C) private  (D) default
**Ans: C**

**Q53.** Protected members are accessible to:
(A) Same class only  (B) Subclasses + same class  (C) Everyone  (D) Only friends
**Ans: B**

**Q54.** Getters and setters provide:
(A) Inheritance  (B) Controlled access  (C) Polymorphism  (D) Abstraction
**Ans: B**

**Q55.** Read-only property has:
(A) Only setter  (B) Only getter  (C) Both  (D) Neither
**Ans: B**

**Q56.** Encapsulation helps in:
(A) Data hiding  (B) Code organization  (C) Maintainability  (D) All of these
**Ans: D**

**Q57.** In Python, `__name` becomes:
(A) name  (B) _ClassName__name  (C) public  (D) Error
**Ans: B**

**Q58.** Information hiding is achieved through:
(A) Private members  (B) Public members  (C) Static  (D) Friend
**Ans: A**

**Q59.** Java's package-private means:
(A) Visible to all  (B) Visible in same package  (C) Visible to subclass  (D) Private
**Ans: B**

**Q60.** Encapsulation primarily provides:
(A) Speed  (B) Security  (C) Inheritance  (D) Polymorphism
**Ans: B**

**Q61.** `_name` in Python signifies:
(A) Private  (B) Protected (convention)  (C) Public  (D) Static
**Ans: B**

**Q62.** Java property convention uses:
(A) get/set prefix  (B) read/write  (C) val_get/val_set  (D) prop_
**Ans: A**

**Q63.** Encapsulation and abstraction are:
(A) Same  (B) Related but different  (C) Opposite  (D) Unrelated
**Ans: B**

**Q64.** Access modifier with widest scope:
(A) private  (B) protected  (C) public  (D) default
**Ans: C**

**Q65.** Direct field access in OOP is:
(A) Recommended  (B) Discouraged  (C) Forbidden  (D) Required
**Ans: B**

---

### SECTION D: Inheritance (Q66-95)

**Q66.** Inheritance models:
(A) HAS-A  (B) IS-A  (C) USES-A  (D) PART-OF
**Ans: B**

**Q67.** Subclass also called:
(A) Base class  (B) Parent class  (C) Derived class  (D) Super class
**Ans: C**

**Q68.** Single inheritance has:
(A) 1 parent, 1 child  (B) 2 parents  (C) 0 parents  (D) Any
**Ans: A**

**Q69.** Diamond problem occurs in:
(A) Single inheritance  (B) Multiple inheritance  (C) Multilevel  (D) Hierarchical
**Ans: B**

**Q70.** C++ solves diamond problem using:
(A) Interfaces  (B) Virtual inheritance  (C) Templates  (D) Friend
**Ans: B**

**Q71.** Java doesn't support multiple inheritance for:
(A) Interfaces  (B) Classes  (C) Both  (D) Neither
**Ans: B**

**Q72.** Java keyword for inheritance:
(A) inherits  (B) extends  (C) implements  (D) is
**Ans: B**

**Q73.** Java keyword for interface implementation:
(A) inherits  (B) extends  (C) implements  (D) interface
**Ans: C**

**Q74.** Python inheritance syntax:
(A) `class D : B`  (B) `class D(B)`  (C) `class D extends B`  (D) `class D inherits B`
**Ans: B**

**Q75.** Constructor execution order in inheritance:
(A) Base then derived  (B) Derived then base  (C) Random  (D) Both simultaneously
**Ans: A**

**Q76.** Destructor execution order:
(A) Same as constructor  (B) Reverse of constructor  (C) Random  (D) Custom
**Ans: B**

**Q77.** Multilevel inheritance:
(A) Multiple parents  (B) Chain of inheritance  (C) Multiple children  (D) No inheritance
**Ans: B**

**Q78.** Hierarchical inheritance:
(A) Chain  (B) One parent, multiple children  (C) Multiple parents  (D) Diamond
**Ans: B**

**Q79.** Hybrid inheritance combines:
(A) Single + multiple  (B) Multiple types  (C) Multilevel + hierarchical  (D) All possible
**Ans: D**

**Q80.** Java `super` keyword refers to:
(A) Static method  (B) Parent class  (C) Current class  (D) Object class
**Ans: B**

**Q81.** Python `super()` calls:
(A) Parent's method  (B) Child's method  (C) Static method  (D) Constructor only
**Ans: A**

**Q82.** Default inheritance mode in C++ class:
(A) public  (B) private  (C) protected  (D) default
**Ans: B**

**Q83.** Public inheritance in C++ preserves:
(A) All access  (B) public→public, protected→protected  (C) Everything private  (D) Everything public
**Ans: B**

**Q84.** Composition vs inheritance:
(A) Same  (B) IS-A vs HAS-A  (C) HAS-A vs IS-A  (D) Both inheritance
**Ans: B**

**Q85.** Final class in Java:
(A) Cannot be instantiated  (B) Cannot be inherited  (C) Cannot have methods  (D) Cannot have fields
**Ans: B**

**Q86.** MRO in Python uses:
(A) DFS  (B) BFS  (C) C3 linearization  (D) Random
**Ans: C**

**Q87.** Python multiple inheritance order priority:
(A) Right to left  (B) Left to right  (C) Random  (D) Alphabetical
**Ans: B**

**Q88.** Constructor inheritance in Java:
(A) Inherited  (B) Not inherited (just called via super())  (C) Sometimes  (D) Always
**Ans: B**

**Q89.** Abstract class is inheritable:
(A) Yes  (B) No  (C) Sometimes  (D) Only by abstract
**Ans: A**

**Q90.** Sealed class concept exists in:
(A) C#  (B) Java (final)  (C) Both  (D) Neither
**Ans: C**

**Q91.** Inheritance promotes:
(A) Encapsulation  (B) Code reuse  (C) Compilation  (D) Sorting
**Ans: B**

**Q92.** Java's Object class is:
(A) Final  (B) Abstract  (C) Root of all classes  (D) Static
**Ans: C**

**Q93.** Protected member in private inheritance becomes:
(A) public  (B) private  (C) protected  (D) inaccessible
**Ans: B**

**Q94.** Aggregation is:
(A) Strong HAS-A  (B) Weak HAS-A  (C) IS-A  (D) USES-A
**Ans: B**

**Q95.** Composition is:
(A) Strong HAS-A  (B) Weak HAS-A  (C) IS-A  (D) USES-A
**Ans: A**

---

### SECTION E: Polymorphism (Q96-120)

**Q96.** Compile-time polymorphism example:
(A) Virtual function  (B) Function overloading  (C) Method overriding  (D) Abstract method
**Ans: B**

**Q97.** Runtime polymorphism example:
(A) Function overloading  (B) Operator overloading  (C) Method overriding  (D) Templates
**Ans: C**

**Q98.** Function overloading needs:
(A) Same name, different params  (B) Same name, same params  (C) Different name  (D) Inheritance
**Ans: A**

**Q99.** Method overriding needs:
(A) Different params  (B) Same signature in child class  (C) Different return type  (D) Same class
**Ans: B**

**Q100.** Virtual function in C++:
(A) Compile time bound  (B) Runtime bound  (C) Not bound  (D) Static
**Ans: B**

**Q101.** Pure virtual function syntax:
(A) `virtual f() = 0;`  (B) `pure f();`  (C) `abstract f();`  (D) `void f() = pure;`
**Ans: A**

**Q102.** VTable is:
(A) Variable table  (B) Virtual function table  (C) Value table  (D) Vector table
**Ans: B**

**Q103.** Java method by default is:
(A) virtual  (B) static  (C) final  (D) abstract
**Ans: A**

**Q104.** Final method in Java:
(A) Cannot be overridden  (B) Cannot be overloaded  (C) Cannot be called  (D) Must be static
**Ans: A**

**Q105.** Static method in Java:
(A) Can be overridden  (B) Cannot be overridden (hidden)  (C) Must be overridden  (D) Cannot be inherited
**Ans: B**

**Q106.** Operator overloading is NOT in:
(A) C++  (B) Python  (C) Java  (D) C#
**Ans: C**

**Q107.** Operator that CANNOT be overloaded in C++:
(A) `+`  (B) `[]`  (C) `::`  (D) `()`
**Ans: C**

**Q108.** Polymorphism in Python:
(A) Not supported  (B) Via duck typing  (C) Only via inheritance  (D) Only with @abstractmethod
**Ans: B**

**Q109.** Function with same name in same class:
(A) Overloading  (B) Overriding  (C) Hiding  (D) Error
**Ans: A**

**Q110.** Function in subclass with same signature:
(A) Overloading  (B) Overriding  (C) Hiding  (D) Error
**Ans: B**

**Q111.** Templates implement:
(A) Runtime polymorphism  (B) Compile-time polymorphism  (C) Inheritance  (D) Encapsulation
**Ans: B**

**Q112.** Dynamic dispatch needs:
(A) Static method  (B) Virtual function  (C) Constructor  (D) Static field
**Ans: B**

**Q113.** Covariant return type in Java was added in:
(A) 1.4  (B) 1.5  (C) 1.6  (D) 1.7
**Ans: B**

**Q114.** Function overloading is:
(A) Polymorphism only in C++  (B) Polymorphism in all OOP  (C) Not polymorphism  (D) Inheritance
**Ans: B**

**Q115.** Object slicing happens in:
(A) C++ inheritance with value  (B) Java references  (C) Python  (D) Never
**Ans: A**

**Q116.** Java equivalent of pure virtual:
(A) static method  (B) abstract method  (C) final method  (D) private method
**Ans: B**

**Q117.** Number of vtables in C++ class:
(A) One per object  (B) One per class with virtual functions  (C) One global  (D) None
**Ans: B**

**Q118.** Pure virtual function makes class:
(A) Concrete  (B) Abstract  (C) Final  (D) Sealed
**Ans: B**

**Q119.** Java equivalent of C++ template:
(A) Generic  (B) Interface  (C) Abstract  (D) Final
**Ans: A**

**Q120.** Python doesn't traditionally support:
(A) Inheritance  (B) Function overloading  (C) Encapsulation  (D) Polymorphism
**Ans: B**

---

### SECTION F: Abstraction (Q121-135)

**Q121.** Abstract class can be:
(A) Instantiated directly  (B) Inherited  (C) Final  (D) Never inherited
**Ans: B**

**Q122.** Java interface methods are by default:
(A) public abstract  (B) private  (C) static  (D) final
**Ans: A**

**Q123.** Interface variables are by default:
(A) public static final  (B) private  (C) protected  (D) static
**Ans: A**

**Q124.** Interface in Java since version 8 can have:
(A) Constructors  (B) Default methods  (C) Private fields  (D) Multiple inheritance issues
**Ans: B**

**Q125.** Multiple inheritance in Java via:
(A) Classes  (B) Interfaces  (C) Both  (D) Neither
**Ans: B**

**Q126.** Abstract class cannot:
(A) Have concrete methods  (B) Be instantiated directly  (C) Have constructor  (D) Be inherited
**Ans: B**

**Q127.** Pure abstract class has:
(A) Only pure virtual  (B) Mix of methods  (C) Only concrete  (D) No methods
**Ans: A**

**Q128.** Python @abstractmethod is from:
(A) abc module  (B) functools  (C) typing  (D) builtin
**Ans: A**

**Q129.** Interface vs abstract class - interface has:
(A) Constructor  (B) No constructor  (C) Instance variables  (D) State
**Ans: B**

**Q130.** Java class can extend:
(A) 0 classes  (B) 1 class  (C) 2 classes  (D) Any number
**Ans: B**

**Q131.** Java class can implement:
(A) 0 interfaces  (B) 1 interface  (C) Any number  (D) Maximum 5
**Ans: C**

**Q132.** Default method in interface was added to:
(A) Allow state  (B) Allow constructor  (C) Avoid breaking existing code  (D) Enable inheritance
**Ans: C**

**Q133.** Marker interface has:
(A) Many methods  (B) No methods  (C) One method  (D) Default methods
**Ans: B**

**Q134.** Cloneable in Java is:
(A) Marker interface  (B) Abstract class  (C) Concrete class  (D) Static class
**Ans: A**

**Q135.** Functional interface has:
(A) One method  (B) Two methods  (C) No methods  (D) Many methods
**Ans: A**

---

### SECTION G: Advanced & Mixed (Q136-150)

**Q136.** Templates in C++ provide:
(A) Runtime polymorphism  (B) Generic programming  (C) Memory management  (D) Encapsulation
**Ans: B**

**Q137.** Exception base class in C++:
(A) Exception  (B) std::exception  (C) Throwable  (D) Error
**Ans: B**

**Q138.** Exception base class in Java:
(A) Exception  (B) Throwable  (C) Error  (D) RuntimeException
**Ans: B**

**Q139.** Java keyword to throw:
(A) raise  (B) throw  (C) throws  (D) thrown
**Ans: B**

**Q140.** Python keyword to raise exception:
(A) throw  (B) raise  (C) throws  (D) except
**Ans: B**

**Q141.** Block always executing in try-catch:
(A) try  (B) catch  (C) finally  (D) else
**Ans: C**

**Q142.** Java packages organize:
(A) Classes  (B) Methods  (C) Variables  (D) Threads
**Ans: A**

**Q143.** Python decorators are:
(A) Variables  (B) Function modifiers  (C) Classes  (D) Modules
**Ans: B**

**Q144.** `@staticmethod` in Python:
(A) Instance method  (B) Class method  (C) No self/cls  (D) Decorator
**Ans: C**

**Q145.** Singleton pattern ensures:
(A) Multiple instances  (B) One instance  (C) No instance  (D) Random
**Ans: B**

**Q146.** Factory pattern is:
(A) Creational  (B) Structural  (C) Behavioral  (D) Functional
**Ans: A**

**Q147.** MVC architecture has:
(A) 2 components  (B) 3 components  (C) 4 components  (D) 5 components
**Ans: B**

**Q148.** RAII in C++ is:
(A) Run-time Allocation  (B) Resource Acquisition Is Initialization  (C) Random Access  (D) Recursive AI
**Ans: B**

**Q149.** Smart pointer in C++:
(A) unique_ptr  (B) shared_ptr  (C) weak_ptr  (D) All of these
**Ans: D**

**Q150.** UML stands for:
(A) Unified Modeling Language  (B) Universal Method Language  (C) User Markup Language  (D) Uniform Module Language
**Ans: A**

---

## 125. Final Cheat Sheet

### Quick Recall

#### Pillars of OOP
1. **Encapsulation** — data hiding
2. **Inheritance** — IS-A
3. **Polymorphism** — many forms
4. **Abstraction** — hide impl

#### Constructor Properties
- Same name as class
- No return type
- Auto-called
- Can be overloaded
- Cannot be inherited (but called)
- Cannot be virtual/static

#### Destructor Properties (C++)
- Prefixed with `~`
- No return type
- No parameters
- Cannot be overloaded
- One per class
- Reverse order in inheritance

#### Access Modifiers
- **public** → everyone
- **protected** → class + subclasses
- **private** → only class itself
- **default (Java)** → package
- **Python**: `_name` protected (convention), `__name` private (mangled)

#### Multiple Inheritance Support
- **C++**: ✅ (use virtual to solve diamond)
- **Java**: ❌ Classes, ✅ Interfaces
- **Python**: ✅ (uses MRO)

#### Overloading vs Overriding
| Aspect | Overloading | Overriding |
|--------|------------|-----------|
| Scope | Same class | Parent-child |
| Params | Different | Same |
| Binding | Compile-time | Runtime |
| Polymorphism | Static | Dynamic |

#### Interface vs Abstract Class
| Aspect | Interface | Abstract |
|--------|-----------|----------|
| Variables | public static final | Any |
| Methods | Abstract (pre-J8) | Mix |
| Constructor | No | Yes |
| Multiple | Yes | No (Java) |

#### Java Keywords
- `extends` — class inheritance
- `implements` — interface
- `super` — parent reference
- `this` — current object
- `final` — cannot change/inherit
- `abstract` — must override
- `static` — class-level
- `new` — instance creation

#### Python Keywords
- `class` — class definition
- `def` — method
- `self` — current instance
- `super()` — parent
- `@abstractmethod` — abstract
- `@staticmethod` — static
- `@classmethod` — class method
- `@property` — getter

#### C++ Keywords
- `class` / `struct` — class types
- `public:` / `private:` / `protected:` — access
- `virtual` — for polymorphism
- `= 0` — pure virtual
- `friend` — friend declaration
- `this->` — current object
- `::` — scope resolution
- `final` — cannot inherit/override

---

# 🎯 EXAM SUCCESS FRAMEWORK

### Time Strategy (10-15 OOP questions in exam)
- 90 seconds per question max
- Skip if unsure (negative marking!)
- Mark and return

### Question Types

**Type 1: Definition Questions**
- "What is encapsulation?" → bundling data + methods
- "OOP pillar that means many forms?" → polymorphism

**Type 2: Language Comparison**
- "Multiple inheritance in classes?" → C++ Yes, Python Yes, Java No

**Type 3: Code Output (rare but possible)**
- Trace constructor order
- Trace virtual function dispatch
- Trace method overriding

**Type 4: Property Questions**
- "Constructor can be ___?" → overloaded (NOT virtual/static)
- "Pure virtual makes class ___?" → abstract

**Type 5: Syntax Questions**
- "C++ destructor symbol?" → `~`
- "Pure virtual syntax?" → `virtual f() = 0;`

### Last 24 Hours Before Exam
1. Review all 4 pillars deeply
2. Memorize access modifier table
3. Memorize overloading vs overriding table
4. Memorize interface vs abstract class
5. Practice 30 MCQs from each section

### Last 1 Hour Before Exam
1. Cheat sheet (Section 125)
2. Mentally rehearse:
   - 4 pillars + APIE mnemonic
   - C++ vs Java vs Python differences
   - Multiple inheritance rules
   - Constructor properties

---

# 💪 FINAL HONEST WORD

This sheet covers:
✅ All 4 OOP pillars
✅ C++, Java, Python comparisons
✅ Every concept: classes, objects, encapsulation, inheritance (all 5 types), polymorphism (compile + runtime), abstraction (interface + abstract)
✅ Advanced: templates, generics, exceptions, namespaces, decorators, MRO
✅ Design patterns: Singleton, Factory, MVC
✅ 150 exam-style MCQs covering every pattern
✅ Cheat sheet for last-hour revision

**With this sheet you can confidently handle 90-95% of OOP questions in the exam.**

**For the remaining 5%, output prediction practice (code reading) is recommended — I can build that as a separate sheet if needed.**

**Now go practice. The exam awaits!** 🎯🚀💪
