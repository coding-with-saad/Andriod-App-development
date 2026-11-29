# Dart Syntax -- Quick Revision Notes

A beginner-friendly reference guide covering the basic syntax of Dart
programming language.

------------------------------------------------------------------------

## 1. Basic Dart Program

``` dart
void main() {
  print("Hello World");
}
```

-   `void` -- Function does not return a value.
-   `main()` -- Entry point of the program.
-   `{ }` -- Defines a code block.
-   `print()` -- Displays output.
-   `;` -- Ends a statement.

## 2. Variables

``` dart
String name = "Saad";
int age = 22;
double height = 5.8;
bool isStudent = true;

var city = "Rawalpindi";
final country = "Pakistan";
const pi = 3.14;
```

**Common data types:** - `String` -- Text - `int` -- Whole numbers -
`double` -- Decimal numbers - `bool` -- True or false - `var` -- Type is
inferred by Dart - `final` -- Assigned only once - `const` --
Compile-time constant

## 3. Comments

``` dart
// Single-line comment

/*
  Multi-line
  comment
*/
```

## 4. Conditions

### If-Else

``` dart
int age = 20;

if (age >= 18) {
  print("Adult");
} else {
  print("Minor");
}
```

### Else If

``` dart
int marks = 75;

if (marks >= 80) {
  print("A Grade");
} else if (marks >= 60) {
  print("B Grade");
} else {
  print("C Grade");
}
```

### Switch

``` dart
String day = "Monday";

switch (day) {
  case "Monday":
    print("Start of week");
    break;

  case "Friday":
    print("Weekend is near");
    break;

  default:
    print("Regular day");
}
```

## 5. Loops

### For Loop

``` dart
for (int i = 1; i <= 5; i++) {
  print(i);
}
```

### While Loop

``` dart
int i = 1;

while (i <= 5) {
  print(i);
  i++;
}
```

### Do-While Loop

``` dart
int i = 1;

do {
  print(i);
  i++;
} while (i <= 5);
```

## 6. Functions

### Basic Function

``` dart
void greet() {
  print("Hello Saad");
}

void main() {
  greet();
}
```

### Function with Parameters

``` dart
void greet(String name) {
  print("Hello $name");
}
```

### Function with Return Value

``` dart
int add(int a, int b) {
  return a + b;
}

void main() {
  int result = add(10, 20);
  print(result);
}
```

### Arrow Function

``` dart
int square(int number) => number * number;
```

### Optional Positional Parameters

``` dart
void greet(String name, [String? city]) {
  print("Hello $name");
  print(city ?? "City not provided");
}
```

### Named Parameters

``` dart
void student({required String name, int age = 18}) {
  print(name);
  print(age);
}

void main() {
  student(name: "Saad", age: 22);
}
```

## 7. Collections

### List

``` dart
List<String> names = ["Ali", "Ahmed", "Saad"];

print(names[0]);

names.add("Usman");
names.remove("Ali");
print(names.length);
```

### Set

``` dart
Set<int> numbers = {1, 2, 3, 4, 4};

numbers.add(5);
numbers.remove(2);

print(numbers);
```

### Map

``` dart
Map<String, dynamic> student = {
  "name": "Saad",
  "age": 22,
  "isStudent": true,
};

print(student["name"]);
```

## 8. Classes & Objects

### Basic Class

``` dart
class Student {
  String name = "Saad";
  int age = 22;

  void display() {
    print(name);
    print(age);
  }
}

void main() {
  Student student = Student();
  student.display();
}
```

### Constructor

``` dart
class Student {
  String name;
  int age;

  Student(this.name, this.age);

  void display() {
    print(name);
    print(age);
  }
}

void main() {
  Student student = Student("Saad", 22);
  student.display();
}
```

### Inheritance

``` dart
class Animal {
  void eat() {
    print("Animal is eating");
  }
}

class Dog extends Animal {
  void bark() {
    print("Dog is barking");
  }
}
```

### Method Overriding

``` dart
class Animal {
  void sound() {
    print("Animal sound");
  }
}

class Dog extends Animal {
  @override
  void sound() {
    print("Bark");
  }
}
```

## 9. Exception Handling

### Try-Catch

``` dart
void main() {
  try {
    int result = 10 ~/ 0;
    print(result);
  } catch (e) {
    print("Something went wrong: $e");
  }
}
```

### Finally

``` dart
try {
  print("Executing code");
} catch (e) {
  print("Error occurred");
} finally {
  print("Execution completed");
}
```

## 10. Async & Await

``` dart
Future<String> getData() async {
  await Future.delayed(Duration(seconds: 2));
  return "Data received";
}

void main() async {
  String result = await getData();
  print(result);
}
```

**Important keywords:** - `Future` -- Represents a value available in
the future. - `async` -- Marks an asynchronous function. - `await` --
Waits for an asynchronous operation.

## 11. Streams

``` dart
Stream<int> countNumbers() async* {
  for (int i = 1; i <= 5; i++) {
    yield i;
  }
}

void main() async {
  await for (int number in countNumbers()) {
    print(number);
  }
}
```

**Important keywords:** - `Stream` -- Provides multiple asynchronous
values over time. - `async*` -- Defines an asynchronous generator. -
`yield` -- Sends a value through a stream. - `await for` -- Listens to
stream values.

## 12. Sound Null Safety

### Nullable Variable

``` dart
String? name;
```

### Non-Nullable Variable

``` dart
String name = "Saad";
```

### Null-Coalescing Operator (`??`)

``` dart
String? name;

print(name ?? "Unknown");
```

### Null-Aware Assignment (`??=`)

``` dart
String? name;

name ??= "Saad";
```

### Null Assertion (`!`)

``` dart
String? name = "Saad";

print(name!.length);
```

Use `!` only when you are certain the value is not null. Otherwise, a
runtime error can occur.

## 13. Important Dart Syntax Symbols

  Symbol        Purpose
  ------------- ------------------------------------
  `;`           Ends a statement
  `{ }`         Defines a code block
  `( )`         Function parameters and conditions
  `[ ]`         List elements and indexing
  `< >`         Generic types
  `//`          Single-line comment
  `/* */`       Multi-line comment
  `=`           Assignment
  `==`          Equality comparison
  `!=`          Not equal
  `=>`          Arrow function
  `.`           Access properties and methods
  `?`           Nullable type / null-aware syntax
  `!`           Null assertion
  `??`          Null-coalescing operator
  `??=`         Null-aware assignment
  `$variable`   String interpolation
  `...`         Spread operator

## 14. Quick Revision Checklist

-   [ ] Basic Dart Program
-   [ ] Variables and Data Types
-   [ ] Comments
-   [ ] Conditions (if-else, switch)
-   [ ] Loops (for, while, do-while)
-   [ ] Functions and Parameters
-   [ ] Collections (List, Set, Map)
-   [ ] Classes and Objects
-   [ ] Constructors and Inheritance
-   [ ] Exception Handling
-   [ ] Async & Await
-   [ ] Streams
-   [ ] Sound Null Safety

------------------------------------------------------------------------

**Official Dart Documentation:** https://dart.dev/language

**Purpose:** Keep this file as a quick syntax reference while learning
Dart and developing Flutter applications.
