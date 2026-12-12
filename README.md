# Dart OOP
## Introduction
Object-Oriented Programming (OOP) in Dart is a programming paradigm that organizes code into **classes and objects**. A class defines a blueprint for creating objects that encapsulate **data (fields)** and **behaviour (methods)**. Dart supports core OOP principles - **encapsulation**, **inheritance**, **polymorphism**, and **abstraction**. Encapsulation hides internal details and exposes only necessary functionality using access control. Inheritance allows one class to reuse and extend another class’s features using the `extends` keyword. Polymorphism enables a single interface to represent multiple types, often through method overriding. Abstraction simplifies complex systems by defining essential behaviour with **abstract classes** or **interfaces**. Together, these concepts make Dart code more modular, reusable, and easier to maintain - key advantages when building scalable Flutter applications.

## Classes & Objects
A blueprint or template that defines the structure and behavior of objects. It contains fields (data) and methods (behavior). An instance of a class that represents a specific entity (e.g., `Student`, `Book`, `Car`). A typical class definition contains
`class` keyword followed by naming with PascalCase(e.g., `Student`, `PersonData`).

Can Contain:

-   Fields/Variables can be instance or static  
-   Methods can be instance or static 
-   Constructors, Getters, Setters
    
``` dart
class Student {
  String? name;
  int? age;

  void display() {
    print('Name: $name, Age: $age');
  }
}

Student s1 = Student(); // Object creation or instantiation
```
  
**Behind the Scenes (Object Invocation)**

Dart allocates an object. Fields are initialized (default null if nullable). The reference variable (e.g., _s1_) refers to that object; on the Dart VM, references are not exposed as raw memory addresses. When calling methods like _s1.display()_, the function executes for that specific object instance.
``` dart
class Person {
  String? name;
  int? age;

  void showData() {
    print('Name: $name, Age: $age');
  }
}

void main() {
  Person p1 = Person();
  p1.name = 'Arnab';
  p1.age = 25;
  p1.showData(); // Output: Name: Arnab, Age: 25
}
```
  
**Key points**

Class Contents and Code Placement: A class can have fields, methods, constructors, and getters/setters. You cannot write executable code directly inside the class body.
``` dart
class Person {
  String name = '';
  int age = 0;

  // Constructor
  Person(this.name, this.age);

  // Method
  void showInfo() {
    print('Name: $name, Age: $age');
  }
}
```

Member Access: From outside of a class access through an object. From inside of a class access directly.
``` dart
class Person {
  String name;
  int age;

  Person(this.name, this.age);

  void showInfo() {
    // Inside the class, methods access instance members directly.
    print('Name: $name, Age: $age');
  }
}

void main() {
  var p1 = Person('Alice', 25);
  p1.showInfo(); // Accessing method using object
}
```
Memory Allocation: Each object has its own copy of instance variables, but methods are shared.
``` dart
class Person {
  String name;
  Person(this.name);
}

void main() {
  var p1 = Person('Arnab');
  var p2 = Person('Ankur');
  p1.name = 'Updated';
  print(p2.name); // Still 'Ankur' - separate copies
}
```

Object Identity: `identical(a, b)` tells you whether two references point to the same object. `hashCode` is **not** a memory address: it is an integer hash that can be overridden, is not guaranteed unique, and may collide.
``` dart
class Token {
  final String value;
  const Token(this.value);
}

void main() {
  const a = Token('x');
  const b = Token('x');
  final c = Token('x');

  print(identical(a, b)); // true - const canonicalization
  print(identical(a, c)); // false - not the same object
  print(a.hashCode);      // same hash is not proof of identity
}
```
Public and Private Members: Use _ to make members private within a file.
``` dart
class Student {
  String _id = 'S001'; // Private member
  void showId() => print(_id);
}
```

Naming Restrictions: Members cannot share names with the class or with each other.
``` dart
class Car {
  String model = '';
  void display() {} // Valid

  // Invalid: a class member can't have the same name as its enclosing class.
  // int Car = 5;
}
```
 
 Object vs. Reference: A reference variable refers to the actual object.
``` dart
class Student {}

void main() {
  var s1 = Student();
  var s2 = s1; // s2 refers to the same object as s1
  print(identical(s1, s2)); // true
}
```
No Function Overloading: Multiple methods with the same name are not allowed.
``` dart
class MathOps {
  int add(int a, int b) => a + b;

  // Invalid: Dart has no method overloading, so this name is already taken.
  // int add(int a, int b, int c) => a + b + c;
}
```

Class Inheritance: Every class automatically extends `Object`.
``` dart
class Animal {}

void main() {
  var a = Animal();
  print(a.toString()); // toString() comes from the Object class
}
```
  

Encapsulation Principle: Encapsulation hides internal details and exposes only the necessary parts.
``` dart
class BankAccount {
  double _balance = 0; // private
  void deposit(double amount) => _balance += amount;
  double get balance => _balance; // controlled access
}

void main() {
  var acc = BankAccount();
  acc.deposit(100);
  print(acc.balance); // Access via getter
}
```
**Public & Private Members**
- Each Dart file is a library by default. Private members are visible only within that library.
- Dart determines visibility based on files (libraries), not classes. There are no public or private keywords. A leading underscore `_` makes a member private to its file. 

Public Members: Members without `_` are public. Can be used from any file or library.

`person.dart`
``` dart
class Person {
  String name = 'Alice'; // Public member
  void showName() => print(name);
}
```

`main.dart`
``` dart
import 'person.dart';

void main() {
  var p = Person();
  print(p.name); // Accessible - public
  p.showName(); // Accessible
}
```
Private Members: Members starting with `_` are private. Only accessible within the same file.

`person.dart`
``` dart
class Person {
  String _id = 'P001'; // Private to this library
  void _displayId() => print(_id);

  void showPublicInfo() {
    _displayId(); // Accessible inside the same library
  }
}
```

`main.dart`
``` dart
import 'person.dart';

void main() {
  var p = Person();
  p.showPublicInfo(); // Works - accessed through a public method

  // Invalid: private members are not visible from another library.
  // print(p._id);
  // p._displayId();
}
```  

## Constructor
A constructor is a special method invoked automatically when an object is created to handle its initialization.

**Why Constructors**

In Dart, when you use a separate method like `getData()` to initialize object variables, you must **manually call** it after creating each object. This can lead to mistakes if you forget to initialize required fields.

To address this, Dart provides **constructors**, which automatically initialize class variables when an object is created. This ensures every object starts in a valid and consistent state.
``` dart
// Example Without Constructor
class Person {
  String? name;
  int? age;
  void getData(String n, int a) {
    name = n;
    age = a;
  }

  void showData() {
    print('Name=$name');
    print('Age=$age');
  }
}

void main() {
  Person p = Person();
  p.getData('Arnab', 26);
  p.showData();
}
``` 
In this example, you must remember to call `getData()` to assign values. Forgetting to call it would leave `name` and `age` as `null`.
``` dart
class Person {
  String? name;
  int? age;
  
  // Constructor to initialize variables
  Person(this.name, this.age);
  void showData() {
    print('Name=$name');
    print('Age=$age');
  }
}

void main() {
  Person p = Person('Arnab', 26);
  p.showData();
}
```
  

**Key Features of Constructors**

- Constructors cannot be static:  `static Person() {} // Invalid: Constructors cannot be static`
- Default Constructor: If you don’t define a constructor, Dart provides a default (empty) one automatically.
``` dart
class Person {
  String? name;
  int? age;
}

void main() {
  var p = Person(); // Default constructor is used
}
```
  
- Syntax Simplification (Syntactic Sugar): You can initialize fields directly using `this.fieldName.`
``` dart
class Person {
  String? name;
  int? age;
  Person(this.name, this.age); // shorthand for assignment
}
```
 - Parameter Types: Constructors support **positional**, **named**, and **required named parameters**.
``` dart
// Positional
class Person {
  String? name;
  int? age;
  Person(this.name, this.age);
}

// Named
class Student {
  String? name;
  int? roll;
  Student({this.name, this.roll});
}

// Required Named
class Employee {
  String? name;
  int? id;
  Employee({required this.name, required this.id});
}
```
- Overloading (Named Constructors): Dart does not support constructor overloading. Use named constructors instead.
``` dart
class Person {
  String? name;
  int? age;
  Person(this.name, this.age); // Default constructor
  Person.named(this.name); // Named constructor
  Person.ageOnly(this.age); // Another named constructor
}

void main() {
  var p1 = Person('Arnab', 26);
  var p2 = Person.named('Rahul');
  var p3 = Person.ageOnly(30);
}
```
- Private Constructor: Prefix the constructor name with an underscore `_` to make it private to its library (file).
``` dart
class Database {
  Database._(); // Private constructor
  static final instance = Database._(); // Singleton pattern
}
```
- Inheritance: Constructors are not inherited. A subclass must explicitly call a superclass constructor using `super`.
``` dart
class Person {
  String name;
  Person(this.name);
}

class Student extends Person {
  int roll;
  Student(this.roll, String name) : super(name); // Calls Person()
}
```
  
### Factory Constructor
A factory constructor can return an existing instance or a new one. It must explicitly return an object. Used when object creation needs **control -** like returning an existing object, applying logic, or using a cache. A factory constructor is a special constructor defined with the `factory` keyword. It does not always create a new object, but returns an existing instance or a new instance explicitly.

Core Principles

-   Explicit Return: Must return an instance using `return`.   
-   Non-Generative: Relies on other constructors for object creation.  
-   No `this` Access: Cannot access instance members; can access static members.  
-   No `super` Call: Cannot call a superclass constructor.

| Use Case | Description | Example |
| --- | --- | --- |
| Factory Design Pattern | Return a subclass instance based on input. | Shape factory returns Triangle or Rectangle based on ShapeType |
| Singleton Pattern | Ensure only one instance exists. | Factory constructor returns a single private static instance |
| Late Initialization | Perform complex logic before object creation. | Generate a random password before calling constructor |
| Return from Cache | Reuse existing objects from a cache. | Person factory checks static map for existing name instance |

_**Factory design pattern**_
``` dart
enum ShapeType { triangle, rectangle }

abstract class Shape {
  // Every Shape exposes draw(), so callers can use the factory result.
  void draw();

  factory Shape(ShapeType type) {
    if (type == ShapeType.triangle) {
      return Triangle();
    } else {
      return Rectangle();
    }
  }
}

class Triangle implements Shape {
  @override
  void draw() => print('Triangle');
}

class Rectangle implements Shape {
  @override
  void draw() => print('Rectangle');
}

void main() {
  Shape(ShapeType.triangle).draw(); // Triangle
  Shape(ShapeType.rectangle).draw(); // Rectangle
}
```
_**Singleton pattern**_ 
``` dart
class Singleton {
  Singleton._internal(); // Private generative constructor
  static final Singleton _instance = Singleton._internal();
  factory Singleton() {
    return _instance;
  }
}

void main() {
  var s1 = Singleton();
  var s2 = Singleton();
  print(identical(s1, s2)); // true - same instance
}
```
_**Late initialization**_ 
``` dart
// Perform some logic (e.g., generate a value) before creating the object.
import 'dart:math';

class User {
  final String username;
  final String password;

  // Private generative constructor
  User._internal(this.username, this.password);

  // Factory constructor with late initialization
  factory User(String username) {
    // Complex logic before creating object
    String generatedPassword = 'PWD${Random().nextInt(1000)}';
    return User._internal(username, generatedPassword);
  }

  void showInfo() {
    print('Username: $username, Password: $password');
  }
}

void main() {
  var user1 = User('Alice');
  var user2 = User('Bob');

  user1.showInfo(); // Username: Alice, Password: PWD123 (random)
  user2.showInfo(); // Username: Bob, Password: PWD987 (random)
}
/*
Explanation: The factory constructor generates a password before calling the internal generative constructor.
 */
```
_**Return from cache**_ 
``` dart
// Reuse an existing instance if it exists.
class Person {
  final String name;
  static final Map<String, Person> _cache = {};
  // Private generative constructor
  Person._internal(this.name);

  // Factory constructor returns cached instance

  factory Person(String name) {
    if (_cache.containsKey(name)) {
      print('Returning cached instance for $name');

      return _cache[name]!;
    } else {
      var person = Person._internal(name);
      _cache[name] = person;
      print('Creating new instance for $name');
      return person;
    }
  }
}

void main() {
  var p1 = Person('Alice'); // Creating new instance
  var p2 = Person('Bob'); // Creating new instance
  var p3 = Person('Alice'); // Returning cached instance

  print(identical(p1, p3)); // true
  print(identical(p1, p2)); // false
}

/*
Explanation: The factory constructor checks a **static cache** and returns the existing instance if available, preventing duplicate object creation.
*/
```

### Redirecting Constructor
A redirecting constructor is a constructor that calls another constructor of the same class using the `this()` keyword in the initializer list. Its main goal is to avoid code duplication by routing multiple constructors with different parameters to a common main constructor that handles the shared initialization logic.
``` dart
class Point {
double x, y;

Point(this.x, this.y);

Point.origin() : this(0, 0); // Redirecting constructor
}

void main() {
var p1 = Point(3, 4);
var p2 = Point.origin(); // Calls redirecting constructor
}
```
| Rule | Description | Example |
| --- | --- | --- |
| Generative Only | Must be a generative constructor; cannot be a factory constructor. | `class Point { double x, y; Point(this.x, this.y); Point.origin() : this(0,0); }` |
| No Body or Initializers | Cannot have a body `{}` or any initializer list (including `this.fieldName`). | `class Point { double x, y; Point(this.x, this.y); Point.origin() : this(0, 0); // no extra {} or initializers }` |
| Single Call | Can only redirect to one constructor at a time. Chaining is allowed. | `class Point { double x, y; Point(this.x, this.y); Point.origin() : this(0,0); Point.unit() : this.origin(); // chain redirection }` |
| No Recursion | Recursive redirection is not allowed (cannot call itself directly or indirectly). | `Invalid: Point.a() : this.b(); Point.b() : this.a();` |
| const | If a redirecting constructor is declared `const`, the constructor it calls must also be `const`. | `class Point { final double x, y; const Point(this.x, this.y); const Point.origin() : this(0,0); }` |
  
Example: Bank Account Creation. You can create an account either with default balance or with custom balance. Instead of repeating code, you redirect constructors.
``` dart
class BankAccount {
  String owner;
  double balance;
  // Main constructor
  BankAccount(this.owner, this.balance);

  // Redirecting constructor for new accounts with default balance
  BankAccount.withDefaultBalance(String owner) : this(owner, 100.0);

  // Redirecting constructor for zero balance account
  BankAccount.empty(String owner) : this(owner, 0.0);
}

void main() {
  var acc1 = BankAccount("Arnab", 500.0);
  var acc2 = BankAccount.withDefaultBalance("Sakib");
  var acc3 = BankAccount.empty("Rafi");

  print("${acc1.owner} has \$${acc1.balance}");
  print("${acc2.owner} has \$${acc2.balance}");
  print("${acc3.owner} has \$${acc3.balance}");
}
```
  
``` dart
class UserProfile {
  String name;
  String email;
  int age;
  // Main constructor
  UserProfile(this.name, this.email, this.age);

  // Redirecting constructors
  UserProfile.google(String name, String email) : this(name, email, 0);
  UserProfile.guest() : this("Guest", "unknown", 0);
}

void main() {
  var fullUser = UserProfile("Arnab", "arnab@mail.com", 22);
  var googleUser = UserProfile.google("Sakib", "sakib@gmail.com");
  var guestUser = UserProfile.guest();
  print("${fullUser.name}, ${googleUser.name}, ${guestUser.name}");
}
```

**Generative constructor vs Factory constructor**
| Feature | Generative Constructor | Factory Constructor |
| --- | --- | --- |
| Primary Goal | To generate a new object instance | To implement design patterns (like Singleton) and return a custom instance |
| Object Return | Implicitly returns the new object; cannot use explicit return | Must explicitly return an instance of the class or subclass |
| Instance Uniqueness | Always returns a new instance | Can return a new instance or an existing instance (e.g., from a cache) |
| Type of Instance | Always returns an instance of the current class | Can return an instance of the current class or a subclass |
| this Reference | Has access to `this`; can access instance members and initializer lists | No access to `this`; behaves like a static method |
| Super Constructor | Can call the superclass's generative constructor using `super()` | Cannot call any superclass constructor using `super()` |
| final Initialization | Can compute `final` field values in the initializer list, but cannot run statements before field initialization | Can run arbitrary statements/loops before delegating to a generative constructor that initializes `final` fields |
  

### Constructor Initialization

A Dart constructor has five conceptual sections, but only three are used for field initialization. Conceptual Sections of a Constructor:
- Name – Default or named constructor.
- Parameter List / Field Initializer – `this.fieldName`.
- Initializer List – `: fieldName = value`.
- Redirecting Call – `: this.otherConstructorName()`.
- Body – Code block in `{}`.

**Main Field Initialization Techniques**
| Technique | Syntax Example | Execution Order | Restrictions |
| --- | --- | --- | --- |
| Field Initializer | `Constructor(this.x, this.y)` | Executes before constructor body | Cannot be used in factory constructors; **can** be combined with an initializer list |
| Initializer List | `Constructor(a, b) : x = a, y = b;` | Executes before constructor body | Cannot be used with factory constructors or redirecting call |
| Constructor Body | `Constructor(x, y) { this.x = x; }` | Executes last | Cannot initialize non-nullable or final fields unless marked `late` |

Field initializers and an initializer list can be used together:
``` dart
class Point {
  int x;
  int y;

  // Field initializer for x, initializer list for y.
  Point(this.x) : y = 0;
}

void main() {
  var p = Point(3);
  print('${p.x},${p.y}'); // 3,0
}
```

**What to use when**
  
- Field Initializer: Used when the constructor parameters directly map to instance fields.
- Initializer List: Used when you need to **compute or transform values** before assigning.
``` dart
class User {
  String name;
  int age;

  // Initializer list used to modify data before assigning
  User(String inputName, int inputAge)
    : name = inputName.trim(),
      age = inputAge < 0 ? 0 : inputAge {
    print('Constructor body: name=$name, age=$age');
  }
}
```
- Constructor Body: Used when assignments or logic are too complex for the initializer list.
``` dart
class BankAccount {
  // `late` lets these non-nullable fields be assigned in the body.
  // Without `late`, Dart rejects the constructor because the fields would
  // still be uninitialized while the body runs.
  late final String ownerName;
  late double balance;

  BankAccount(String name, double initialDeposit) {
    print('Constructor started');
    // Validate and sanitize input
    if (initialDeposit < 0) {
      print('Negative deposit detected. Resetting to 0.');
      initialDeposit = 0;
    }
    // Assign to fields
    ownerName = name.trim();
    balance = initialDeposit;

    // Apply business logic
    if (balance >= 10000) {
      double bonus = balance * 0.02; // 2% bonus for high balance
      balance += bonus;
    }
  }
}

void main() {
  var acc = BankAccount('Arnab', 20000);
  print('${acc.ownerName}: ${acc.balance}'); // Arnab: 20400.0
}
```
Prefer an initializer list when the value can be computed there; use `late` only when the assignment genuinely must happen in the body.

**Rule for Non-Nullable and Final Fields**

Non-nullable or final fields must be initialized immediately when the object is created. Valid initialization stages:

Field initializer:
``` dart
class Point {
  final int x;
  final int y;
  Point(this.x, this.y); // Field initializer
}
```

Initializer list:
``` dart
class Point {
  final int x;
  final int y;
  Point(int a, int b) : x = a, y = b; // Initializer list
}
```

Invalid in the constructor body:
``` dart
// Invalid: final fields cannot be assigned in the constructor body.
// class Point {
//   final int x;
//   final int y;
//   Point(int a, int b) {
//     x = a; // Error: final field cannot be assigned here
//     y = b; // Error
//   }
// }
```

Exception: a `late` field can be initialized in the constructor body.
``` dart
class Point {
  final int x;
  final int y;
  late int z;
  Point(int a, int b, int c) : x = a, y = b {
    z = c; // Allowed, late field
  }
}

void main() {
  var p = Point(1, 2, 3);
  print('${p.x},${p.y},${p.z}'); // 1,2,3
}
```

Key Point: Always use Field Initializer or Initializer List for non-nullable/final fields unless the field is marked late.

### Const Constructor

A  const constructor is declared using the `const` keyword and is used to create compile-time constant objects.

Core Concept: Canonical Instance
-   When two objects are created with the same constant values, Dart **reuses** the same memory instance (canonical instance).  
-   This reduces memory usage and improves performance.
``` dart
class Point {
  final int x;
  final int y;
  const Point(this.x, this.y);
}

void main() {
  const p1 = Point(10, 20);
  const p2 = Point(10, 20);
  print(identical(p1, p2)); // true → Both share the same instance
}
```

**Rules for Const Constructors**
| Rule | Description | Example |
| --- | --- | --- |
| All Fields Must Be final | Every field must be immutable. | `final int x;` |
| Generative Only | Cannot be a factory constructor. | `const Point(this.x, this.y);` |
| No Body | The constructor cannot have `{}`. | `const Point(this.x, this.y);` |
| Const Instantiation | Use `const` when creating the object to make it compile-time constant. | `const Point(5, 10);` |

**Benefits in Flutter**

- **Memory Efficiency:** Constant objects are shared, not duplicated. Example: `const padding = EdgeInsets.all(16.0);` Flutter reuses this single object throughout the app.
- **No Rebuilds:** Widgets declared as const don’t rebuild when their parent widget updates, improving performance. `const Text('Hello'); // This widget will not rebuild`

Use const constructors and objects when:

-   The data never changes.    
-   You want to optimize rebuilds and memory usage, especially in flutter widgets.
    
## Static Variable & Static Method

The `static` keyword in Dart defines **class-level members** that belong to the **class itself**, not to individual objects. These members are shared across all instances of the class.

### Static Variables (Class Variables)

A static variable has only one shared copy in memory for the entire class.
Key Properties:
- Single Copy: Shared by all objects of the class.
- Initialization: Static and top-level variables are **lazily initialized** on first access, not eagerly when the class is loaded.
- Access: Accessed using the class name, not through an object.
``` dart
class Counter {
  static int count = 0; // static variable shared by all objects
  int id;
  Counter(this.id) {
    count++; // increments shared static variable
  }
  void show() {
    print('Object $id created. Total objects: $count');
  }
}

void main() {
  var c1 = Counter(1);
  var c2 = Counter(2);
  c1.show();
  c2.show();
  print(Counter.count); // Access static variable using class name
}
```
  
### Static Methods

A static method belongs to the class and can be called without creating an object.
Purpose: Used for utility or helper operations that do not depend on instance data.
``` dart
class MathHelper {
  static int square(int n) {
    return n * n;
  }

  static void greet() {
    print("Welcome to MathHelper");
  }
}

void main() {
  MathHelper.greet(); // Access static method directly_
  print(MathHelper.square(5)); // Output: 25
}
```

**Restrictions on Static Members**
- Cannot Access Instance Members:	Static methods cannot use non-static variables or methods directly.
``` dart
// Invalid: a static method has no implicit instance to read `value` from.
// class Example {
//   int value = 10;
//
//   static void show() {
//     print(value); // Error: instance member access from a static method
//   }
// }
```

Pass an instance explicitly instead:
``` dart
class Example {
  int value = 10;

  static void showValue(Example e) {
    print(e.value); // OK, because you passed an instance
  }
}

void main() {
  Example.showValue(Example()); // 10
}
```
- No `this` Reference: Static methods have no access to the current object (`this`).	`this.name` is invalid.
- Not for Local or Global Use: `static` can only be used for class members, not inside functions or global variables.
- Access Rule: Static members should be accessed via the class name, not objects.
`ClassName.variable` is valid, but `object.variable` is invalid.

Example
``` dart
import 'package:flutter/material.dart';

class ThemeManager {
  static Color primaryColor = Colors.blue; // static variable

  static void toggleTheme() {
    primaryColor = (primaryColor == Colors.blue)
        ? Colors.green
        : Colors.blue;
  }
}

class HomePage extends StatefulWidget {
  const HomePage({super.key});

  @override
  State<HomePage> createState() => _HomePageState();
}

class _HomePageState extends State<HomePage> {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: ThemeManager.primaryColor,
      appBar: AppBar(
        title: const Text('Static Example'),
        backgroundColor: ThemeManager.primaryColor,
      ),
      body: Center(
        child: ElevatedButton(
          onPressed: () {
            setState(() {
              ThemeManager.toggleTheme(); // change the static value
            });
          },
          child: const Text('Change Theme'),
        ),
      ),
    );
  }
}
```
Explanation: `ThemeManager.primaryColor` is shared globally. When you call `toggleTheme()`, it changes the static variable for every widget that uses it. You must still call `setState()` or trigger a rebuild to reflect UI changes, since Flutter’s widgets are immutable.
``` dart
class DatabaseHelper {
  static final DatabaseHelper _instance = DatabaseHelper._internal();
  factory DatabaseHelper() => _instance;
  DatabaseHelper._internal();

  static Future<void> initDB() async {
    print("Database initialized!");
  }
}

Future<void> main() async {
  await DatabaseHelper.initDB(); // top-level statements belong inside main
}
```
Explanation: This uses both **static variables** and the **singleton pattern**, perfect for managers that should have only one instance in the whole app.

**Access Static Variable Using Object**

A static variable (class variable) has a single shared copy for all class instances. It is conventionally accessed using the class name, e.g., _Test.count_. Direct access via an object instance (_t1.count_) is not allowed in Dart. However, you can indirectly access or modify static fields through non-static methods or non-static getters/setters.

- Using Non-Static Methods:  Create **regular (instance) methods** that read or modify the static variable.
``` dart
class Test {
  static int count = 0; // Static variable shared by all objects

  // Instance method to get the value
  int getCount() {
    return count;
  }

  // Instance method to set the value
  void setCount(int value) {
    count = value;
  }
}

void main() {
  var t1 = Test();
  var t2 = Test();

  t1.setCount(10); // Indirectly modify static variable
  print(t2.getCount()); // Access shared value via another object
}
```  

Explanation: `setCount()` and `getCount()` are instance methods so that they can be called via objects. Both access the same static variable, so updating via one object affects all.  
  
- Using Non-Static Getters and Setters (Properties): Use Dart's property syntax (`get` and `set`) to make the static variable accessible through object properties.
``` dart
class Counter {
  static int count = 0;

  // Instance getter
  int get countValue {
    return count;
  }

  // Instance setter
  set countValue(int value) {
    count = value;
  }
}

void main() {
  var c1 = Counter();
  var c2 = Counter();

  c1.countValue = 20;   // Indirectly update static variable
  print(c2.countValue);  // Read same static variable via another object
}
```
  
Explanation: Getters and setters are non-static, so they can be called using an object. They internally read/write the shared static field.

## `this` and `this()`

-   Simple `this` (Implicit Reference)    
-   `this()` (Redirecting Constructor Call)

 ### `this` - The Implicit Reference
`this` refers to the current invoking object - the instance that called the method or constructor. It helps access instance members and resolve naming conflicts.
- Resolve Name Conflict: Distinguishes between instance fields and local variables with the same name
``` dart
class Test {
  int x = 10; // instance variable
  void show() {
    int x = 20; // local variable
    print('x:$x'); // x:20
    print('this.x:${this.x}'); // this.x:10
  }
}
```
- Pass Invoking Object: Passes the current object as a parameter to another method.
``` dart
class Person {
  String name;

  Person(this.name);

  void introduce() {
    Helper.showPerson(this); // 'this' means the current Person object
  }
}

class Helper {
  static void showPerson(Person p) {
    print('Hello, my name is ${p.name}');
  }
}

void main() {
  var person = Person('Alice');
  person.introduce();
}
```
- Return Current Instance: Returns the same object, useful for method chaining.
`return this;`
- Constructor Initialization: Used in field initializers or shorthand constructor syntax (`this.x`). `Point(this.x, this.y);`


Availability and Restrictions
| Context | Availability | Restriction |
| --- | --- | --- |
| Methods / Constructors | Available in non-static methods and generative constructors | Not allowed in static methods or factory constructors |
| Modification | Cannot be reassigned (e.g., `this = null` is illegal) | N/A |
  

### `this()` - Redirecting Constructor Call

`this()` is used to **redirect one constructor** to another **within the same class**.

| Aspect | Description |
| --- | --- |
| Purpose | Reuse constructor logic or simplify initialization |
| Availability | Only inside initializer lists of generative constructors |
| Restriction | Not allowed in static methods, factory constructors, or regular methods |

Example: Redirecting Constructor
``` dart
class Person {
  String name;
  int age;

  // Main constructor
  Person(this.name, this.age);

  // Redirecting constructor
  Person.named(String name) : this(name, 18); // redirects to Person(this.name, this.age)
}

void main() {
  var p1 = Person("Alice", 25);
  var p2 = Person.named("Bob");

  print("${p1.name}, ${p1.age}"); // Alice, 25
  print("${p2.name}, ${p2.age}"); // Bob, 18
}
```

Key Takeaways

-  `this` - Refers to the current instance. Use it to access instance members, pass the invoking object, or enable method chaining.    
-  `this()`  - Used inside constructors to redirect one constructor to another. Promotes code reuse and reduces duplication.
    
## Getters and Setters

Getters and Setters are special methods in Dart that provide explicit read (get) and write (set) access to an object's properties, allowing you to execute logic during property access.
``` dart
class Example {
  // Private field
  int _value = 0;

  // Getter
  int get value => _value;

  // Setter
  set value(int newValue) {
    _value = newValue;
  }
}

void main() {
  var e = Example();
  e.value = 10; // calls setter
  print(e.value); // calls getter
}
```
| Feature | Getter (Accessor) | Setter (Mutator) |
| --- | --- | --- |
| Keyword | get | set |
| Role | Reads a field's value | Updates a field's value |
| Parameters | Takes no parameters | Takes exactly one parameter (the value being assigned) |
| Return Type | Can have a return type (or defaults to dynamic) | Does not return a value (return type should be omitted) |
| Access | Called like a property: `object.propertyName` | Called with assignment: `object.propertyName = value` |

### Use case of Explicit Getters and Setters

Explicit getters and setters are necessary when you need to introduce specific logic that implicit getters/setters cannot handle.

**Input Validation:** Use a Setter to implement logic that checks the assigned value against rules (e.g., ensuring a person's age is greater than zero) before it is assigned to the field.
``` dart
class Person {
  int _age = 0;
  int get age => _age;

  set age(int value) {
    if (value <= 0) {
      print('Age must be greater than zero');
    } else {
      _age = value;
    }
  }
}
void main() {
  var p = Person();
  p.age = -5;   // Invalid input
  p.age = 25;   // Valid input
  print(p.age); // Output: 25
}
```
**Read-Only Fields:** Use a Getter for a private field (`_field`) without defining a corresponding setter. This allows outside code to read the value but prevents any modification, ensuring data security.
``` dart
class BankAccount {
  double _balance = 1000;
  double get balance => _balance; // Read-only
  void deposit(double amount) {
    _balance += amount;
  }
}

void main() {
  var account = BankAccount();
  print(account.balance); // 1000
  account.deposit(500);
  print(account.balance); // 1500
  // account.balance = 0;  // Error: no setter
}
```

**Calculation-Based Values:** Use a Getter to perform a calculation based on one or more internal fields and return the result (e.g., calculating an employee's "Days of Work" from their joining date).
``` dart
class Employee {
  DateTime joiningDate;

  Employee(this.joiningDate);
  int get daysOfWork {
    final now = DateTime.now();
    return now.difference(joiningDate).inDays;
  }
}

void main() {
  var emp = Employee(DateTime(2024, 1, 1));
  print('Days worked: ${emp.daysOfWork}');
}

```

**Programmer Convenience/Clarity:** Using the `get` and `set` keywords makes the code more aligned with Dart's conventions and is often clearer than using traditional `get...()` and `set...()` methods.
``` dart
class Temperature {
  double _celsius = 0;
  double get fahrenheit => (_celsius * 9 / 5) + 32;
  set fahrenheit(double f) => _celsius = (f - 32) * 5 / 9;
}
void main() {
  var t = Temperature();
  t.fahrenheit = 98.6; // set in Fahrenheit
  print(t.fahrenheit); // read in Fahrenheit
}
```
**When not to use them**

Avoid defining explicit getters and setters if they do nothing more than simply read or write the raw value of the field. This includes:

-   **Public Fields:** They already have implicit getters/setters.    
-   **Private Fields:** When the explicit setter/getter performs no validation or calculation logic.
    

## Inheritance

Inheritance is an OOP concept where a child class (subclass) acquires properties and behaviors from a parent class (superclass). It allows code reuse and hierarchical organization.
Keyword: `extends`

Rule: The subclass inherits all members of the superclass except constructors.
``` dart 
import 'dart:convert';

// Base class for API calls
class ApiService {
  final String baseUrl;

  ApiService(this.baseUrl);

  void get(String endpoint) {
    // Simulated GET request
    print('GET request to: $baseUrl$endpoint');
  }

  void post(String endpoint, Map<String, dynamic> data) {
    // Simulated POST request
    print('POST request to: $baseUrl$endpoint with data: ${jsonEncode(data)}');
  }
}

// Subclass for User-related API calls
class UserApi extends ApiService {
  UserApi(String baseUrl) : super(baseUrl);

  void getUser(int id) {
    get('/users/$id'); // inherited GET method
  }

  void createUser(String name, String email) {
    post('/users', {'name': name, 'email': email}); // inherited POST method
  }
}  
```

**Benefits of Inheritance** 
| Benefit | Description | Example |
| --- | --- | --- |
| Code Reusability | Shared functionality lives in the superclass and is reused by subclasses. | Common methods like `display()` or `toString()`. |
| Reduced Redundancy | Avoids writing duplicate code across similar classes. | In a Flutter app, `LoginButton`, `SubmitButton`, and `CancelButton` all inherit styling and tap-handling behavior from a shared `AppButton` base class. |
| Class Hierarchy | Creates structured and logical relationships. | `Widget > StatelessWidget > MyWidget` |
  

**Types of Inheritance**
| Type | Structure | Example |
| --- | --- | --- |
| Single | One superclass with one subclass | `LoginRepository extends BaseRepository` |
| Multi-level | Chain of inheritance | `MyHomePage extends BasePage`, and `BasePage extends AppPage` |
| Hierarchical | One superclass with multiple subclasses | In a Flutter app: `PrimaryButton extends AppButton`, `SecondaryButton extends AppButton`, both inheriting shared styling and behavior from `AppButton` |
| Multiple | Not supported directly | Use mixins instead of multiple inheritance |


### Class Relationships

**IS-A Relationship (Inheritance)**

The subclass is a specialized form of the superclass.
``` dart
// Base class: represents a general authenticated user
class User {
  String email;

  User(this.email);

  void login() {
    print('$email logged in');
  }

  void logout() {
    print('$email logged out');
  }
}

// Subclass: Admin user
class Admin extends User {
  Admin(String email) : super(email);

  void accessAdminPanel() {
    print('$email is accessing the admin panel');
  }
}

// Subclass: Regular user
class RegularUser extends User {
  RegularUser(String email) : super(email);

  void browseContent() {
    print('$email is browsing content');
  }
}

void main() {
  var admin = Admin('admin@example.com');
  admin.login();               // inherited from User
  admin.accessAdminPanel();    // specific to Admin

  var user = RegularUser('user@example.com');
  user.login();                // inherited from User
  user.browseContent();        // specific to RegularUser
}

```

**HAS-A Relationship (Association)**

One class contains another as a member field. It can be aggregation or composition.

``` dart
class ThemeManager {
  void applyDarkTheme() => print("Dark theme applied");
}

class UserProfileScreen {
  // The ThemeManager is created outside and injected in.
  // The screen only holds a reference, so this is aggregation.
  final ThemeManager theme;

  UserProfileScreen(this.theme);

  void display() {
    print("Showing user profile");
    theme.applyDarkTheme();
  }
}

void main() {
  var theme = ThemeManager();
  var screen = UserProfileScreen(theme);
  screen.display();
  // The same ThemeManager can be shared with other screens.
}
```
Explanation: `UserProfileScreen` receives a `ThemeManager`; it does not create or own its lifecycle. Replacing or sharing the theme object is possible, so this is a weak association (aggregation).

``` dart
class SQLiteHelper {
  void connect() => print("Connected to SQLite database");
}

class DatabaseService {
  final SQLiteHelper db = SQLiteHelper(); // composition
  
  void fetchData() {
    db.connect();
    print("Fetching user data...");
  }
}

void main() {
  var service = DatabaseService();
  service.fetchData();
}
```
Explanation: `DatabaseService` cannot work without  `SQLiteHelper`. The helper is an essential part of its functionality - this is composition.

### Inheritance essentials
**Core Inheritance Rules**

-   **Why No Multiple Inheritance?** Dart does not support a class extending two others because it causes ambiguity in method calls (known as the "Diamond Problem"). The compiler can't decide which superclass method to use if they share the same name.
-   **Constructors are Not Inherited:** Constructors must have the exact same name as their class. Inheriting a constructor with a different name would make no sense for the subclass.
-   **Private Members are Inherited but Not Accessible:** Private members (prefixed with _) are technically inherited by the subclass. However, they cannot be accessed if the subclass is defined in a different library (file) due to Dart's library-level privacy rules.

**Importance & Hierarchy**

-   **Necessity in Flutter:** Inheritance is essential for Flutter, as every widget you create must extend either _StatelessWidget_ or _StatefulWidget_.
-   **Universal Inheritance:** Every single class in Dart, even if you don't use extends, implicitly inherits from the Object class, making inheritance universal (except for the Null class).
-   **Full Understanding:** Just learning the _extends_ keyword is not enough. You must also learn about Abstract Classes & Methods, Interfaces (implements), Mixins (with), and Constructors in Inheritance (super).

**Architectural**
-   **Why Arrows Point Upward:** The arrow in a UML diagram points from the subclass to the superclass because the subclass is the one explicitly stating it wants to extend/get the superclass's properties.
-   **Danger of Copy-Paste:** Using copy-paste instead of inheritance leads to code redundancy and a critical maintenance issue: you must manually update the code in every location it was pasted.

**Class Relationships**

-   **Inheritance (Is-A):** This is the relationship where the subclass is a kind of the superclass (e.g., `AdminUser` is a `User`, inherits common user behavior like login, logout).
-   **Composition & Aggregation (Has-A):** These are forms of Association (Has-A relationship), not inheritance.
	-   **Aggregation (Weak Bounding):** Objects can exist independently (e.g., `AuthService` has a `Logger`, service works even if `logger` changes).
	-   **Composition (Strong Bounding):** Objects are mutually dependent (e.g., `UserProfile` has `ProfileSettings`, it cannot exist without settings).
    
## Method Overriding and Runtime Polymorphism

### Method Overriding
When a subclass redefines a method already defined in its superclass, the override must be **compatible**, not byte-for-byte identical:
- The name must match.
- The return type may be the same or a **subtype** (covariant return).
- Parameter types may be the same or **supertypes** of the overridden parameter types; if you need a narrower parameter type, mark it `covariant`.
- You may add optional parameters, but you cannot add new required parameters.
- Annotation: Use `@override` so the analyzer verifies the relationship.

``` dart
class Animal {
  Object speak() => '...';
}

class Dog extends Animal {
  @override
  String speak() => 'Woof'; // narrower return type is allowed
}

void main() {
  Animal pet = Dog();
  print(pet.speak()); // Woof - runtime dispatch
}
```

Example: Basic Method Overriding
``` dart
// Base database service
class DatabaseService {
  void saveData(String data) {
    print("Saving data to local database: $data");
  }
}

// Subclass overrides method for cloud database
class CloudDatabaseService extends DatabaseService {
  @override
  void saveData(String data) {
    print("Uploading data to Firebase: $data");
  }
}

// Another subclass for secure local storage
class SecureDatabaseService extends DatabaseService {
  @override
  void saveData(String data) {
    print("Encrypting and saving data securely: $data");
  }
}
```  

Example: Calling Superclass Method
``` dart
class Printer {
  void printData() {
    print('Printing data...');
  }
}

class ColorPrinter extends Printer {
  @override
  void printData() {
    super.printData(); // Call parent method
    print('Printing in color...');
  }
}

void main() {
  var printer = ColorPrinter();
  printer.printData();
  // Output:
  // Printing data...
  // Printing in color...
}
``` 
The subclass enhances the parent’s logic using `super.methodName()`.

### Polymorphism
Polymorphism allows a single reference type to behave differently based on the actual object it points to.

Key Idea: A superclass reference can hold a subclass object, and the method that executes is chosen at runtime, not compile-time.
| Type | Supported | Description |
| --- | --- | --- |
| Compile-Time Polymorphism | Not supported | No method overloading in Dart |
| Runtime Polymorphism | Supported | Achieved through method overriding |


**Runtime Polymorphism in Action**
Example: Superclass Reference with Subclass Object
``` dart
// Base class: defines a common interface
class DatabaseService {
  void save(String data) {
    print("Saving data (generic way): $data");
  }
}

// Subclass: Local database (e.g., SQLite)
class LocalDatabaseService extends DatabaseService {
  @override
  void save(String data) {
    print("Saving to local SQLite DB: $data");
  }
}

// Subclass: Cloud database (e.g., Firebase)
class CloudDatabaseService extends DatabaseService {
  @override
  void save(String data) {
    print("Uploading to Firebase: $data");
  }
}

// Subclass: Secure encrypted storage
class SecureDatabaseService extends DatabaseService {
  @override
  void save(String data) {
    print("Encrypting and saving securely: $data");
  }
}

void main() {
  DatabaseService db; // Superclass reference

  db = LocalDatabaseService();
  db.save("User profile"); // Output: Saving to local SQLite DB: User profile

  db = CloudDatabaseService();
  db.save("User profile"); // Output: Uploading to Firebase: User profile

  db = SecureDatabaseService();
  db.save("User profile"); // Output: Encrypting and saving securely: User profile
}
```
You might switch database types based on network availability or user settings. `DatabaseService` defines a generic interface `save()`. Each subclass (`LocalDatabaseService`, `CloudDatabaseService`, `SecureDatabaseService`) overrides `save()` with different implementations. The same call `db.save(data)` adapts automatically - local when offline, Firebase when online. This is runtime polymorphism in action: one interface, many behaviors, chosen dynamically.

## Constructors in Inheritance

### Core Principles

-   **Implicit Super Call:** When a subclass object is created, the default (unnamed, zero-parameter) constructor of the superclass is always called automatically (implicitly) before the subclass's constructor runs. This ensures inherited members are initialized first.
``` dart
class DatabaseConnection {
  DatabaseConnection() {
    print("Database connected");
  }
}

class UserService extends DatabaseConnection {
  UserService() {
    print("User service initialized");
  }
}

void main() {
  var service = UserService(); // Output: Database connected  User service initialized
}
```

Explanation: `DatabaseConnection` might handle SQLite or Firebase initialization. `UserService` or `ProductService` depends on that setup to perform queries or API syncs. When `UserService()` is created, Dart automatically calls the superclass constructor (`DatabaseConnection()`) first. This ensures the database setup happens before the service starts using it.

  

-   **Explicit Super Call (`super()`):** The _super()_ keyword is used to explicitly call a specific constructor (named or parameterized) of the superclass. This is required if the superclass doesn't have a default constructor, or if you want to call a different one.
``` dart
class ApiService {
  ApiService(String baseUrl) {
    print("API Service initialized with base URL: $baseUrl");
  }
}

class UserApiService extends ApiService {
  // Explicitly call superclass constructor to pass API endpoint
  UserApiService(String baseUrl) : super(baseUrl) {
    print("User API Service ready");
  }
}

void main() {
  var userService = UserApiService("https://api.myapp.com/users");
}
// API Service initialized with base URL: https://api.myapp.com/users  
// User API Service ready
```
Explanation: `ApiService` could manage base network setup (headers, authentication, logging). `UserApiService`, `ProductApiService`, etc., extend it and pass specific endpoints via `super()`. `UserApiService` uses `super(baseUrl)` to explicitly call that constructor.

### Key Exclusions and Rules

**Constructors are Not Inherited:** A superclass's constructor is not passed down to the subclass because a constructor's name must match its class name.
``` dart
class Person {
  String name;

  // Constructor in superclass
  Person(this.name) {
    print('Person constructor called');
  }
}

class Employee extends Person {
  int id;

  // Subclass must call superclass constructor manually
  Employee(this.id, String name) : super(name) {
    print('Employee constructor called');
  }
}

void main() {
  var emp = Employee(101, 'Arnab');
  print('Name: ${emp.name}, ID: ${emp.id}');
}
```

**Abstract Class Constructor:** The constructor of an abstract class can and must still be called by its subclass.
``` dart
abstract class Shape {
  Shape(String type) {
    print('Shape constructor: $type');
  }
}

class Circle extends Shape {
  Circle() : super('Circle') {
    print('Circle constructor');
  }
}

void main() {
  var c = Circle();
}
// Output:
// Shape constructor: Circle
// Circle constructor
```

**Interface Constructor:** The constructor of a class used as an interface (via implements) is not called.
``` dart
class AuthService {
  // Constructor
  AuthService() {
    print('AuthService constructor called');
  }

  void login(String email, String password) {}
}

// Using the class as an interface
class FirebaseAuthService implements AuthService {
  FirebaseAuthService() {
    print('FirebaseAuthService constructor called');
  }

  @override
  void login(String email, String password) {
    print('Firebase login for $email');
  }
}

void main() {
  var auth = FirebaseAuthService(); // FirebaseAuthService constructor called

}
```

**Mutual Exclusion:** A single constructor cannot use both _this()_ (to call another constructor in the same class) and _super_ (to call a superclass constructor).
``` dart
class Person {
  final String name;
  Person(this.name) {
    print('Person constructor: $name');
  }
}

class Employee extends Person {
  int id;

  // Not allowed: a redirecting constructor cannot also call super().
  // Employee(this.id, String name) : this.withName(name), super(name);

  // Option 1: redirect to another constructor in the same class.
  Employee.withId(int id) : this.withName('Default Name', id);

  // Option 2: call a superclass constructor directly.
  Employee.withName(String name, this.id) : super(name);
}

void main() {
  var e = Employee.withId(7);
  print('${e.name}, ${e.id}'); // Default Name, 7
}
```

**Initializer List Exclusion:** A constructor cannot call both `this()` and `super()` in the same initializer list. However, using an initializer list together with `super()` is allowed.
``` dart
class Person {
  String name;
  Person(this.name);
}

class Employee extends Person {
  final int id;

  Employee(this.id, String name)   // initializer list + super call
      : assert(id > 0),           // initializer list
        super(name);              // super call
}
```

**Factory Constructor Limitations:** A factory constructor in a subclass cannot use `super()`. `super()` cannot call a factory constructor in the superclass.
``` dart
class Person {
  Person() {
    print("Person normal constructor");
  }

  factory Person.create() {
    print("Person factory constructor");
    return Person(); // OK: calls normal constructor inside factory
  }
}

class Employee extends Person {
  // Not allowed: factory cannot use super()
  // factory Employee() : super();

  // Valid factory
  factory Employee() {
    print("Employee factory constructor");
    return Employee._internal();
  }

  Employee._internal() : super(); // private real constructor calls super
}
```

## `super` and `super()`

### `super` as an Implicit Reference

`super` refers to the **immediate superclass object**. It’s used to access a **method**, **getter**, **setter**, or **field** of the superclass when it is **overridden or hidden** in the subclass.

**Accessing Hidden Field** 
``` dart
class DatabaseConfig {
  String dbName = "main_database";
}

class UserDatabase extends DatabaseConfig {
  String dbName = "user_database";

  void showNames() {
    print("Child dbName = $dbName");       // child’s field
    print("Parent dbName = ${super.dbName}"); // parent’s field
  }
}

void main() {
  var db = UserDatabase();
  db.showNames(); // Child dbName = user_database Parent dbName = main_database
}
```

**Accessing Overridden Method**
``` dart
class BaseScreen {
  void initUI() {
    print("Setting up base screen layout");
  }
}

class HomeScreen extends BaseScreen {
  @override
  void initUI() {
    print("Loading home-specific widgets");
    super.initUI(); // Calls base setup after child customization
  }
}

void main() {
  var home = HomeScreen();
  home.initUI(); // Loading home-specific widgets Setting up base screen layout
}
```

### `super()` as a Constructor Call

`super()` explicitly calls a **specific constructor** (default, named, or parameterized) of the **immediate superclass**. It must appear in the **initializer list** of a subclass constructor.
``` dart
class ApiService {
  ApiService(String baseUrl) {
    print("API Service initialized with base URL: $baseUrl");
  }
}

class UserApiService extends ApiService {
  // Explicitly call superclass constructor to pass API endpoint
  UserApiService(String baseUrl) : super(baseUrl) {
    print("User API Service ready");
  }
}

void main() {
  var userService = UserApiService("https://api.myapp.com/users");
}
// API Service initialized with base URL: https://api.myapp.com/users  
// User API Service ready
```  

**Key Limitations and Rules**
| Limitation | Rule / Explanation | Example / Note |
| --- | --- | --- |
| Static Access | `super` cannot access static members. | Use `ClassName.member` instead. |
| Context of Use | `super` only valid in instance methods or generative constructors. | Not valid in static or top-level functions. |
| Static / Factory Methods | `super` not allowed in static or factory methods. | Causes compile-time error. |
| Immediate Superclass Only | `super` refers only to direct parent. | `super.super.x` invalid. |
| Non-Assignable | `super` cannot be reassigned. | `super = obj;` illegal. |

## Abstract Class and Abstract Method

An **abstract class** is a class declared using the `abstract` keyword. It serves as a blueprint for other classes and cannot be instantiated directly because it may contain unimplemented (abstract) methods.

An **abstract method** is a method declared without a body (that is, it has no `{}` block). Such methods only define a signature and must be implemented by subclasses. Abstract methods can only exist in a type that is itself abstract: an `abstract class` or a `mixin`.
| Term | Definition | Key Rule |
| --- | --- | --- |
| Abstract Class | A class declared with the `abstract` keyword. | Cannot be instantiated directly; may contain abstract and non-abstract methods. |
| Abstract Method | A method declared without a body. | Must be inside an abstract class or mixin; concrete implementers must override it |
 

Abstract Class and Method
``` dart
abstract class Shape {
  void draw(); // Abstract method

  void info() {
    print('This is a shape');
  }
}

void main() {
  // var s = Shape(); // Error: Cannot instantiate abstract class
}
```

**Purpose of Abstract Classes**  

Abstract classes define a **common structure or contract** for subclasses. They ensure consistency across multiple implementations.

**Forcing Subclasses to Implement**

``` dart
// Abstract database repository
abstract class DatabaseRepository {
  Future<void> save(String key, String value); // abstract method
  Future<String?> read(String key);           // abstract method
}

// Local SQLite implementation
class LocalDatabase extends DatabaseRepository {
  final Map<String, String> _storage = {};

  @override
  Future<void> save(String key, String value) async {
    _storage[key] = value;
    print("Saved '$value' locally with key '$key'");
  }

  @override
  Future<String?> read(String key) async {
    return _storage[key];
  }
}

// Cloud Firebase implementation
class CloudDatabase extends DatabaseRepository {
  final Map<String, String> _cloudStorage = {};
  @override
  Future<void> save(String key, String value) async {
    _cloudStorage[key] = value;
    print("Saved '$value' to cloud with key '$key'");
  }

  @override
  Future<String?> read(String key) async {
    return _cloudStorage[key];
  }
}

void main() async {
  List<DatabaseRepository> databases = [
    LocalDatabase(),
    CloudDatabase(),
  ];

  for (var db in databases) {
    await db.save("user_name", "Arnab");
    print("Read: ${await db.read("user_name")}");
  }
}
```

**Usage with Inheritance**

Extending an Abstract Class: A subclass must override all abstract methods of the parent class. Overriding non-abstract (concrete) methods is optional.
``` dart
import 'dart:convert';

// Abstract base API class
abstract class ApiService {
  final String baseUrl;

  // Constructor to set base API URL
  ApiService(this.baseUrl);

  // Abstract method — MUST be implemented by subclass
  Future<void> getRequest(String endpoint);

  // Concrete method — OPTIONAL for subclass to override
  void log(String message) {
    print('[API LOG] $message');
  }
}

// Subclass for Auth API (e.g., login, profile)
class AuthApiService extends ApiService {
  // Pass baseUrl to parent constructor
  AuthApiService(String baseUrl) : super(baseUrl);

  // Implementing required abstract method
  @override
  Future<void> getRequest(String endpoint) async {
    // Example GET request simulation
    log('GET $baseUrl$endpoint'); // using concrete log() from parent
    print('Fetching data from $baseUrl$endpoint');
  }

  // Additional auth-specific method
  Future<void> login(String email, String password) async {
    log('POST $baseUrl/login');
    print('Logging in with: ${jsonEncode({'email': email, 'password': password})}');
  }
}

void main() async {
  // Creating API object
  var authApi = AuthApiService('https://api.example.com');

  // Required abstract method call (inherited + implemented)
  await authApi.getRequest('/profile'); // will print fetch log

  // Auth-specific API call
  await authApi.login('arnab@example.com', '123456');
}
```

**Not Implementing All Abstract Methods**
If a subclass does not override all abstract methods, it must also be declared `abstract`
``` dart
abstract class Shape {
  void draw();
  void resize();
}

abstract class Rectangle extends Shape {
  @override
  void draw() => print('Drawing rectangle'); // resize() not implemented - must remain abstract
  
}
```

**Implementing an Abstract Class (Interface Use Case)**
When a class `implements` an abstract class, it must override all methods both abstract and concrete ones.
``` dart
abstract class Printer {
  void printData();
  void connect() => print('Connecting...');
}

class InkjetPrinter implements Printer {
  @override
  void printData() => print('Inkjet printing...');
  @override
  void connect() => print('Inkjet connected');
}

void main() {
  var printer = InkjetPrinter();
  printer.connect();
  printer.printData();
}
// Output:
// Inkjet connected
// Inkjet printing…
```

**Other Members in Abstract Classes**
| Member Type | Allowed? | Explanation / Example |
| --- | --- | --- |
| Constructors | Allowed | Called indirectly through subclass constructors |
| Static Members | Allowed | Accessed via class name (`ClassName.member`) |
| Getters/Setters | Allowed | Subclasses can use or override them |
 ``` dart
 abstract class Device {
  // Constructor
  Device(String brand) {
    print('Device brand: $brand');
  }

  // Abstract method
  void start();

  // Concrete method
  void stop() => print('Device stopped');

  // Static member
  static void showInfo() => print('Device information');

  // Getter
  String get status => 'Ready';
}

class Phone extends Device {
  Phone(String brand) : super(brand);

  @override
  void start() => print('Phone starting...');
}

void main() {
  var phone = Phone('Samsung');
  phone.start();       // from subclass
  phone.stop();        // from superclass
  print(phone.status); // getter
  Device.showInfo();   // static method
}
// Output:
// Device brand: Samsung
// Phone starting...
// Device stopped
// Ready
// Device information
```

## Interface

An interface serves as a contract or specification that an implementing class must fulfill using the `implements` keyword. Dart has no separate `interface` declaration; every class defines an implicit interface. Since Dart 3, `interface` is also a **class modifier** (`interface class`), which prevents the class from being extended outside its library while still allowing it to be implemented.
``` dart
// Interface for Authentication service
class AuthService {
  void login(String email, String password) {}
  void logout() {}
}

// Interface for Profile service
class ProfileService {
  void fetchProfile(int userId) {}
  void updateProfile(int userId, Map<String, dynamic> data) {}
}

// Implementing both interfaces in one service
class MyAppApi implements AuthService, ProfileService {
  @override
  void login(String email, String password) {
    print("Logging in $email");
  }

  @override
  void logout() {
    print("Logging out");
  }

  @override
  void fetchProfile(int userId) {
    print("Fetching profile for user $userId");
  }

  @override
  void updateProfile(int userId, Map<String, dynamic> data) {
    print("Updating profile for user $userId with $data");
  }

  // Additional method not part of interfaces
  void resetPassword(String email) {
    print("Sending password reset link to $email");
  }
}

void main() {
  var api = MyAppApi();

  // Auth methods
  api.login("arnab@example.com", "123456");
  api.logout();

  // Profile methods
  api.fetchProfile(1);
  api.updateProfile(1, {"name": "Arnab"});

  // Additional method
  api.resetPassword("arnab@example.com");
}

```

**Rules for implements**
When a class implements an interface, it must follow strict rules:
| Rule | Explanation |
| --- | --- |
| Mandatory Overriding | The implementing class must override all instance members (methods, fields, getters, and setters) of the interface. |
| Static Members | Static members of the interface are not required to be overridden because they belong to the class, not the object instance. |
| Constructors Ignored | The constructor of the interface class is NOT called when the implementing class is instantiated. |
| No super Access | `super` cannot be used to access members of the implemented interface class, as it is not the superclass. |
| Abstract Implementer | If the implementing class is abstract, it is not required to override the interface methods; concrete subclass must do so. |
  
**Practical Use Cases**

The primary importance of interfaces in Dart is to overcome the language's lack of multiple inheritance:

-   **Forcing Implementation:** It compels a class to provide its own version for all methods, ensuring a specific structure or behavior.
    
-   **Achieving Multiple Implementation:** This allows a class to implement multiple contracts simultaneously (e.g., `implements ClassA, ClassB`), effectively letting it inherit specifications from multiple sources.

### Some questions regrading interface    

1. Why Interface Methods Must Be Overridden

When a class implements an interface, it inherits only the abstract signature of the methods, not the complete definition. Since the implementing class is typically a concrete class, it cannot contain abstract methods. Therefore, the concrete class is compulsory to provide a concrete implementation for all inherited abstract methods. In contrast, when a class extends another class, it inherits the complete method definition, making overriding optional.

2. Implementing Multiple Interfaces

Dart allows a class to implement multiple interfaces because of how method signatures are handled. When a class implements multiple interfaces, it only receives the abstract signatures of the methods from those interfaces. If both interfaces have a method with the same signature (e.g., `void test()`), the implementing class only needs to define the method once. This single definition satisfies the requirements of both interfaces, avoiding the ambiguity that prevents multiple extension.

3. Implementing Multiple Interfaces with Conflicting Method Signatures

A class cannot provide two separate implementations with the same name, because Dart has no method overloading. It can still satisfy both interfaces with one method whose signature is a valid override of both — for example, `void f([int? x])` can implement both `void f()` and `void f(int x)`. If no single compatible signature exists, the conflict is a compile-time error.

4. Why Constructors Are Not Called

Constructors of an interface are not called when an implementing class is instantiated. When a class extends a superclass, the superclass's constructor is called to initialize the inherited instance members. When a class implements an interface, the instance members are not inherited. Instead, the implementing class must override the members and is fully responsible for initializing its own instance variables. Therefore, there's no need to call the interface's constructor.

5. Instance Variables in Interface

When an interface contains instance variables, the implementing class must handle them in one of two ways:
- Override the variable: Define a variable with the exact same name.
- Define a Getter and Setter: Use different instance variable names internally, but define a getter and setter that use the exact name of the interface's instance variable.

6. Static Members in Interface

Static members (static methods and static variables) of an interface do not need to be overridden. Static members are part of the class, not part of any object instance. Since interfaces are concerned with instance behavior that must be implemented, and static members aren't instance members, they are not compulsory to override.

7. Accessing Interface Members with `super`

Members of an interface cannot be accessed using the `super` keyword from the implementing class. When you extend a class, the base class is truly a superclass, and super is used to call its implemented members. When you implement an interface, the Dart compiler treats the interface methods as abstract definitions (even if the class being used as an interface has implementations). The `super` keyword cannot be used to call abstract methods.

**Key Differences Between `extends` and `implements`**
| Feature | extends (Inheritance) | implements (Interface) |
| --- | --- | --- |
| Purpose | Inherits a class, making it a superclass. | Inherits a class as an interface. |
| Method Definition | Subclass gets complete method definitions from the superclass. | Implementing class gets only abstract method declarations (signatures). |
| Multiple Inheritance | Only one class can be extended (single inheritance). | Multiple interfaces can be implemented in a single class. |
| Method Overriding | Optional for subclass. | Compulsory for the concrete class to override all interface methods. |
| Constructor Call | Superclass constructor is called before subclass constructor. | Interface constructor is NOT called by the implementing class. |
| super Keyword | Can access superclass members from subclass. | Cannot access interface members via `super`. |
| Instance Fields (Variables) | Subclass inherits fields; no override needed. | Implementing class must override all instance fields or provide getters/setters. |
| Guidance | Provides both concrete method guidance and specifications. | Provides only specifications (abstract methods). |

## Mixin

Mixins in Dart are a way of using the code of a class again in multiple class hierarchies. A mixin is a reusable set of members that can be added to other classes without sub-classing. It is a chunk of behavior that can be plugged into any class that needs this functionality.

**Creating and Using Mixins**

Dart 3 has two ways to declare something usable with `with`:

- **`mixin`** — the preferred form when the type exists only to share members. It cannot be instantiated or extended.
- **`mixin class`** — a class that can also be used as a mixin. A plain `class` cannot be used with `with` in Dart 3; it must be declared `mixin` or `mixin class`.

``` dart
// `mixin` is the normal choice for shared behavior.
mixin AnalyticsTracker {
  void trackEvent(String eventName, {Map<String, dynamic>? data}) {
    print('Tracked Event: $eventName | Data: $data');
  }
}

class Button with AnalyticsTracker {
  void onClick() {
    trackEvent('button_click', data: {'button': 'login'});
  }
}

void main() => Button().onClick();
```

``` dart
// `mixin class` can be instantiated/extended *and* mixed in.
mixin class Logger {
  void log(String message) {
    final now = DateTime.now();
    print('[$now] $message');
  }
}

class AuthService with Logger {
  void login(String user) {
    log('User $user logged in.');
  }
}

void main() => AuthService().login('Alice');
```

**Applying Multiple Mixins**
``` dart
// Handles REST API calls
mixin ApiHandler {
  Future<void> fetchData(String endpoint) async {
    print('Fetching data from $endpoint ...');
    await Future.delayed(Duration(seconds: 1));
    print('Data fetched from $endpoint');
  }
}
// Handles local cache logic
mixin CacheHandler {
  final Map<String, dynamic> _cache = {};
  void saveToCache(String key, dynamic value) {
    _cache[key] = value;
    print('Saved "$key" to cache.');
  }
  dynamic readFromCache(String key) {
    print('Reading "$key" from cache.');
    return _cache[key];
  }
}
// Handles analytics events
mixin AnalyticsTracker {
  void track(String event, {Map<String, dynamic>? data}) {
    print('Event: $event | Data: $data');
  }
}
class AuthService with ApiHandler, AnalyticsTracker {
  Future<void> login(String user, String password) async {
    await fetchData('/login');
    track('login_attempt', data: {'user': user});
    print('User $user logged in successfully.');
  }
}
```

### Mixin Features and Restrictions

**Allowed in Mixins**

- Instance and Static Variables (though instance variables must be accessed through the class that uses the mixin, as a mixin cannot be instantiated).
- Concrete, Abstract, and Static Methods.    
- Constants using `const` or `final`.    
- A mixin can implement an interface.   
- The class that uses the mixin can access mixin members using the 	`super` keyword.
- A mixin can also be used as an interface by a class using the `implements` keyword instead of `with`.
    
**Not Allowed in a plain `mixin`**

- Constructors (a `mixin class` may declare only a trivial generative constructor).
- A `mixin class` cannot extend a class other than `Object`.
- Cannot be instantiated (cannot create an object of a mixin).
- No `extends` clause; use `on` to require a specific superclass.
- Cannot be extended by a class (only a `mixin class` can be extended).

### Limiting Mixin Use (The `on` Keyword)

The `on` keyword is used to restrict a mixin's use to a specific class and its subclasses:
``` dart
// Base class: common for all app users
class User {
  final String name;
  User(this.name);
}
// Mixin restricted to subclasses of User only
mixin AuthMixin on User {
  void authenticate() {
    print('$name is authenticated');
  }
}
// Subclass representing an Admin user in the app
class Admin extends User with AuthMixin {
  Admin(String name) : super(name);
  void accessDashboard() {
    print('$name accessing admin dashboard');
  }
}
// Irrelevant class: cannot use AuthMixin
class Guest {
  final String id;
  Guest(this.id); // Cannot use "with AuthMixin" here
}
```
Explanation: `User` class – represents all users in the app (base class). Example: a user could be an Admin, Customer, or Moderator. `mixin AuthMixin on Use` – the `on` keyword means only classes that extend `User` can use this mixin. It ensures that `authenticate()` can safely use properties of User because all subclasses of User have it. `Admin` class – extends User and uses `AuthMixin`. It inherits `authenticate()` automatically and adds custom logic like `accessDashboard()`. `Guest` class – not a subclass of `User`, so using `AuthMixin` here would cause a compile-time error.

### Key Questions and Answers on Dart Mixins

**Usage and Application**

- **Multiple Mixins in One Class:** Yes, you can use multiple mixins with the `with` keyword (e.g., `class A with B, C`). If multiple mixins have a method with the same name, the method from the last mixin listed will override the others and be the one used by the class.
- **Mixin, Superclass, and Same Method:** If a superclass and a mixin have the same method, the mixin's method will take precedence and override the superclass's method.
- **Method Signature Conflicts:** A class using multiple mixins cannot define two separate methods with the same name (Dart has no overloading). One method must be a valid override of all of them; otherwise the conflict is a compile-time error.
- **Sequence of Keywords:** The correct sequence when using all three keywords in a class definition is:
	- `extends` (for inheritance, must be first, one class only)
	- `with` (for mixins)
	- `implements` (for interfaces)

Example: `class SubClass extends SuperClass with MixinA, MixinB implements InterfaceC`.

- **Inheritance Level:** Yes, members incorporated from a mixin get inherited by the class's subclasses, following the standard level of inheritance.
- **Mixin as a Parameter:** Yes, a method can have a mixin type as a parameter reference. You would pass an object of a concrete class that uses that mixin.

**Definition and Structure**
- **Constructors:** A plain `mixin` cannot declare constructors. A `mixin class` may declare a trivial generative constructor.
- **Instantiation:** No, you cannot create an object of a mixin; it cannot be instantiated.
- **Extends vs. Implements:** A plain mixin cannot `extend` a class or another mixin, and a `mixin class` cannot extend a class other than `Object` (otherwise it could not be used as a mixin). A mixin can `implement` an interface or another mixin, which inherits only signatures, not implementations.
- **Using a Class as a Mixin:** In Dart 3, a plain `class` cannot be used as a mixin. Declare it `mixin class` (usable as both) or `mixin` (mix-in only).
- **Static Members:** Yes, mixins can have static variables and methods. They are accessed directly using the mixin name (e.g., `MixinName.staticMember`).
- **`extends` or `implements` Mixin:** A class cannot extend a plain `mixin`, but it can extend a `mixin class`. A class can `implement` a mixin to use it as an interface, in which case the class must override all of the mixin's methods.

**Methods and Overriding**

- **Abstract Methods:** Yes, mixins can contain abstract methods.
- **Using Abstract Methods:** A concrete class that uses a mixin with abstract methods must override or implement all of them.
- **Overriding Mixin Methods:** Yes, you can override a mixin's methods in the class that uses it. This is compulsory for abstract methods and optional for concrete methods.
- **Accessing Mixin Members:** Yes, the class that uses the mixin can access the mixin's members (fields and methods) using the `super` keyword.

**Purpose and Restriction**

- **Multiple Inheritance:** No, mixins are not a tool for multiple inheritance. Their purpose is code reuse across different class hierarchies.
- **Restricting Use:** Yes, you can restrict a mixin's use to a specific class and its subclasses by using the `on` keyword.
- **Class, Interface, or Mixin:** All three are vital for OOP, but serve distinct roles: Classes define objects, Interfaces enforce contracts, and Mixins enable implementation sharing for code reuse.
- **Abstract vs. Concrete Methods:** Both abstract and concrete methods can be written inside a mixin.

## Class Modifiers and Sealed Classes (Dart 3)

Dart 3 adds **class modifiers** that control who may extend, implement, or mix in a type. They are especially useful for library authors: they let you publish a type without accidentally exposing every implementation detail.

**Classes can be `final`.** Do not confuse `final` on a class with `final` on a field: a `final class` is a class that cannot be extended or implemented outside its own library.

### Class modifier rules

| Modifier | Can be instantiated? | Can be extended? | Can be implemented? | Main use |
| --- | --- | --- | --- | --- |
| *(none)* | Yes | Yes | Yes | Ordinary class |
| `abstract` | No | Yes | Yes | Partial implementation / base contract |
| `base` | Yes | Yes, but subtypes must be `base`, `final`, or `sealed` | Yes, same subtype rule | Preserve implementation invariants |
| `interface` | Yes | No, outside its library | Yes | Publish a contract without extension |
| `final` | Yes | No, outside its library | No, outside its library | Fully closed implementation |
| `sealed` | No (implicitly abstract) | Only in the same library | Only in the same library | Exhaustive pattern matching |
| `mixin` | No | No | Yes | Mixin-only behavior |
| `mixin class` | Yes | Yes | Yes | Both a class and a mixin |

Modifiers can be combined, for example `abstract interface class`, `abstract base class`, or `base mixin class`. A common interview answer is: **`interface class` is not the same as an interface in Java; it is a class with a restriction on extension.**

### Example

```dart
interface class ApiClient {
  void send(String path) => print('GET $path');
}

final class HttpClient implements ApiClient {
  @override
  void send(String path) => print('HTTP GET $path');
}

base class Repository {
  void save(String id) => print('save $id');
}

final class UserRepository extends Repository {
  @override
  void save(String id) => print('user $id');
}

sealed class PaymentResult {
  const PaymentResult();
}

final class PaymentSuccess extends PaymentResult {
  final String transactionId;
  const PaymentSuccess(this.transactionId);
}

final class PaymentFailure extends PaymentResult {
  final String message;
  const PaymentFailure(this.message);
}

final class PaymentPending extends PaymentResult {
  const PaymentPending();
}

String describe(PaymentResult result) => switch (result) {
      PaymentSuccess(:final transactionId) => 'Success: $transactionId',
      PaymentFailure(:final message) => 'Failed: $message',
      PaymentPending() => 'Pending',
    };

void main() {
  final ApiClient client = HttpClient();
  client.send('/users');

  final Repository repo = UserRepository();
  repo.save('1');

  print(describe(const PaymentSuccess('tx-1')));
  print(describe(const PaymentFailure('card declined')));
  print(describe(const PaymentPending()));

  // In another library these would be errors:
  // class MockClient implements HttpClient {} // HttpClient is final.
  // class ExtendedApi extends ApiClient {}    // ApiClient is interface.
}
```

### Sealed classes and exhaustive switches

A `sealed` class:

- is implicitly abstract, so it cannot be instantiated;
- can only be extended or implemented in the same library;
- enables the compiler to prove that a `switch` over its subtypes is exhaustive.

Because every subtype is known in the same library, adding a new `PaymentResult` subtype makes an existing non-exhaustive `switch` fail at compile time. That is exactly the safety you want for domain states such as payment results, loading states, or authentication states.

### Trade-offs

- **API stability:** `final` and `interface` protect a public API from fragile external subclasses, but they also reduce flexibility for consumers.
- **Sealed coupling:** `sealed` gives exhaustive switches, but all subtypes must live in one library. That is great for closed domain models and bad for extensible plugin-style hierarchies.
- **Base constraints:** `base` preserves invariants, but every subtype must remember to use a compatible modifier.
- **Overuse:** Modifiers are not a substitute for good design. A plain class is usually enough inside an application; reach for modifiers at library/package boundaries.

### Interview questions

1. **What is the difference between `final class`, `base class`, and `interface class`?**
   - `final` prevents extension and implementation outside its library.
   - `interface` prevents extension outside its library but still allows implementation.
   - `base` allows both, but forces subtypes to be `base`, `final`, or `sealed`.

2. **Why is `sealed` useful with pattern matching?**
   - The compiler knows all direct subtypes in the library, so a `switch` can be checked for exhaustiveness and can flag a missing case when a subtype is added.

3. **Can a `sealed` class be instantiated?**
   - No. It is implicitly abstract.

4. **Can an `interface class` be extended inside its own library?**
   - Yes. The restriction applies outside the library. Inside the library, the author still has full control.

5. **What is a `mixin class`?**
   - A class that can be used both as a normal class and as a mixin with `with`. It may declare only a trivial generative constructor and cannot extend a class other than `Object`.

6. **What does `base` force on a subtype?**
   - A subtype must also be `base`, `final`, or `sealed`. This prevents an external subclass from dropping the invariant guarantees of the base class.

## Pattern Matching and Records

Dart 3 records are anonymous, immutable, structural value types. Patterns destructure values and make `switch` much more expressive. Together they replace a lot of temporary helper classes and manual `if` chains.

### Records

```dart
(int, String) pair() => (1, 'one');

({double x, double y}) origin() => (x: 0, y: 0);

void main() {
  final (id, label) = pair();
  print('$id $label');

  final point = origin();
  print('${point.x}, ${point.y}');

  final (:x, :y) = point;
  print('$x $y');

  print((1, 2) == (1, 2)); // true - structural equality
  print((x: 1, y: 2) == (x: 1, y: 2)); // true
}
```

Key facts:

- Positional records use `(int, String)`; named records use `({double x, double y})`.
- Record fields are final. Records are immutable.
- Records have structural `==` and `hashCode`; two records with the same fields are equal.
- Records cannot have methods, constructors, or inheritance.
- Use a `typedef` to name a record type: `typedef Point = ({double x, double y});`.

### Patterns

```dart
sealed class Shape {
  const Shape();
}

final class Circle extends Shape {
  final double radius;
  const Circle(this.radius);
}

final class Square extends Shape {
  final double side;
  const Square(this.side);
}

double area(Shape shape) => switch (shape) {
      Circle(:final radius) => 3.14159 * radius * radius,
      Square(:final side) => side * side,
    };

String classify(Object value) => switch (value) {
      int n when n < 0 => 'negative int',
      int n => 'int $n',
      String s => 'string "$s"',
      [int a, int b] => 'list of two ints: $a, $b',
      {'type': String type} => 'map with type $type',
      _ => 'unknown',
    };

void printId(Object value) {
  if (value case {'id': int id}) {
    print('id=$id');
  } else {
    print('no id');
  }
}

void main() {
  print(area(const Circle(2)));
  print(area(const Square(3)));

  print(classify(-1));
  print(classify(42));
  print(classify('hi'));
  print(classify([1, 2]));
  print(classify({'type': 'user'}));

  printId({'id': 7});
  printId({'name': 'no id'});
}
```

Pattern types shown here:

- **Object pattern:** `Circle(:final radius)` reads a getter and binds it to a variable.
- **Guard clause:** `int n when n < 0` adds a condition.
- **List pattern:** `[int a, int b]` matches a two-element list.
- **Map pattern:** `{'type': String type}` matches a map containing that key.
- **Wildcard:** `_` matches anything.
- **`if-case`:** runs a pattern test inside an ordinary `if`.

### Trade-offs

- **Records vs classes:** Records are excellent for short-lived return values and DTOs, but they have no behavior and no named type unless you add a `typedef`. A class is better when the value has invariants, methods, or a public API name.
- **Pattern power vs readability:** Patterns can remove boilerplate, but deeply nested patterns become hard to read. Prefer small `switch` expressions and named extractors.
- **Sealed + patterns:** Sealed types plus exhaustive switches are a strong combination; they trade extensibility for compile-time safety.
- **Runtime checks:** A `switch` on `Object` is flexible, but the compiler cannot prove exhaustiveness unless you include a wildcard.

### Interview questions

1. **What is the difference between a record and a class?**
   - A record is an immutable structural value with no methods or identity; a class can have behavior, constructors, invariants, and a runtime identity.

2. **Are records mutable?**
   - No. Their fields are final.

3. **How does record equality work?**
   - It is structural: fields are compared recursively, and equal records have equal hash codes.

4. **Positional vs named records?**
   - Positional: `(int, String)`, accessed as `$1`, `$2` or destructured. Named: `({int id, String name})`, accessed by name. Named records are usually clearer for public APIs.

5. **What makes a `switch` exhaustive?**
   - All possible subtypes/values must be covered. `sealed` types help the compiler prove this. A wildcard `_` also makes a switch exhaustive.

6. **What does `when` do in a pattern?**
   - It adds a guard condition. The case matches only if the pattern matches and the guard is true.

7. **How do you match a map or a list?**
   - `[int a, int b]` matches a two-element list; `{'type': String type}` matches a map with a `type` key whose value is a `String`.

8. **Can patterns be used outside `switch`?**
   - Yes, with `if-case`, `for-case`, and destructuring declarations such as `final (a, b) = pair();`.

## Generics

Generics let a class or function work with many types while preserving type information. Dart generics are **reified**: type arguments exist at runtime, so `List<Dog>` and `List<Cat>` are distinguishable.

```dart
class Box<T> {
  T value;
  Box(this.value);

  T get() => value;
  void set(T value) => this.value = value;
}

T largest<T extends Comparable<T>>(List<T> items) {
  var max = items.first;
  for (final item in items) {
    if (item.compareTo(max) > 0) max = item;
  }
  return max;
}

T firstWhere<T>(List<T> items, bool Function(T) test, T fallback) {
  for (final item in items) {
    if (test(item)) return item;
  }
  return fallback;
}

class Animal {
  void speak() => print('...');
}

class Dog extends Animal {
  @override
  void speak() => print('Woof');
}

class Cat extends Animal {
  @override
  void speak() => print('Meow');
}

void main() {
  final box = Box<int>(1);
  box.set(2);
  print(box.get());

  print(largest([3, 9, 4]));
  print(firstWhere<int>([1, 2, 3], (n) => n.isEven, -1));

  // Dart generics are covariant: List<Dog> is a List<Animal>.
  final List<Animal> animals = <Dog>[Dog()];
  print(animals.runtimeType); // List<Dog>
  try {
    animals.add(Cat()); // Runtime check blocks the unsafe write.
  } on TypeError catch (e) {
    print('blocked: ${e.runtimeType}');
  }
  for (final animal in animals) {
    animal.speak();
  }
}
```

### Bounds

`T extends Comparable<T>` is a **bound**. It says: `T` must be a subtype of `Comparable<T>`, so inside `largest` the compiler allows `item.compareTo(max)`. Without the bound, `compareTo` would not be available.

### Covariance pitfalls

Dart generics are covariant for convenience: `List<Dog>` is assignable to `List<Animal>`. That is safe for reading (`Animal a = animals[0]`), but unsafe for writing. The runtime inserts a check, so `animals.add(Cat())` throws a `TypeError` because the actual list is a `List<Dog>`.

Practical rules:

- Do not widen a mutable collection just to accept a supertype.
- Prefer immutable views or copy the collection when you need a different element type.
- Use `List<Animal>` from the start if you really need to add different animals.
- If you must narrow a parameter in an override, use the `covariant` keyword; the compiler then inserts a runtime check.

### Trade-offs

- **Type safety:** Generics catch many errors at compile time and avoid `dynamic` casts.
- **Runtime checks:** Covariant writes can still fail at runtime; the check moves the error from compile time to execution.
- **Complexity:** Overly generic APIs are hard to read. Add type parameters only when they remove real duplication.
- **Reification cost:** Dart keeps type arguments at runtime, which is convenient but not free.

### Interview questions

1. **What is covariance?**
   - A type constructor is covariant if `List<Dog>` is a subtype of `List<Animal>`. Dart's generic classes are covariant.

2. **Why can `animals.add(Cat())` fail if `animals` is declared as `List<Animal>`?**
   - The variable is widened, but the actual object is a `List<Dog>`. The runtime check rejects a `Cat`.

3. **What is a generic bound?**
   - A constraint on a type parameter, such as `T extends Comparable<T>`, that allows the compiler to use the bound's members.

4. **What is the difference between `dynamic`, `Object?`, and a generic `T`?**
   - `dynamic` disables static checking; `Object?` is the top type but still checked; `T` preserves the caller's type and is checked at compile time/runtime.

5. **What does the `covariant` keyword do?**
   - It allows an override to narrow a parameter type, with a runtime check inserted at the call site. It weakens static safety, so use it sparingly.

6. **Are Dart generics erased like Java generics?**
   - No. Dart generics are reified; type arguments are available at runtime, which is why `runtimeType` can show `List<Dog>` and `is List<Dog>` works.

7. **Can you create a `T()` inside a generic class?**
   - No. A type parameter is not a constructor. Pass a factory function or a creator object if you need to instantiate `T`.

## Equality, hashCode, Immutability, and copyWith

Value objects should compare by value, not identity. In Dart that means overriding `==` and `hashCode` together.

```dart
class Money {
  final int cents;
  final String currency;

  const Money(this.cents, this.currency);

  Money copyWith({int? cents, String? currency}) =>
      Money(cents ?? this.cents, currency ?? this.currency);

  @override
  bool operator ==(Object other) =>
      identical(this, other) ||
      other is Money &&
          runtimeType == other.runtimeType &&
          cents == other.cents &&
          currency == other.currency;

  @override
  int get hashCode => Object.hash(cents, currency);

  @override
  String toString() => '$cents $currency';
}

class Order {
  final List<String> items;

  Order(List<String> items) : items = List<String>.unmodifiable(items);
}

void main() {
  const a = Money(100, 'USD');
  const b = Money(100, 'USD');
  final c = a.copyWith(cents: 200);

  print(a == b); // true
  print(identical(a, b)); // true - const canonicalization
  print(a == c); // false

  final values = <Money>{};
  values.add(a);
  values.add(b);
  print(values.length); // 1
  print(c);

  final source = ['book'];
  final order = Order(source);
  source.add('pen'); // does not change the order
  print(order.items); // [book]

  try {
    order.items.add('pen'); // UnsupportedError
  } on UnsupportedError {
    print('order is immutable');
  }
}
```

Key rules:

- `==` answers “are these values equal?”; `identical(a, b)` answers “are these the exact same object?”.
- If you override `==`, you **must** override `hashCode`. Equal objects must have equal hash codes, otherwise `Set` and `Map` behave incorrectly.
- Unequal objects may share a hash code; collisions are allowed. `hashCode` is not an address and not a unique id.
- `Object.hash(a, b, c)` is the standard way to combine fields. Use `Object.hashAll` for an iterable.
- `const` constructors enable canonicalization: identical constant expressions can return the same object.

### Immutability

- Make fields `final`.
- Use `const` constructors when all fields are compile-time constants.
- Defensively copy mutable inputs and store an unmodifiable view (`List.unmodifiable`, `Map.unmodifiable`, `Set.unmodifiable`).
- Do not expose mutable internal collections directly.
- Remember that `final` makes the **reference** immutable, not the object it points to. A `final List` can still be mutated unless you wrap it.

### copyWith

`copyWith` creates a modified copy while keeping the original unchanged:

```dart
class Money {
  final int cents;
  const Money(this.cents);

  Money copyWith({int? cents}) => Money(cents ?? this.cents);
}

void main() {
  const price = Money(100);
  final cheaper = price.copyWith(cents: 90);
  print(cheaper.cents); // 90
}
```

A common pitfall is a nullable field:

```dart
// Ambiguous: does "null" mean "leave it unchanged" or "set it to null"?
// User copyWith({String? nickname}) => ...
```

For nullable fields, use a sentinel default, a wrapper such as `Optional<T>`, or generate `copyWith` with a package/code generator that handles the distinction.

### Trade-offs

- **Manual boilerplate:** Writing `==`, `hashCode`, `copyWith`, and `toString` by hand is repetitive. Packages such as `equatable` or code generation can help, at the cost of a dependency/build step.
- **Immutability cost:** Every change allocates a new object. That is usually cheap and worth it for predictability, but hot paths need measurement.
- **`runtimeType` vs `is`:** `runtimeType == other.runtimeType` prevents a subclass from comparing equal to its parent. `is` is more permissive but can violate symmetry if subclasses add fields.

### Interview questions

1. **What is the difference between `==` and `identical`?**
   - `==` is the value-equality operator and can be overridden; `identical` checks reference identity (with special handling for some constants and numbers).

2. **Why must `hashCode` be overridden when `==` is overridden?**
   - Hash-based collections first find a bucket by hash code. Equal objects with different hash codes would not be found in the same bucket.

3. **Can two unequal objects have the same `hashCode`?**
   - Yes. That is a collision and is allowed. The reverse is not allowed: equal objects must have equal hash codes.

4. **Why are mutable objects dangerous as `Map` keys or `Set` elements?**
   - If a field used in `hashCode` changes after insertion, the object is looked up in the wrong bucket and may appear to disappear.

5. **What does `const` canonicalization mean?**
   - Two constant expressions with the same values can be represented by the same object, so `identical` may return true even without an explicit cache.

6. **What is the nullable `copyWith` problem?**
   - A parameter `String? nickname` cannot distinguish “not supplied” from “explicitly set to null”. Use a sentinel or an optional wrapper.

7. **Is a `final` list immutable?**
   - No. `final` prevents reassigning the variable, but the list contents can still change. Use `List.unmodifiable` or a defensive copy.

## Extensions and Extension Types

### Extensions

Extensions add members to an existing type without modifying it or creating a subclass.

```dart
extension StringX on String {
  bool get isEmail => contains('@') && contains('.');

  String get capitalized =>
      isEmpty ? this : '${this[0].toUpperCase()}${substring(1)}';
}

extension NullableStringX on String? {
  bool get isNullOrBlank => this == null || this!.trim().isEmpty;
}

extension ListSum on List<num> {
  num get sum => fold(0, (a, b) => a + b);
}

void main() {
  print('a@b.com'.isEmail);
  print('dart'.capitalized);
  print([1, 2, 3].sum);

  String? missing;
  print(missing.isNullOrBlank);
  print('  '.isNullOrBlank);
  print('ok'.isNullOrBlank);
}
```

Important details:

- Extensions are resolved **statically**, based on the static type. They are not virtual methods and do not participate in runtime polymorphism.
- An extension can add methods, getters, setters, operators, and static members. It cannot add instance fields or constructors.
- You can extend a nullable type, which is useful for helpers such as `isNullOrBlank`.
- If two imported extensions define the same member, the call is ambiguous. Use an explicit extension override: `StringX(value).capitalized`.

### Extension types

An extension type is a compile-time wrapper around a representation type. It has **zero runtime overhead**: at runtime the value is just the representation.

```dart
extension type const UserId(int value) {
  bool get isValid => value > 0;
  UserId next() => UserId(value + 1);
}

// An extension type can implement an interface that its representation
// type already satisfies; `num` is a supertype of `num`.
extension type const Score(num value) implements num {
  bool get isPassing => value >= 60;
}

extension type const Meters(double value) {
  double get feet => value * 3.28084;
}

void main() {
  const id = UserId(42);
  print(id.value);
  print(id.isValid);
  print(id.next().value);

  const score = Score(75);
  print(score.value);
  print(score.isPassing);
  print(score + 5); // uses num's operators through the representation

  const distance = Meters(10);
  print(distance.feet);
  print(distance.value);
}
```

Important details:

- The representation type is the single underlying value, e.g. `int` for `UserId`.
- An extension type has no separate runtime object; it is erased to its representation.
- It can declare getters, methods, and operators, but no instance fields beyond the representation.
- It can implement interfaces only when the representation type is a subtype of those interfaces.
- Two extension types with the same representation are not interchangeable at compile time, even though they look identical at runtime.
- Extension types are **static-only**: `is UserId` checks the representation type, not a runtime wrapper. For example, `42 is UserId` is `true`, and `UserId(42) is OrderId` is also `true` when both wrap `int`. The compile-time distinction disappears at runtime, so do not use `is` to validate an extension type.

### Trade-offs

- **Extensions:** Very convenient for small helpers, but they can make an API feel larger and can conflict across imports. Do not use them to hide a missing domain type.
- **Extension types:** Great for type-safe IDs, units, and validated wrappers without allocation. They do not provide runtime type safety, dynamic dispatch, or a place for mutable state.
- **Discoverability:** Extension methods are only available when the extension is imported. This can confuse teams if extensions are scattered across packages.

### Interview questions

1. **Extension method vs extension type?**
   - An extension adds static members to an existing type. An extension type creates a new static type with a representation value and zero runtime wrapper.

2. **Are extensions polymorphic?**
   - No. The compiler chooses the extension from the static type. At runtime there is no extension object.

3. **Can an extension add fields?**
   - No. It can add methods, getters, setters, operators, and static members.

4. **Can an extension type have fields?**
   - It has exactly one representation field plus computed getters/methods. It cannot add extra instance state.

5. **Can an extension type implement an interface?**
   - Yes, but the representation type must already be a subtype of that interface.

6. **What happens to an extension type at runtime?**
   - It is erased to its representation type. `UserId(42)` is just `42` at runtime.

7. **How do you resolve two conflicting extensions?**
   - Use an explicit extension override, such as `StringX(value).member`, or hide one import.

## Mixin Linearization and super Call Chains

When a class uses several mixins, Dart builds a linearized chain. The **last** mixin in the `with` clause is closest to the class and wins for conflicting members.

```dart
class Base {
  void describe() => print('Base');
}

mixin A on Base {
  @override
  void describe() {
    print('A');
    super.describe();
  }
}

mixin B on Base {
  @override
  void describe() {
    print('B');
    super.describe();
  }
}

mixin C on Base {
  @override
  void describe() {
    print('C');
    super.describe();
  }
}

class Document extends Base with A, B, C {
  @override
  void describe() {
    print('Document');
    super.describe();
  }
}

void main() {
  Document().describe();
  // Output order: Document, C, B, A, Base.
}
```

Linearization for `Document extends Base with A, B, C`:

```text
Document -> C -> B -> A -> Base -> Object
```

- `Document.describe()` calls `super.describe()`, which resolves to `C`.
- `C` calls `super.describe()`, which resolves to `B`, then `A`, then `Base`.
- The `on Base` constraint guarantees that a `describe()` method exists somewhere above each mixin.

### Trade-offs

- **Reuse:** Mixins share behavior across unrelated class hierarchies without multiple inheritance.
- **Traceability:** Deep `super` chains are harder to follow than explicit composition. A stack trace can jump through several mixins.
- **Fragility:** A mixin that assumes a method exists should declare an `on` constraint. Otherwise it is easy to apply it to the wrong class.
- **State:** Mixins can carry fields, which makes their behavior stateful and potentially surprising. Prefer small, focused mixins.

### Interview questions

1. **What is mixin linearization?**
   - The process of flattening a class and its mixins into a single ordered chain. Later mixins override earlier ones.

2. **Which mixin wins if two mixins define the same method?**
   - The last one in the `with` list wins, because it is closest to the class in the linearized chain.

3. **How does `super` work inside a mixin?**
   - It calls the next implementation in the linearized chain, not necessarily the class's direct superclass.

4. **What does `on` do?**
   - It restricts where a mixin can be applied and lets the mixin rely on members of the required superclass.

5. **Mixin vs interface vs inheritance?**
   - Inheritance shares and specializes an is-a relationship. An interface is a contract with no implementation. A mixin shares implementation across unrelated hierarchies.

6. **Can a plain mixin have a constructor?**
   - No. A `mixin class` may declare only a trivial generative constructor, and it cannot extend a class other than `Object`.

7. **Can you call a specific mixin's implementation directly?**
   - Not by name in the normal `super` chain. You can restructure with composition or explicit helper methods if you need that control.

## SOLID Principles

SOLID is a set of design guidelines, not a law. The goal is code that is easy to change and test. Over-applying SOLID creates unnecessary interfaces and indirection.

### Example

```dart
// S: single responsibility.
class Invoice {
  final List<double> lineItems;
  Invoice(this.lineItems);

  double get total => lineItems.fold(0, (a, b) => a + b);
}

class InvoicePrinter {
  void printInvoice(Invoice invoice) => print('Total: ${invoice.total}');
}

// O: open/closed via a strategy abstraction.
abstract interface class Discount {
  double apply(double total);
}

class NoDiscount implements Discount {
  @override
  double apply(double total) => total;
}

class TenPercentDiscount implements Discount {
  @override
  double apply(double total) => total * 0.9;
}

class Checkout {
  final Discount discount;
  Checkout(this.discount);

  double total(double subtotal) => discount.apply(subtotal);
}

// L: subtypes honor the base contract.
abstract interface class Bird {
  void move();
}

class Sparrow implements Bird {
  @override
  void move() => print('fly');
}

class Penguin implements Bird {
  @override
  void move() => print('swim');
}

// I: small, focused interfaces.
abstract interface class Printer {
  void printDocument();
}

abstract interface class Scanner {
  void scanDocument();
}

class SimplePrinter implements Printer {
  @override
  void printDocument() => print('print');
}

class MultiFunction implements Printer, Scanner {
  @override
  void printDocument() => print('print');

  @override
  void scanDocument() => print('scan');
}

// D: depend on an abstraction, not a concrete implementation.
abstract interface class MessageSender {
  void send(String message);
}

class EmailSender implements MessageSender {
  @override
  void send(String message) => print('email: $message');
}

class Notifier {
  final MessageSender sender;
  Notifier(this.sender);

  void notify(String message) => sender.send(message);
}

void main() {
  InvoicePrinter().printInvoice(Invoice([10, 20]));

  print(Checkout(TenPercentDiscount()).total(100));
  print(Checkout(NoDiscount()).total(100));

  Sparrow().move();
  Penguin().move();

  SimplePrinter().printDocument();
  MultiFunction().scanDocument();

  Notifier(EmailSender()).notify('hello');
}
```

### The five principles

- **Single Responsibility Principle (SRP):** A class should have one reason to change. `Invoice` calculates totals; `InvoicePrinter` handles presentation.
- **Open/Closed Principle (OCP):** Software should be open for extension but closed for modification. `Checkout` accepts a new `Discount` without changing its own code.
- **Liskov Substitution Principle (LSP):** A subtype must be usable wherever its supertype is expected. `Sparrow` and `Penguin` both honor `Bird.move()`; neither is forced to implement a `fly()` it cannot support.
- **Interface Segregation Principle (ISP):** Clients should not depend on methods they do not use. `Printer` and `Scanner` are separate instead of one fat `MultiFunctionDevice`.
- **Dependency Inversion Principle (DIP):** High-level modules should depend on abstractions, not concrete details. `Notifier` depends on `MessageSender`, not `EmailSender`.

### Trade-offs

- **More indirection:** Each abstraction adds a file, a name, and a jump for the reader.
- **Over-abstraction:** Creating an interface for every class is worse than a small amount of duplication.
- **YAGNI:** Do not add extension points for changes that are not likely to happen.
- **Testing benefit:** Abstractions make it easy to inject fakes and test business rules without I/O.

### Interview questions

1. **What does SRP really mean?**
   - One reason to change, not “one method per class.” Group code that changes for the same reason.

2. **How does OCP work in Dart?**
   - Use abstractions and composition: a new strategy class implements an existing interface, and the caller does not change.

3. **Give a classic LSP violation.**
   - A `Square extends Rectangle` where setting width also changes height breaks the rectangle contract. A `Penguin extends Bird` that throws on `fly()` is another example.

4. **What is the difference between ISP and SRP?**
   - SRP is about a class's responsibilities. ISP is about the interfaces a client depends on; split fat interfaces so clients only see what they need.

5. **What is the difference between DIP and dependency injection?**
   - DIP is the design principle: depend on abstractions. DI is a technique for supplying those dependencies from outside.

6. **Is SOLID always worth it?**
   - No. Apply it where change is likely or testing requires seams. Small scripts and stable value objects often do not need five abstractions.

## Composition over Inheritance

Inheritance is an **is-a** relationship. Composition is a **has-a** relationship. Favor composition when the relationship is not a true subtype or when you need to swap behavior at runtime.

```dart
abstract interface class Writer {
  void write(String data);
}

class FileWriter implements Writer {
  @override
  void write(String data) => print('file: $data');
}

class ConsoleWriter implements Writer {
  @override
  void write(String data) => print('console: $data');
}

class Report {
  final Writer writer;
  Report(this.writer);

  void generate() => writer.write('quarterly report');
}

// Poor inheritance alternative: Report is not a FileWriter.
// class Report extends FileWriter {
//   void generate() => write('quarterly report');
// }

void main() {
  Report(FileWriter()).generate();
  Report(ConsoleWriter()).generate();
}
```

Why composition is often better:

- `Report` can use a file writer, a console writer, or a test writer without changing its own class.
- It does not inherit unrelated public methods from `FileWriter`.
- It is easy to test with a fake `Writer`.
- It avoids the fragile base class problem: a change in the superclass can silently break subclasses.

### When inheritance is appropriate

- The subtype truly is a specialization of the supertype.
- The supertype was designed for extension (documented hooks, protected members, template methods).
- You need polymorphic substitution through the supertype.
- The hierarchy is stable and shallow.

### Trade-offs

- **Composition:** More objects and delegation boilerplate, but flexible and testable.
- **Inheritance:** Less boilerplate and direct access to protected behavior, but tight coupling and fragile hierarchies.
- **Mixins:** Good for sharing behavior, but deep linearization has its own cost.

### Interview questions

1. **Why favor composition over inheritance?**
   - It reduces coupling, avoids fragile base classes, and lets you change behavior at runtime.

2. **When is inheritance the right choice?**
   - When there is a genuine is-a relationship and the base class is designed for extension.

3. **What is the fragile base class problem?**
   - A change in a superclass can break subclasses that depend on its implementation details.

4. **Composition vs aggregation?**
   - Composition implies strong ownership/lifecycle; aggregation means the object is shared or supplied from outside.

5. **Does composition replace inheritance?**
   - No. Use inheritance for true subtype polymorphism and composition for behavior reuse.

## Dependency Injection

Dependency injection means a class receives its dependencies from outside instead of creating them internally. Constructor injection is the simplest and most testable form in Dart.

```dart
abstract interface class UserRepository {
  Future<Map<String, String>?> findById(String id);
}

class InMemoryUserRepository implements UserRepository {
  final Map<String, Map<String, String>> _users = {
    '1': {'name': 'Alice'},
  };

  @override
  Future<Map<String, String>?> findById(String id) async => _users[id];
}

class UserService {
  final UserRepository _repository;
  UserService(this._repository);

  Future<String> displayName(String id) async {
    final user = await _repository.findById(id);
    return user?['name'] ?? 'Unknown';
  }
}

Future<void> main() async {
  final service = UserService(InMemoryUserRepository());
  print(await service.displayName('1'));
  print(await service.displayName('404'));

  // Bad: the dependency is hidden and cannot be replaced in a test.
  // class UserService {
  //   final _repository = InMemoryUserRepository();
  // }
}
```

`main()` acts as the **composition root**: the place where concrete implementations are chosen and wired together. Widgets, controllers, and services should not construct their own infrastructure.

### Trade-offs

- **Explicit dependencies:** Constructor injection makes dependencies visible and tests easy.
- **Boilerplate:** Every new dependency must be passed through the graph. A DI container can reduce that, but it hides the graph.
- **Service locator:** Easy to call from anywhere, but it hides dependencies, complicates testing, and makes lifecycle unclear.
- **Over-abstraction:** Do not create an interface for a stable value object or a pure function.

### Interview questions

1. **What is dependency injection?**
   - Supplying a class's dependencies from outside rather than letting the class instantiate them.

2. **What is inversion of control?**
   - The framework or composition root controls object creation and lifecycle; your code receives dependencies instead of creating them.

3. **Constructor vs setter vs method injection?**
   - Constructor injection makes dependencies required and immutable. Setter/method injection is useful for optional or replaceable dependencies but allows partially initialized objects.

4. **Why is a service locator often discouraged?**
   - It hides dependencies, makes tests depend on global state, and makes lifecycle/order harder to reason about.

5. **How do you test a class with injected dependencies?**
   - Pass a fake implementation in the constructor. No mocking framework is required if the interface is small.

6. **How is DI used in Flutter?**
   - Provider, Riverpod, GetIt, and InheritedWidget are common ways to supply dependencies. The principle is the same: widgets depend on abstractions, and the app wires the concrete implementations.

## Design Patterns

Design patterns are reusable solutions to recurring design problems. They are not goals in themselves. In Dart, some patterns are built into the language: factory constructors, mixins, first-class functions, and `Stream`s.

### Singleton

**Intent:** Ensure a class has exactly one instance and provide a global access point.

```dart
class AppConfig {
  AppConfig._();

  static final AppConfig instance = AppConfig._();

  String environment = 'dev';
}

void main() {
  final a = AppConfig.instance;
  final b = AppConfig.instance;

  print(identical(a, b)); // true
  a.environment = 'prod';
  print(b.environment); // prod
}
```

**Trade-offs**

- Convenient for process-wide configuration, logging, or caches.
- Introduces global mutable state and hidden dependencies.
- Makes tests order-dependent unless you provide a reset/injection seam.
- In Dart, a singleton is per isolate, not per process.

**Interview questions**

1. **How do you implement a singleton in Dart?**
   - A private constructor plus a `static final` instance, optionally exposed through a factory constructor.

2. **Is a Dart singleton thread-safe?**
   - Each isolate has its own memory and its own singleton. Within an isolate, execution is single-threaded, so there is no data race in the Java sense.

3. **Why is singleton often called an anti-pattern?**
   - It hides dependencies and introduces global mutable state, which hurts testability and makes lifecycle unclear.

4. **Singleton vs static class?**
   - A singleton is an object that can implement interfaces and be passed around. A static class cannot be instantiated or substituted.

5. **How do you test code that uses a singleton?**
   - Prefer injecting the dependency. If you must keep the singleton, add a test-only reset or a way to replace the instance.

### Factory

**Intent:** Hide concrete construction and return the right implementation for a request. Do not confuse the **factory constructor** language feature with the **Factory Method** pattern.

```dart
import 'dart:convert';

abstract class Parser {
  Map<String, dynamic> parse(String input);

  factory Parser.forFormat(String format) {
    return switch (format) {
      'json' => JsonParser(),
      'csv' => CsvParser(),
      _ => throw ArgumentError('Unsupported format: $format'),
    };
  }
}

class JsonParser implements Parser {
  @override
  Map<String, dynamic> parse(String input) =>
      jsonDecode(input) as Map<String, dynamic>;
}

class CsvParser implements Parser {
  @override
  Map<String, dynamic> parse(String input) {
    final parts = input.split(',');
    return {'columns': parts.length, 'first': parts.first};
  }
}

void main() {
  print(Parser.forFormat('json').parse('{"a": 1}'));
  print(Parser.forFormat('csv').parse('a,b,c'));

  try {
    Parser.forFormat('xml');
  } on ArgumentError catch (e) {
    print(e.message);
  }
}
```

**Trade-offs**

- Centralizes creation and hides concrete types.
- The `switch` grows every time a format is added.
- A registry or DI can make it open/closed, at the cost of more indirection.
- A factory constructor cannot be `async`; use a static async method for asynchronous creation.

**Interview questions**

1. **Factory constructor vs Factory Method pattern?**
   - A factory constructor is a Dart constructor declared with `factory`; it must return an instance. Factory Method is a design pattern where a method/abstraction decides which concrete type to create.

2. **When should you use a factory?**
   - When construction needs caching, validation, subtype selection, or a private generative constructor.

3. **Can a factory constructor return a subclass?**
   - Yes, as long as it returns an instance of the class or a subtype.

4. **Can a factory constructor be asynchronous?**
   - No. Constructors cannot be `async`. Use a static `Future<T>` method.

5. **How do you add a new format without editing the factory?**
   - Use a registry map from key to creator function, or let DI supply the factory.

### Repository

**Intent:** Mediate between the domain and the data layer. The domain asks for objects; the repository hides SQL, HTTP, caching, and serialization.

```dart
class User {
  final String id;
  final String name;
  const User(this.id, this.name);
}

abstract interface class UserRepository {
  Future<User?> findById(String id);
  Future<void> save(User user);
}

class InMemoryUserRepository implements UserRepository {
  final Map<String, User> _store = {};

  @override
  Future<User?> findById(String id) async => _store[id];

  @override
  Future<void> save(User user) async {
    _store[user.id] = user;
  }
}

class UserService {
  final UserRepository _repository;
  UserService(this._repository);

  Future<String> nameOf(String id) async =>
      (await _repository.findById(id))?.name ?? 'Unknown';
}

Future<void> main() async {
  final repository = InMemoryUserRepository();
  await repository.save(const User('1', 'Alice'));

  final service = UserService(repository);
  print(await service.nameOf('1'));
  print(await service.nameOf('404'));
}
```

**Trade-offs**

- Decouples business rules from storage and makes tests fast.
- Adds interfaces, mapping code, and another layer to navigate.
- A repository should not leak ORM entities or SQL details into the domain.
- Do not create one generic repository for every table; model repositories around aggregates/use cases.

**Interview questions**

1. **Repository vs DAO?**
   - A DAO is usually table/ORM-centric; a repository is domain-centric and exposes aggregate operations.

2. **Repository vs service?**
   - A repository handles persistence. A service coordinates business rules and may use several repositories.

3. **Should a repository return DTOs or domain models?**
   - Prefer domain models. Map DTOs at the data-layer boundary.

4. **Where does caching belong?**
   - Often inside the repository implementation or a decorator around it, so the domain stays unaware.

5. **How do you test a service that uses a repository?**
   - Inject a fake/in-memory repository. No database is needed.

6. **One repository per table or per aggregate?**
   - Per aggregate/use case. Table-shaped repositories tend to leak persistence details.

### Strategy

**Intent:** Define a family of algorithms, encapsulate each one, and make them interchangeable at runtime.

```dart
abstract interface class DiscountStrategy {
  double apply(double total);
}

class NoDiscount implements DiscountStrategy {
  @override
  double apply(double total) => total;
}

class PercentageDiscount implements DiscountStrategy {
  final double percent;
  PercentageDiscount(this.percent);

  @override
  double apply(double total) => total * (1 - percent / 100);
}

class FixedDiscount implements DiscountStrategy {
  final double amount;
  FixedDiscount(this.amount);

  @override
  double apply(double total) {
    final result = total - amount;
    return result < 0 ? 0 : result;
  }
}

class PriceCalculator {
  final DiscountStrategy strategy;
  PriceCalculator(this.strategy);

  double total(double subtotal) => strategy.apply(subtotal);
}

void main() {
  print(PriceCalculator(NoDiscount()).total(100));
  print(PriceCalculator(PercentageDiscount(10)).total(100));
  print(PriceCalculator(FixedDiscount(25)).total(100));
}
```

**Trade-offs**

- Replaces long `if/else` or `switch` chains with composable objects.
- Adds classes and indirection for simple cases.
- In Dart, a function type such as `double Function(double)` can be enough for a lightweight strategy.
- Selection logic still has to live somewhere: a factory, registry, or DI.

**Interview questions**

1. **Strategy vs State?**
   - Strategy selects an algorithm; State changes behavior as an object's internal state changes, often with transitions.

2. **Strategy vs template method?**
   - Strategy uses composition and runtime selection; template method uses inheritance and fixed steps.

3. **Can a strategy be a function in Dart?**
   - Yes. `typedef Discount = double Function(double total);` is often simpler than a class.

4. **How do you choose a strategy at runtime?**
   - Pass it from the composition root, look it up in a map, or create it in a factory.

5. **What is the main testing benefit?**
   - You can test each algorithm in isolation and inject a stub strategy into the context.

### Observer

**Intent:** Define a one-to-many dependency so that when one object changes, all subscribers are notified.

```dart
abstract interface class Observer {
  void update(String event);
}

class EventBus {
  final List<Observer> _observers = [];

  void subscribe(Observer observer) => _observers.add(observer);
  void unsubscribe(Observer observer) => _observers.remove(observer);

  void publish(String event) {
    for (final observer in List<Observer>.of(_observers)) {
      observer.update(event);
    }
  }
}

class EmailListener implements Observer {
  @override
  void update(String event) => print('email: $event');
}

class LogListener implements Observer {
  @override
  void update(String event) => print('log: $event');
}

void main() {
  final bus = EventBus();
  final email = EmailListener();
  final log = LogListener();

  bus.subscribe(email);
  bus.subscribe(log);
  bus.publish('user_registered');

  bus.unsubscribe(email);
  bus.publish('user_updated');
}
```

**Trade-offs**

- Decouples publishers from subscribers.
- Subscribers can leak if they are never unsubscribed.
- Notification order and error handling are not obvious.
- In Dart/Flutter, `Stream`, `StreamController`, `ChangeNotifier`, and `ValueNotifier` are idiomatic alternatives.

**Interview questions**

1. **Observer vs publish/subscribe?**
   - Observer is usually in-process and direct. Pub/sub often adds a broker and decouples publishers from subscribers even more.

2. **How do you prevent memory leaks?**
   - Always unsubscribe, use weak references where appropriate, or dispose the subscription/stream.

3. **What happens if one observer throws?**
   - The remaining observers may not be notified unless you catch errors per observer or use an asynchronous/isolated dispatch model.

4. **Why is `List.of(_observers)` used in `publish`?**
   - It makes a copy so an observer can unsubscribe during notification without concurrent modification.

5. **How do Dart Streams relate to Observer?**
   - A `Stream` is a first-class observer/event pipeline with subscription management, transformation, and async support.

### Adapter

**Intent:** Convert the interface of a class into another interface that clients expect.

```dart
abstract interface class Logger {
  void log(String message);
}

class ThirdPartyLogger {
  void writeLog(String level, String message) => print('[$level] $message');
}

class LoggerAdapter implements Logger {
  final ThirdPartyLogger _adaptee;
  LoggerAdapter(this._adaptee);

  @override
  void log(String message) => _adaptee.writeLog('INFO', message);
}

void main() {
  final Logger logger = LoggerAdapter(ThirdPartyLogger());
  logger.log('hello adapter');
}
```

**Trade-offs**

- Integrates a third-party or legacy API without changing callers.
- Adds a mapping layer and can hide useful features of the adaptee.
- Too many adapters can make the code harder to trace.
- In Dart, object adapters are the norm because classes can extend only one class.

**Interview questions**

1. **Adapter vs facade?**
   - Adapter makes one interface fit another. Facade simplifies a whole subsystem behind a new interface.

2. **Adapter vs decorator?**
   - Adapter changes the interface; decorator keeps the same interface and adds behavior.

3. **Class adapter vs object adapter?**
   - A class adapter uses inheritance; an object adapter wraps an instance. Dart favors object adapters because of single inheritance.

4. **When should you use an adapter?**
   - When integrating a third-party SDK, legacy code, or an API whose interface does not match your domain.

5. **How do you test an adapter?**
   - Test the mapping logic with a fake adaptee, and keep the third-party boundary as thin as possible.

## Predict the Output: 10 Puzzles

Each snippet is complete, valid Dart 3. Try to predict the exact output before opening the answer. The explanation focuses on the language rule behind the result.

### Puzzle 1: When does a `late` initializer run?

```dart
class Config {
  late final String value = load();

  String load() {
    print('load');
    return 'config';
  }
}

void main() {
  final c = Config();
  print('created');
  print(c.value);
  print(c.value);
}
```

<details>
<summary>Reveal answer</summary>

**Output**

```text
created
load
config
config
```

**Why**

`late final String value = load();` does not call `load()` when the object is constructed. The initializer is lazy: it runs the first time `value` is read. `print('created')` runs first, then the first `c.value` triggers `load()` and prints `load`, then returns `config`. The second read returns the cached value and does not call `load()` again.

A `late` field without an initializer that is read before assignment throws `LateInitializationError`.

</details>

### Puzzle 2: `==` without `hashCode`

```dart
class Item {
  final int id;
  Item(this.id);

  @override
  bool operator ==(Object other) => other is Item && other.id == id;
}

void main() {
  final a = Item(1);
  final b = Item(1);

  print(a == b);
  print({a, b}.length);
}
```

<details>
<summary>Reveal answer</summary>

**Output**

```text
true
2
```

**Why**

`a == b` is `true` because `==` compares `id`. But `Item` does not override `hashCode`, so the two objects use identity-based hashes rather than a hash derived from `id`. `Set` uses the hash code to find the bucket before it checks equality. Equal objects with different hashes are treated as different entries, so both are stored. Hash collisions are possible, which is why the behavior is unreliable rather than merely “always two.”

Rule: override `==` and `hashCode` together. Equal objects must have equal hash codes.

</details>

### Puzzle 3: `const` canonicalization is not `==`

```dart
class Point {
  final int x;
  const Point(this.x);
}

void main() {
  const a = Point(1);
  const b = Point(1);
  final c = Point(1);

  print(identical(a, b));
  print(identical(a, c));
  print(a == c);
}
```

<details>
<summary>Reveal answer</summary>

**Output**

```text
true
false
false
```

**Why**

Constant expressions with the same values can be canonicalized: `a` and `b` are the same object, so `identical(a, b)` is `true`. `c` is created at runtime and is not canonicalized with the constants, so `identical(a, c)` is `false`.

`Point` does not override `==`, so equality falls back to identity. `a == c` is therefore `false`, even though both points contain `x == 1`. `const` canonicalization does not create value equality; you still have to implement `==` and `hashCode`.

</details>

### Puzzle 4: Calling an overridden method from a superclass constructor

```dart
class Base {
  Base() {
    print('Base: ${describe()}');
  }

  String describe() => 'base';
}

class Child extends Base {
  final String value;

  Child(this.value);

  @override
  String describe() => 'child $value';
}

void main() {
  Child('x');
}
```

<details>
<summary>Reveal answer</summary>

**Output**

```text
Base: child x
```

**Why**

`Child(this.value)` is a field formal. Its initialization is part of `Child`'s initializer list, which runs before the superclass constructor body. Inside `Base()`, `describe()` is a virtual call, so it dispatches to `Child.describe`, which sees `value == 'x'`.

This particular case works because the field formal is initialized first. Calling overridable methods from constructors is still fragile: a subclass may initialize state in its own constructor body or in a `late` field that is not ready yet. Prefer constructors that do not depend on subclass behavior.

</details>

### Puzzle 5: `dynamic` bypasses the static type

```dart
class A {
  String f() => 'A.f';
}

class B extends A {
  @override
  String f() => 'B.f';

  String g() => 'B.g';
}

void main() {
  final A a = B();
  print(a.f());

  final dynamic d = a;
  print(d.g());
}
```

<details>
<summary>Reveal answer</summary>

**Output**

```text
B.f
B.g
```

**Why**

`a.f()` is a normal virtual call. The static type is `A`, but the runtime object is `B`, so the override runs.

`d` has static type `dynamic`, which disables static member checking. `d.g()` compiles even though `g` is not declared on `A`. At runtime the object is a `B`, so the call succeeds. If `d` held an actual `A`, the same call would throw `NoSuchMethodError`.

</details>

### Puzzle 6: Closures capture the loop variable

```dart
void main() {
  final callbacks = <void Function()>[];

  for (var i = 0; i < 3; i++) {
    callbacks.add(() => print(i));
  }

  for (final callback in callbacks) {
    callback();
  }
}
```

<details>
<summary>Reveal answer</summary>

**Output**

```text
0
1
2
```

**Why**

Dart creates a fresh binding for the loop variable on each iteration, and each closure captures its own binding. This is different from pre-`let` JavaScript, where a single `var` was shared and the callbacks would print `3` three times.

`for (final item in items)` also gives each closure its own binding.

</details>

### Puzzle 7: Which mixin wins, and does `super` continue?

```dart
class Base {
  String greet() => 'base';
}

mixin Loud on Base {
  @override
  String greet() => 'LOUD ${super.greet()}';
}

mixin Soft on Base {
  @override
  String greet() => 'soft';
}

class Both extends Base with Loud, Soft {}

void main() {
  print(Both().greet());
}
```

<details>
<summary>Reveal answer</summary>

**Output**

```text
soft
```

**Why**

The linearized chain is:

```text
Both -> Soft -> Loud -> Base -> Object
```

The last mixin in the `with` clause is closest to the class and wins. `Soft.greet` returns `'soft'` and does **not** call `super.greet()`, so `Loud` and `Base` never run.

If `Soft` called `super.greet()`, the chain would continue to `Loud`, which calls `super.greet()` again and reaches `Base`.

</details>

### Puzzle 8: Extensions are resolved statically

```dart
extension IntLabel on int {
  String get label => 'int';
}

extension NumLabel on num {
  String get label => 'num';
}

void main() {
  final num n = 1;
  final int i = 1;

  print(n.label);
  print(i.label);
}
```

<details>
<summary>Reveal answer</summary>

**Output**

```text
num
int
```

**Why**

Extension members are resolved from the **static** type, not the runtime type. `n` is declared `num`, so only `NumLabel` applies. `i` is declared `int`; both extensions apply because `int` is a subtype of `num`, and Dart chooses the more specific extension, `IntLabel`.

If two applicable extensions were equally specific, the call would be an ambiguity error. Resolve it with an explicit extension override such as `IntLabel(i).label`.

</details>

### Puzzle 9: Record equality is shallow

```dart
void main() {
  final a = (1, [2]);
  final b = (1, [2]);

  print(a == b);
  print((1, 'two') == (1, 'two'));
}
```

<details>
<summary>Reveal answer</summary>

**Output**

```text
false
true
```

**Why**

Records compare corresponding fields with `==`. The first record's second field is a `List`, and `List` uses identity equality, so two different lists are not equal. The second record contains only `int` and `String` fields, which compare by value.

For deep collection equality, use a value class with explicit comparison or a helper such as `listEquals` / `DeepCollectionEquality`. Avoid mutable collections inside records that are used as map keys or set elements.

</details>

### Puzzle 10: Pattern order matters

```dart
String describe(Object value) => switch (value) {
      int _ => 'int',
      num _ => 'num',
      _ => 'other',
    };

void main() {
  print(describe(1));
  print(describe(1.5));
}
```

<details>
<summary>Reveal answer</summary>

**Output**

```text
int
num
```

**Why**

Switch expression cases are tested from top to bottom. `1` matches `int _` first. `1.5` does not match `int`, so it falls through to `num _`.

If `num _` were listed first, the `int` case would be unreachable, and the analyzer would report dead code. Order patterns from most specific to least specific, and keep the wildcard last.

</details>

All ten snippets were executed with Dart 3.13.7; the outputs shown are the actual program output.

## Refactoring Exercises

The “before” code is valid and runs. The problem is design, not syntax. Each solution was analyzed and executed.

### Exercise 1: A fat interface that forces a lying override

**Before**

```dart
abstract class Employee {
  void work();
  void manage();
  void writeReport();
}

class Manager implements Employee {
  @override
  void work() => print('manager works');

  @override
  void manage() => print('manager manages');

  @override
  void writeReport() => print('manager writes a report');
}

class Intern implements Employee {
  @override
  void work() => print('intern works');

  @override
  void manage() => throw UnsupportedError('an intern cannot manage');

  @override
  void writeReport() => print('intern writes a report');
}

void main() {
  final employees = <Employee>[Manager(), Intern()];
  for (final employee in employees) {
    employee.work();
    try {
      employee.manage();
    } on UnsupportedError catch (e) {
      print(e.message);
    }
  }
}
```

**Problems**

- `Employee` is a fat interface: every employee must implement `manage()`, even roles that cannot manage.
- `Intern.manage()` throws `UnsupportedError`. A caller holding an `Employee` cannot safely call `manage()`, which breaks the Liskov Substitution Principle.
- Adding a new capability forces every implementer to change.
- The type system lies: `Intern` advertises an operation that always fails at runtime.

**Task**

Split the capabilities into `Workable`, `Managerial`, and `ReportWriter`. Each role should implement only what it supports, and `main` should stay polymorphic over the smallest common capability.

**Solution**

```dart
abstract interface class Workable {
  void work();
}

abstract interface class Managerial {
  void manage();
}

abstract interface class ReportWriter {
  void writeReport();
}

class Manager implements Workable, Managerial, ReportWriter {
  @override
  void work() => print('manager works');

  @override
  void manage() => print('manager manages');

  @override
  void writeReport() => print('manager writes a report');
}

class Intern implements Workable, ReportWriter {
  @override
  void work() => print('intern works');

  @override
  void writeReport() => print('intern writes a report');
}

void main() {
  final workers = <Workable>[Manager(), Intern()];
  for (final worker in workers) {
    worker.work();
  }

  final manager = Manager();
  manager.manage();
  manager.writeReport();

  final intern = Intern();
  intern.writeReport();
}
```

**Why the solution is better**

- No method throws “not supported”; every advertised operation works.
- Callers depend only on the capability they need (Interface Segregation).
- `Manager` and `Intern` are both valid substitutes for `Workable` (Liskov Substitution).
- A new role adds a class that implements the relevant interfaces; unrelated classes do not change.

**Follow-up questions**

- If `Manager` and `Intern` share code, use composition or a shared mixin for that part, not a fat interface.
- A throwing override is usually a signal that the base abstraction is too broad. Fix the abstraction instead of documenting the exception.

### Exercise 2: Replacing a growing `if/else` with Strategy

**Before**

```dart
class ShippingCalculator {
  double cost(String method, double weight) {
    if (method == 'standard') {
      return 5 + weight * 0.5;
    } else if (method == 'express') {
      return 15 + weight * 1.5;
    } else if (method == 'overnight') {
      return 30 + weight * 3;
    }
    throw ArgumentError('unknown method: $method');
  }
}

void main() {
  final calculator = ShippingCalculator();
  print(calculator.cost('standard', 2));
  print(calculator.cost('express', 2));
}
```

**Problems**

- Every new shipping method edits `ShippingCalculator`, violating the Open/Closed Principle.
- The method is a string, so a typo is a runtime error instead of a compile-time error.
- The algorithms are entangled in one method and cannot be tested or reused in isolation.
- The class has no seam for configuration or plugins.

**Task**

Extract a `ShippingStrategy` abstraction, move each algorithm into its own class, and inject a registry of strategies into the calculator. Preserve the fast failure for unknown methods.

**Solution**

```dart
abstract interface class ShippingStrategy {
  double cost(double weight);
}

class StandardShipping implements ShippingStrategy {
  @override
  double cost(double weight) => 5 + weight * 0.5;
}

class ExpressShipping implements ShippingStrategy {
  @override
  double cost(double weight) => 15 + weight * 1.5;
}

class OvernightShipping implements ShippingStrategy {
  @override
  double cost(double weight) => 30 + weight * 3;
}

class ShippingCalculator {
  final Map<String, ShippingStrategy> _strategies;

  ShippingCalculator(Map<String, ShippingStrategy> strategies)
      : _strategies = Map.unmodifiable(strategies);

  double cost(String method, double weight) {
    final strategy = _strategies[method];
    if (strategy == null) throw ArgumentError('unknown method: $method');
    return strategy.cost(weight);
  }
}

void main() {
  final calculator = ShippingCalculator({
    'standard': StandardShipping(),
    'express': ExpressShipping(),
    'overnight': OvernightShipping(),
  });

  print(calculator.cost('standard', 2));
  print(calculator.cost('express', 2));
  print(calculator.cost('overnight', 2));
}
```

**Why the solution is better**

- Each algorithm is a small class with one responsibility and its own tests.
- Adding a method means adding a class and registering it, not editing `ShippingCalculator`.
- The registry is injected and unmodifiable, so configuration is explicit and protected.
- Unknown methods still fail fast with `ArgumentError`.
- Tests can pass a fake strategy without touching real pricing.

**Follow-up questions**

- For a small, closed set of methods, a `switch` expression is simpler. Strategy pays off when the set grows or is supplied by plugins.
- A function typedef such as `typedef ShippingCost = double Function(double weight);` is a lighter alternative to one class per strategy.
- Who owns the registry? The composition root, configuration, or a plugin loader. The calculator should not read global state.

### Exercise 3: Splitting a God class with constructor injection

**Before**

```dart
class OrderService {
  final Map<String, double> _orders = {};

  double checkout(String id, double subtotal, String coupon) {
    var total = subtotal;
    if (coupon == 'SAVE10') {
      total = subtotal * 0.9;
    } else if (coupon == 'SAVE20') {
      total = subtotal * 0.8;
    }

    _orders[id] = total;
    print('saved order $id: $total');
    print('email: receipt for $id');
    return total;
  }

  double? totalOf(String id) => _orders[id];
}

void main() {
  final service = OrderService();
  print(service.checkout('o1', 100, 'SAVE10'));
  print(service.checkout('o2', 100, ''));
  print(service.totalOf('o1'));
}
```

**Problems**

- `OrderService` has several reasons to change: pricing, persistence, and notification.
- Coupon logic is hardcoded and will grow into another conditional chain.
- Persistence is a private map inside the service; it cannot be replaced with a database or a test fake.
- `print` is the only notification channel, so tests cannot observe a receipt without capturing stdout.
- The service mixes domain decisions with infrastructure details.

**Task**

Extract an `Order` value, a `DiscountPolicy`, an `OrderRepository`, and a `ReceiptSender`. Create a `CheckoutService` that receives all three through its constructor, and wire concrete implementations in `main`.

**Solution**

```dart
class Order {
  final String id;
  final double total;
  const Order(this.id, this.total);
}

abstract interface class OrderRepository {
  void save(Order order);
}

abstract interface class ReceiptSender {
  void send(Order order);
}

abstract interface class DiscountPolicy {
  double apply(double subtotal);
}

class NoDiscount implements DiscountPolicy {
  @override
  double apply(double subtotal) => subtotal;
}

class PercentageDiscount implements DiscountPolicy {
  final double percent;
  PercentageDiscount(this.percent);

  @override
  double apply(double subtotal) => subtotal * (1 - percent / 100);
}

DiscountPolicy discountFor(String coupon) => switch (coupon) {
      'SAVE10' => PercentageDiscount(10),
      'SAVE20' => PercentageDiscount(20),
      _ => NoDiscount(),
    };

class InMemoryOrderRepository implements OrderRepository {
  final Map<String, Order> orders = {};

  @override
  void save(Order order) => orders[order.id] = order;
}

class ConsoleReceiptSender implements ReceiptSender {
  @override
  void send(Order order) => print('email: receipt for ${order.id}');
}

class CheckoutService {
  final OrderRepository _repository;
  final ReceiptSender _sender;
  final DiscountPolicy _discount;

  CheckoutService(this._repository, this._sender, this._discount);

  Order checkout(String id, double subtotal) {
    final order = Order(id, _discount.apply(subtotal));
    _repository.save(order);
    _sender.send(order);
    return order;
  }
}

void main() {
  final repository = InMemoryOrderRepository();
  final service = CheckoutService(
    repository,
    ConsoleReceiptSender(),
    discountFor('SAVE10'),
  );

  final first = service.checkout('o1', 100);
  final second = service.checkout('o2', 50);
  print('${first.id}: ${first.total}');
  print('${second.id}: ${second.total}');
  print(repository.orders.length);
}
```

**Why the solution is better**

- Pricing, persistence, and notification now change independently.
- `CheckoutService` depends on abstractions; tests can inject an in-memory repository and a fake sender.
- Discounts are composable policies selected by a small factory.
- `main` is the composition root: the only place that chooses concrete implementations.
- The domain `Order` is immutable and has no infrastructure knowledge.

**Follow-up questions**

- Model repositories around aggregates or use cases, not one generic repository per table.
- A DI container is optional. Constructor injection keeps the dependency graph explicit for a small app.
- Do not create an interface for a stable value object such as `Order` unless it genuinely needs substitution.
- What changes if receipts must be sent asynchronously? Make `ReceiptSender.send` return `Future<void>` and await it in `checkout`, or publish an event.

## Verification

Every standalone Dart snippet in this guide was extracted into a temporary project outside the repository and analyzed with Dart 3.13.7. Every standalone snippet containing `main()` was executed. The two-file library examples were assembled as two-file projects and run; the Flutter `ThemeManager` example was checked with `flutter analyze`.

## Dart OOP Cheat Sheet

A one-page reference for interviews and day-to-day Dart 3.

### Classes and constructors

| Syntax | Meaning |
| --- | --- |
| `class C {}` | Ordinary class: extend, implement, mix in |
| `abstract class C {}` | Cannot be instantiated; may mix abstract and concrete members |
| `interface class C {}` | Can be implemented, but not extended outside its library |
| `final class C {}` | Cannot be extended or implemented outside its library |
| `sealed class C {}` | Implicitly abstract; subtypes only in the same library; enables exhaustive switches |
| `base class C {}` | Subtypes must be `base`, `final`, or `sealed` |
| `mixin M {}` | Behavior for `with`; cannot be instantiated; no constructors |
| `mixin class C {}` | Usable as a class and as a mixin; trivial generative constructors only |
| `extension type E(T value)` | Zero-cost static wrapper over `T` |

| Constructor form | Meaning |
| --- | --- |
| `C(this.x)` | Field formal; assigns the field before the superclass constructor body |
| `C() : x = 0` | Initializer list |
| `C.named()` | Named constructor |
| `C() : this(0)` | Redirecting constructor; no body |
| `factory C()` | May return a subtype, cache, or validate; cannot be `async` |
| `const C()` | Compile-time constant; all fields final and initializers const |
| `C(super.x)` | Forward a parameter to the superclass constructor |

- Initializer lists run before the superclass constructor body; the constructor body runs last.
- `final` means assign once. `const` means compile-time constant. `late` means “initialize later”, and a `late` initializer is lazy.
- A `late` field read before assignment throws `LateInitializationError`.
- A factory constructor cannot be `async`; use a `static Future<T>` method for async creation.

### Inheritance, interfaces, and dispatch

- `extends`: one superclass; inherits implementation; is-a relationship.
- `implements`: any number of interfaces; inherits **no** implementation; must implement every member, including concrete ones.
- `with`: applies mixins; implementation is shared, but the class is not a subtype of the mixin in the `extends` sense.
- `@override` is optional but catches typos and signature drift.
- Return types may be covariant in an override. Parameter types may be wider (contravariant). Use the `covariant` keyword to narrow a parameter, which inserts a runtime check.
- Fields are getters, so field access is virtual: an override in a subclass is used even through a supertype reference.
- `static` members are **not** inherited and are **not** virtual. Call them through the declaring class; `B.staticMember` does not reach `A`'s member.
- Avoid calling overridable methods from constructors; subclass state may not be initialized yet.

### Mixins and linearization

For `class C extends S with M1, M2, M3`, the chain is:

```text
C -> M3 -> M2 -> M1 -> S -> Object
```

- The last mixin in the `with` list is closest to the class and wins conflicts.
- `super` in a mixin calls the next implementation in the chain, not necessarily the superclass.
- `on Base` restricts where a mixin can be applied and lets it rely on `Base` members.
- A plain mixin cannot extend a class or another mixin; it can `implement` interfaces.
- A plain class cannot be used with `with` in Dart 3; use a `mixin` or `mixin class`.
- A `mixin class` cannot extend a class other than `Object`.

### Equality, `hashCode`, and immutability

- `a == b`: value equality, overridable. `identical(a, b)`: same object.
- Override `==` and `hashCode` together. Equal objects must have equal hash codes.
- Unequal objects may share a hash code; collisions are allowed.
- Use `Object.hash(a, b)` for fields and `Object.hashAll(iterable)` for collections.
- `runtimeType == other.runtimeType` keeps subclasses from comparing equal to a parent; `is` is more permissive.
- `const` canonicalization can make `identical` true for equal constant expressions. It does not create `==` equality by itself.
- Mutable fields used in `hashCode` are dangerous as `Map` keys or `Set` elements.
- `final` protects the reference, not the object. Use `List.unmodifiable`, `Map.unmodifiable`, and defensive copies.
- `copyWith` with nullable fields is ambiguous: `null` may mean “unchanged” or “set to null”. Use a sentinel, an `Optional<T>`, or code generation.

### Generics

- `<T extends Bound>` constrains `T`; inside the generic, members of `Bound` are available.
- Dart generics are reified: `List<Dog>` and `List<Cat>` are distinguishable at runtime.
- Generic classes are covariant: `List<Dog>` is assignable to `List<Animal>`.
- Covariance is safe for reads but unsafe for writes; adding a `Cat` to a widened `List<Dog>` throws `TypeError`.
- Prefer `List<Animal>` from the start, or copy to a new list, instead of widening a mutable collection.
- `covariant` on a parameter permits a narrower override and inserts a runtime check.
- You cannot instantiate `T()`; pass a factory function or creator object.

### Records and patterns

- Positional record: `(int, String)`. Named record: `({int id, String name})`.
- Record fields are final; records have structural `==` and `hashCode`; they have no methods or constructors.
- Equality is shallow: fields are compared with `==`. A `List` field therefore compares by identity.
- Name a record with `typedef Point = ({double x, double y});`.
- Object pattern: `Circle(:final radius)`.
- List pattern: `[int a, int b]`. Map pattern: `{'id': int id}`.
- Guard: `int n when n > 0`. Wildcard: `_`.
- `if (value case {'id': int id})` works outside `switch`.
- A `sealed` hierarchy plus a `switch` expression gives exhaustiveness checking: adding a subtype forces every switch to update.

### Extensions and extension types

- Extensions are resolved statically from the receiver's static type; they are not virtual.
- Extensions can add methods, getters, setters, operators, and static members; not fields or constructors.
- Extensions can target nullable types.
- Conflicting extensions require an explicit override, e.g. `StringX(value).member`, or hiding an import.
- An extension type has one representation value and is erased at runtime.
- Extension types can declare getters, methods, and operators, but no extra instance state.
- An extension type can implement an interface only if its representation type already satisfies that interface.
- Two extension types over the same representation are distinct at compile time but identical at runtime.
- `is` checks the representation type, so `42 is UserId` is true and cannot validate an extension type.

### SOLID and dependency injection

| Principle | One-line rule |
| --- | --- |
| Single Responsibility | One reason to change per class |
| Open/Closed | Add behavior by adding code, not editing stable code |
| Liskov Substitution | A subtype must honor the supertype contract; no surprise throws |
| Interface Segregation | Small, role-specific interfaces beat one fat interface |
| Dependency Inversion | Depend on abstractions, not concrete infrastructure |

- Favor composition over inheritance unless there is a real is-a relationship.
- Constructor injection makes dependencies explicit and testable.
- `main` (or the app bootstrap) is the composition root.
- A service locator hides dependencies and complicates tests; prefer passing dependencies.
- Do not abstract stable value objects or pure functions just to follow a pattern.

### Design patterns at a glance

| Pattern | Intent | Dart notes |
| --- | --- | --- |
| Singleton | Exactly one instance | Private constructor + `static final`; per isolate, hidden global state |
| Factory | Hide construction and choose a subtype | `factory` constructor or static method; cannot be `async` |
| Repository | Isolate domain from storage | Interface + implementation; model per aggregate |
| Strategy | Swap algorithms at runtime | Interface or function typedef; select in the composition root |
| Observer | Notify subscribers of changes | `Stream`, `ChangeNotifier`, `ValueNotifier` are idiomatic; always unsubscribe |
| Adapter | Make one interface fit another | Object adapter is the norm in single-inheritance Dart |

### Ten traps to remember

1. Overriding `==` without `hashCode` breaks `Set` and `Map`.
2. Mutating a field used in `hashCode` loses the key in hash collections.
3. `final` does not make a list, map, or object immutable.
4. Records compare collection fields by identity, not deeply.
5. Extensions are chosen statically; runtime type does not change the choice.
6. Adding to a widened generic list can throw `TypeError`.
7. Static members are not inherited and cannot be called through a subclass or instance.
8. A `late` field read before assignment throws; a `late` initializer is lazy.
9. `const` canonicalization is not the same as overriding `==`.
10. A fat interface that forces a throwing override is a design bug, not an implementation detail.
