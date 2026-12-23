---
title: "Object-Oriented Programming in Modern C++ for Beginners: Classes, Constructors, Encapsulation and Polymorphism"
description: "A plain-language guide to OOP in modern C++: classes and objects, public and private, constructors, destructors and initializer lists, = default and = delete, encapsulation and invariants, inheritance, virtual functions, override, abstract classes, and when to prefer composition, with compilable examples."
publishedAt: 2026-11-21
draft: false
tags: [cpp, modern-cpp, oop, classes, inheritance, polymorphism]
---

# Object-Oriented Programming in Modern C++ for Beginners: Classes, Constructors, Encapsulation and Polymorphism

> **TL;DR:** A **class** bundles data and the operations on that data into your own type. Keep the data **private** and offer a small set of **public** functions, so the class can protect its rules (its *invariants*). A **constructor** makes sure every object starts in a valid state; a **destructor** cleans up automatically when the object dies. **Inheritance** with **virtual** functions lets you treat different types through one common interface (polymorphism). Use it for real "is-a" relationships only; for everything else, build classes out of other classes (**composition**).

Here's a bank account written without classes:

```cpp
#include <iostream>

double balance = 0.0;

void deposit(double amount) { balance += amount; }

int main()
{
    deposit(100.0);
    balance = -5000.0;   // nothing stops anyone from doing this
    std::cout << balance << '\n';
}
```

Two problems. First, the data (`balance`) and the operation (`deposit`) are separate; nothing says they belong together. Second, **anyone can change the balance to anything**, including values that make no sense. In a big program, finding *who* set the balance to `-5000` means searching every line that touches it.

A class fixes both:

```cpp
#include <iostream>

class BankAccount
{
public:
    void deposit(double amount)
    {
        if (amount > 0.0)
            balance_ += amount;
    }

    double balance() const { return balance_; }

private:
    double balance_{0.0};   // only the class itself can touch this
};

int main()
{
    BankAccount account;
    account.deposit(100.0);
    // account.balance_ = -5000.0;   // error: balance_ is private
    std::cout << account.balance() << '\n';   // 100
}
```

Now the data and the operations live together, and the class **decides** what's allowed. That's the heart of object-oriented programming (OOP).

This post walks through OOP in modern C++ in four steps: **classes and objects**, **constructors and destructors**, **encapsulation** (designing classes that are hard to misuse), and **inheritance and polymorphism**.

## Contents

- [Object-Oriented Programming in Modern C++ for Beginners: Classes, Constructors, Encapsulation and Polymorphism](#object-oriented-programming-in-modern-c-for-beginners-classes-constructors-encapsulation-and-polymorphism)
  - [Contents](#contents)
  - [1. What is a class?](#1-what-is-a-class)
    - [class vs. struct](#class-vs-struct)
  - [2. Members: data and functions](#2-members-data-and-functions)
    - [Every object has its own state](#every-object-has-its-own-state)
    - [const member functions](#const-member-functions)
  - [3. public and private](#3-public-and-private)
    - [Interface vs. implementation](#interface-vs-implementation)
    - [Header and source files](#header-and-source-files)
  - [4. Constructors: starting life in a valid state](#4-constructors-starting-life-in-a-valid-state)
    - [Several constructors](#several-constructors)
    - [The default constructor](#the-default-constructor)
    - [Constructors protect invariants](#constructors-protect-invariants)
    - [explicit: no surprise conversions](#explicit-no-surprise-conversions)
  - [5. Member initializer lists](#5-member-initializer-lists)
    - [Watch the order!](#watch-the-order)
  - [6. Destructors: cleaning up automatically](#6-destructors-cleaning-up-automatically)
    - [Why this matters: RAII](#why-this-matters-raii)
  - [7. = default and = delete](#7--default-and--delete)
    - [= default: "please generate the normal version"](#-default-please-generate-the-normal-version)
    - [= delete: "this operation is forbidden"](#-delete-this-operation-is-forbidden)
  - [8. A first look at copy and move](#8-a-first-look-at-copy-and-move)
  - [9. Encapsulation: making classes hard to misuse](#9-encapsulation-making-classes-hard-to-misuse)
    - [Protect your invariants](#protect-your-invariants)
    - [Offer operations, not raw data](#offer-operations-not-raw-data)
    - [Signs of a clean interface](#signs-of-a-clean-interface)
  - [10. Inheritance](#10-inheritance)
    - [The "is-a" test](#the-is-a-test)
  - [11. Virtual functions and polymorphism](#11-virtual-functions-and-polymorphism)
    - [override: let the compiler check you](#override-let-the-compiler-check-you)
    - [final: no further overriding](#final-no-further-overriding)
    - [The virtual destructor rule](#the-virtual-destructor-rule)
  - [12. Abstract classes: pure interfaces](#12-abstract-classes-pure-interfaces)
  - [13. Composition vs. inheritance](#13-composition-vs-inheritance)
    - [Why composition is often better](#why-composition-is-often-better)
    - [Flexible composition](#flexible-composition)
  - [14. Common mistakes](#14-common-mistakes)
  - [15. Cheat sheet](#15-cheat-sheet)
  - [Conclusion](#conclusion)
    - [Further reading](#further-reading)

## 1. What is a class?

A **class** is a type you design yourself. It groups together:

- **data** that describes the *state* of something, and
- **functions** that describe what you can *do* with it.

A class is a **blueprint**. An **object** is one actual thing built from that blueprint. Just like `int` is a type and `int x = 5;` creates a variable, `Point` is a type and `Point p;` creates an object.

```cpp
#include <iostream>

class Point
{
public:
    int x{0};
    int y{0};
};

int main()
{
    Point p;       // p is an object of type Point
    p.x = 10;
    p.y = 20;

    Point q;       // q is a different object, with its own x and y
    std::cout << p.x << ", " << p.y << " / " << q.x << ", " << q.y << '\n';   // 10, 20 / 0, 0
}
```

### class vs. struct

In C++, `class` and `struct` are almost identical. The only difference is the default visibility:

- In a `class`, members are **private** by default.
- In a `struct`, members are **public** by default.

A common convention: use `struct` for simple bundles of data with no rules (like a `Point` or a `Color`), and `class` when the type has rules to protect.

## 2. Members: data and functions

A class has two main kinds of **members**:

- **data members** (member variables), which store the object's state;
- **member functions** (methods), which work on that state.

```cpp
#include <iostream>

class Rectangle
{
public:
    void set_width(int width) { width_ = width; }
    void set_height(int height) { height_ = height; }

    int area() const { return width_ * height_; }

private:
    int width_{0};    // the trailing _ is just a naming habit for members
    int height_{0};
};

int main()
{
    Rectangle r;
    r.set_width(10);
    r.set_height(5);
    std::cout << r.area() << '\n';   // 50
}
```

### Every object has its own state

Two objects of the same class don't share their data:

```cpp
#include <iostream>

class Counter
{
public:
    void increment() { ++value_; }
    int get() const { return value_; }

private:
    int value_{0};
};

int main()
{
    Counter a;
    Counter b;

    a.increment();
    a.increment();
    b.increment();

    std::cout << a.get() << ' ' << b.get() << '\n';   // 2 1
}
```

How does `increment()` know *which* counter to change? Every member function receives a hidden pointer called **`this`** that points to the object it was called on. When you write `a.increment()`, inside the function `this` points to `a`, and `++value_` really means `++this->value_`.

### const member functions

Notice the `const` after `get()` and `area()`:

```cpp
int get() const { return value_; }
```

That `const` is a promise: *"this function doesn't change the object."* The compiler enforces it: if you try to modify a member inside, it's an error. And only `const` functions can be called on `const` objects:

```cpp
#include <iostream>

class Counter
{
public:
    void increment() { ++value_; }
    int get() const { return value_; }

private:
    int value_{0};
};

void show(const Counter& c)   // c is read-only here
{
    std::cout << c.get() << '\n';   // OK: get() is const
    // c.increment();               // error: increment() is not const
}

int main()
{
    Counter c;
    c.increment();
    show(c);
}
```

> 💡 Good habit: mark every member function that only *reads* as `const`. It documents intent and lets your class be used through `const` references, which is how objects are usually passed around.

## 3. public and private

**Access specifiers** decide who can use which members:

- **`public:`** members can be used by anyone.
- **`private:`** members can only be used by the class's own member functions.

An access specifier applies to every member after it, until the next one.

```cpp
class Temperature
{
public:                                   // everything below is public...
    void set_celsius(double value) { celsius_ = value; }
    double celsius() const { return celsius_; }
    double fahrenheit() const { return celsius_ * 9.0 / 5.0 + 32.0; }

private:                                  // ...until here: everything below is private
    double celsius_{0.0};
};

int main()
{
    Temperature t;
    t.set_celsius(25.0);
    // t.celsius_ = 25.0;   // error: celsius_ is private
    return t.fahrenheit() > 0 ? 0 : 1;
}
```

### Interface vs. implementation

This split gives every class two sides:

- The **interface** is the public part: *what* users can do (`set_celsius`, `celsius`, `fahrenheit`).
- The **implementation** is the private part: *how* the class does it (storing a `double` in Celsius).

Users only depend on the interface. So you can change the implementation later without breaking anyone. Maybe you decide to store Kelvin internally: as long as `celsius()` and `fahrenheit()` still return the right numbers, no other code needs to change.

If `celsius_` were public, someone somewhere would write `t.celsius_ = ...`, and you could never change it again.

The simple default rule:

> **Keep data private. Make functions public only if users truly need them.**

### Header and source files

In real projects, a class is usually split across two files: the **header** (`.hpp`) shows the interface, and the **source** file (`.cpp`) contains the implementation.

```cpp
// counter.hpp: what users see
#pragma once

class Counter
{
public:
    void increment();
    int get() const;

private:
    int value_{0};
};
```

```cpp
// counter.cpp: how it works
#include "counter.hpp"

void Counter::increment() { ++value_; }   // Counter:: says "this belongs to Counter"
int Counter::get() const { return value_; }
```

Other files just `#include "counter.hpp"` and use the class.

## 4. Constructors: starting life in a valid state

A **constructor** is a special member function that runs **automatically when an object is created**. Its job: put the object into a valid starting state. It has the same name as the class and **no return type** (not even `void`).

```cpp
#include <iostream>
#include <string>

class Person
{
public:
    Person(const std::string& name, int age)   // constructor
        : name_{name}, age_{age}
    {
    }

    void print() const { std::cout << name_ << " (" << age_ << ")\n"; }

private:
    std::string name_;
    int age_;
};

int main()
{
    Person p("Ada", 36);   // the constructor runs right here
    p.print();             // Ada (36)

    // Person q;           // error: there's no constructor without arguments
}
```

With this constructor, it's **impossible** to create a `Person` without a name and age. That's the real power of constructors: they make incomplete objects impossible.

### Several constructors

A class can have several constructors with different parameters (this is called *overloading*):

```cpp
#include <iostream>
#include <string>

class Person
{
public:
    Person() = default;                              // no arguments: use the defaults below
    Person(const std::string& name, int age) : name_{name}, age_{age} {}

    void print() const { std::cout << name_ << " (" << age_ << ")\n"; }

private:
    std::string name_{"Unknown"};   // default member initializers
    int age_{0};
};

int main()
{
    Person a;
    Person b("Grace", 45);
    a.print();   // Unknown (0)
    b.print();   // Grace (45)
}
```

### The default constructor

A **default constructor** is one that can be called with **no arguments**. Watch out for this rule:

> If you write **any** constructor yourself, the compiler **stops** generating the default one for you.

That's why `Person q;` failed in the first example. If you want both, add `Person() = default;` as shown above.

**Default member initializers** (`int age_{0};`) are the modern way to give members sensible starting values. They're used by every constructor that doesn't set that member itself, so you write the defaults only once.

### Constructors protect invariants

An **invariant** is a rule that must *always* be true for a valid object: "the balance is never negative", "width and height are positive", "begin is not after end". The constructor is where invariants are first established:

```cpp
#include <iostream>
#include <stdexcept>

class Rectangle
{
public:
    Rectangle(int width, int height) : width_{width}, height_{height}
    {
        if (width <= 0 || height <= 0)
            throw std::invalid_argument("width and height must be positive");
    }

    int area() const { return width_ * height_; }

private:
    int width_;
    int height_;
};

int main()
{
    Rectangle r(10, 5);
    std::cout << r.area() << '\n';   // 50

    try
    {
        Rectangle bad(10, -5);       // refused: the object is never created
    }
    catch (const std::invalid_argument& e)
    {
        std::cout << "error: " << e.what() << '\n';
    }
}
```

Throwing from a constructor means the object is **never created**. So there's no such thing as a half-valid `Rectangle` floating around.

### explicit: no surprise conversions

A constructor with one parameter can be used by the compiler for **automatic conversions**, which sometimes leads to surprises:

```cpp
class Meters
{
public:
    explicit Meters(double value) : value_{value} {}
    double value() const { return value_; }

private:
    double value_;
};

void run(Meters distance) { (void)distance; }

int main()
{
    run(Meters{5.0});   // clear and intentional
    // run(5.0);        // error thanks to 'explicit': 5.0 of what? meters? feet?
}
```

> 💡 Rule of thumb: mark single-argument constructors `explicit` unless you really want implicit conversion.

## 5. Member initializer lists

The part after the colon in a constructor is the **member initializer list**:

```cpp
Point(int x, int y) : x_{x}, y_{y} {}
//                  ^^^^^^^^^^^^^^ member initializer list
```

Why not just assign in the body?

```cpp
Point(int x, int y)
{
    x_ = x;   // works, but...
    y_ = y;
}
```

Because by the time the body runs, **every member has already been created**. Assigning in the body means "create it with a default value, then overwrite it". The initializer list creates each member **directly with the right value**. For an `int` the difference is tiny, but for a `std::string` or a vector it avoids wasted work.

More importantly, some members **can't** be assigned later, so they **must** be set in the initializer list:

- `const` members
- reference members (`int&`)
- members whose type has no default constructor
- base classes (see section 10)

```cpp
#include <iostream>
#include <string>
#include <utility>

class Config
{
public:
    Config(std::string name, int version, int& counter)
        : name_{std::move(name)}, version_{version}, counter_{counter}
    {
        ++counter_;
    }

    void print() const { std::cout << name_ << " v" << version_ << '\n'; }

private:
    std::string name_;
    const int version_;   // const: must be set in the initializer list
    int& counter_;        // reference: must be set in the initializer list
};

int main()
{
    int configs_created = 0;
    Config c("app", 3, configs_created);
    c.print();                               // app v3
    std::cout << configs_created << '\n';    // 1
}
```

### Watch the order!

Members are always initialized **in the order they are declared in the class**, *not* in the order you write them in the list:

```cpp
#include <iostream>

class Example
{
public:
    Example() : b_{2}, a_{b_ + 1} {}   // looks like b_ is set first... it isn't!

    void print() const { std::cout << a_ << ' ' << b_ << '\n'; }

private:
    int a_;   // declared first, so initialized first: uses b_ before b_ has a value!
    int b_;
};
```

Here `a_` is initialized first and reads `b_`, which doesn't have a value yet: undefined behavior. Compilers warn about this (`-Wall` on GCC/Clang). **Always write the initializer list in declaration order.**

## 6. Destructors: cleaning up automatically

A **destructor** runs **automatically when an object is destroyed**. Its name is the class name with a tilde (`~`) in front. It has no parameters and no return type, and there's only one per class.

For a local object, "destroyed" means "goes out of scope" (reaches the closing `}`):

```cpp
#include <iostream>

class Trace
{
public:
    explicit Trace(const char* name) : name_{name} { std::cout << "construct " << name_ << '\n'; }
    ~Trace() { std::cout << "destroy " << name_ << '\n'; }

private:
    const char* name_;
};

int main()
{
    Trace a("A");
    Trace b("B");
    std::cout << "end of main\n";
}   // destructors run here
```

Output:

```text
construct A
construct B
end of main
destroy B
destroy A
```

Notice the order: **objects are destroyed in reverse order of creation**. `B` was built on top of `A`, so it's taken down first.

### Why this matters: RAII

Destructors are how C++ cleans up resources: memory, files, locks, network connections. The pattern is:

- the **constructor acquires** the resource,
- the **destructor releases** it.

Because the destructor runs automatically (even when an exception is thrown), cleanup can never be forgotten. This idea is called **RAII**, and it's covered in depth in the [RAII article](/blog/raii-cpp) of this series.

```cpp
#include <iostream>
#include <string>

class FileHandle
{
public:
    explicit FileHandle(const std::string& name) : name_{name}
    {
        std::cout << "opening " << name_ << '\n';   // acquire
    }

    ~FileHandle()
    {
        std::cout << "closing " << name_ << '\n';   // release, automatically
    }

private:
    std::string name_;
};

int main()
{
    FileHandle file("data.txt");
    std::cout << "working with the file...\n";
}   // "closing data.txt" happens here, guaranteed
```

> 💡 In practice, most of your classes won't need a destructor at all. If your members are things like `std::string`, `std::vector` and `std::unique_ptr`, they already clean up after themselves. Write a destructor only for a class that directly owns a raw resource.

## 7. = default and = delete

The compiler can write some special member functions for you automatically: the default constructor, the destructor, and the copy and move operations. Modern C++ lets you control this explicitly.

### = default: "please generate the normal version"

```cpp
class Settings
{
public:
    Settings() = default;   // use the compiler's version (with the defaults below)

private:
    int width_{800};
    int height_{600};
    bool fullscreen_{false};
};

int main()
{
    Settings s;
    (void)s;
}
```

It says clearly: "I know this exists, and the standard behavior is what I want."

### = delete: "this operation is forbidden"

Some objects should **never be copied**. Think of an object that represents a unique open file or a network connection: two copies would both try to close the same thing. `= delete` turns copying into a compile error:

```cpp
#include <iostream>

class UniqueResource
{
public:
    UniqueResource() = default;

    UniqueResource(const UniqueResource&) = delete;              // no copy construction
    UniqueResource& operator=(const UniqueResource&) = delete;   // no copy assignment

    void use() const { std::cout << "using the resource\n"; }
};

int main()
{
    UniqueResource r;
    r.use();
    // UniqueResource copy = r;   // error: copying is deleted
}
```

The compiler now stops anyone who tries, with a clear message. That's far better than a crash at run time.

> 💡 The special member functions are a family: destructor, copy constructor, copy assignment, move constructor and move assignment. If you write or delete one of them, think about the others too. The best case is the **Rule of Zero**: write none of them, and let your members (strings, vectors, smart pointers) handle everything.

## 8. A first look at copy and move

Objects can be **copied** and **moved**.

**Copying** creates a new, independent object with the same value:

```cpp
#include <iostream>
#include <string>

class Book
{
public:
    explicit Book(std::string title) : title_{std::move(title)} {}
    void set_title(std::string title) { title_ = std::move(title); }
    void print() const { std::cout << title_ << '\n'; }

private:
    std::string title_;
};

int main()
{
    Book a("Modern C++");
    Book b = a;              // copy: b gets its own string
    b.set_title("Changed");

    a.print();   // Modern C++ (unchanged)
    b.print();   // Changed
}
```

**Moving** creates a new object by **taking over** the resources of an old one that's no longer needed. Instead of copying a million characters, the new string simply takes the old string's memory:

```cpp
#include <iostream>
#include <string>
#include <utility>

int main()
{
    std::string a = "a very long text that would be expensive to copy...";
    std::string b = std::move(a);   // b takes a's memory; no characters are copied

    std::cout << "b = " << b << '\n';
    std::cout << "a is now " << (a.empty() ? "empty" : "not empty") << '\n';   // usually empty
}
```

After a move, the old object is still valid but in an unspecified state (for a string, usually empty). You can give it a new value or let it be destroyed, but don't rely on its old content.

Some types can be **moved but not copied**. That's how `std::unique_ptr` works: there's only ever one owner, but ownership can be handed over:

```cpp
class MoveOnly
{
public:
    MoveOnly() = default;

    MoveOnly(const MoveOnly&) = delete;              // no copying
    MoveOnly& operator=(const MoveOnly&) = delete;

    MoveOnly(MoveOnly&&) = default;                  // moving is fine
    MoveOnly& operator=(MoveOnly&&) = default;
};

int main()
{
    MoveOnly a;
    MoveOnly b = static_cast<MoveOnly&&>(a);   // same as std::move(a)
    (void)b;
}
```

Copy and move semantics are a big topic of their own; for now, remember: **copy duplicates, move transfers**.

## 9. Encapsulation: making classes hard to misuse

**Encapsulation** means hiding the inner details of a class behind a well-designed interface. It's not secrecy for its own sake. It's about **protecting the rules** of the class, so that it's always in a valid state no matter how it's used.

### Protect your invariants

Here's a weak design:

```cpp
class Percentage
{
public:
    int value;   // anyone can set it to 150 or -20
};

int main()
{
    Percentage p{150};   // nonsense, but allowed
    return p.value > 100 ? 0 : 1;
}
```

And a better one. The class guarantees that the value is *always* between 0 and 100, because every path that sets it goes through the same check:

```cpp
#include <algorithm>
#include <iostream>

class Percentage
{
public:
    explicit Percentage(int value) : value_{clamp(value)} {}

    void set(int value) { value_ = clamp(value); }
    int get() const { return value_; }

private:
    static int clamp(int value) { return std::clamp(value, 0, 100); }

    int value_;
};

int main()
{
    Percentage p(150);
    std::cout << p.get() << "%\n";   // 100%

    p.set(-20);
    std::cout << p.get() << "%\n";   // 0%
}
```

Whether out-of-range values should be **clamped** (as here) or **rejected** with an exception or an error result is a design choice. What matters is that the class decides, in one place, and nobody can bypass it.

### Offer operations, not raw data

Instead of asking *"which fields should I expose?"*, ask *"what does the user need to do?"*. Compare:

```cpp
#include <iostream>

class BankAccount
{
public:
    explicit BankAccount(double initial_balance)
        : balance_{initial_balance > 0.0 ? initial_balance : 0.0}
    {
    }

    void deposit(double amount)
    {
        if (amount > 0.0)
            balance_ += amount;
    }

    bool withdraw(double amount)   // return value tells the caller if it worked
    {
        if (amount <= 0.0 || amount > balance_)
            return false;
        balance_ -= amount;
        return true;
    }

    double balance() const { return balance_; }

private:
    double balance_;
};

int main()
{
    BankAccount account(200.0);

    if (account.withdraw(50.0))
        std::cout << "remaining: " << account.balance() << '\n';   // 150

    if (!account.withdraw(1000.0))
        std::cout << "not enough money\n";
}
```

There's no `set_balance()`. You can't put the account into a nonsense state, because **the interface only offers meaningful operations**: deposit, withdraw, check the balance. And `withdraw` tells you whether it succeeded, so failures can't go unnoticed.

### Signs of a clean interface

- **Small.** Every public function is a promise you must keep forever. Offer only what's needed.
- **Meaningful names.** `deposit()` and `withdraw()`, not `update(int mode, double x)`.
- **Const-correct.** Reading functions are `const`; only changing functions aren't.
- **Complete objects only.** Required data comes through the constructor, so objects are never half-built.
- **Failures are visible.** Return `bool`, `std::optional`, `std::expected`, or throw, but never fail silently.
- **Dangerous operations are impossible.** Delete what shouldn't be done (`= delete`), hide what shouldn't be touched (`private`).

> **The goal of encapsulation:** make the right way easy and the wrong way impossible (or at least hard).

## 10. Inheritance

**Inheritance** lets you create a new class (the **derived** class) based on an existing one (the **base** class). The derived class gets all the base class's members, and can add its own.

```cpp
#include <iostream>
#include <string>

class Animal
{
public:
    explicit Animal(std::string name) : name_{std::move(name)} {}

    void eat() const { std::cout << name_ << " is eating\n"; }
    const std::string& name() const { return name_; }

private:
    std::string name_;
};

class Dog : public Animal   // Dog inherits from Animal
{
public:
    explicit Dog(std::string name) : Animal{std::move(name)} {}   // initialize the base part

    void bark() const { std::cout << name() << " says woof!\n"; }   // new behavior
};

int main()
{
    Dog d("Rex");
    d.eat();    // inherited from Animal
    d.bark();   // Dog's own
}
```

A few things to notice:

- `class Dog : public Animal` means "Dog is a kind of Animal". Use **`public`** inheritance for this; it's by far the most common form.
- The derived class's constructor must construct the base part, in its **initializer list**: `: Animal{std::move(name)}`.
- `Dog` can't touch `Animal`'s **private** members directly (it uses the public `name()` instead). If you want derived classes (but nobody else) to access something, there's a third access level: **`protected`**.

### The "is-a" test

Public inheritance means **"is-a"**: a `Dog` *is an* `Animal`. Anywhere an `Animal` is expected, a `Dog` should work just as well.

Before inheriting, say the sentence out loud:

- "A dog **is an** animal." ✅ Inheritance fits.
- "A car **is an** engine." ❌ No! A car **has an** engine. That's composition (section 13).

## 11. Virtual functions and polymorphism

Inheritance becomes really powerful with **virtual functions**. A virtual function can be **overridden** by a derived class, and when you call it through a reference or pointer to the base class, **the derived version runs**.

```cpp
#include <iostream>
#include <memory>
#include <vector>

class Shape
{
public:
    virtual ~Shape() = default;   // important! see below

    virtual double area() const { return 0.0; }
    virtual const char* name() const { return "shape"; }
};

class Circle : public Shape
{
public:
    explicit Circle(double r) : r_{r} {}
    double area() const override { return 3.14159 * r_ * r_; }
    const char* name() const override { return "circle"; }

private:
    double r_;
};

class Square : public Shape
{
public:
    explicit Square(double side) : side_{side} {}
    double area() const override { return side_ * side_; }
    const char* name() const override { return "square"; }

private:
    double side_;
};

int main()
{
    std::vector<std::unique_ptr<Shape>> shapes;
    shapes.push_back(std::make_unique<Circle>(1.0));
    shapes.push_back(std::make_unique<Square>(2.0));

    for (const auto& s : shapes)   // each s is a Shape pointer...
        std::cout << s->name() << ": " << s->area() << '\n';   // ...but the right version runs
}
```

Output:

```text
circle: 3.14159
square: 4
```

The loop only knows about `Shape`. It has no idea circles and squares exist. Yet each object does the right thing. This is **polymorphism** ("many forms"): one interface, many behaviors.

Why is that useful? Because you can add a `Triangle` tomorrow **without changing the loop**, or any other code that works with `Shape`s. The code that *uses* shapes is separated from the code that *defines* them.

> 💡 Behind the scenes, each object with virtual functions carries a hidden pointer to a table of its class's functions (the *vtable*). A virtual call looks up the right function in that table at run time. It's a tiny cost, and it's why non-virtual functions are the default in C++.

### override: let the compiler check you

Always write **`override`** on functions that are meant to override a base class function. It costs nothing and catches a sneaky class of bugs:

```cpp
class Base
{
public:
    virtual ~Base() = default;
    virtual void process(int value) const { (void)value; }
};

class Derived : public Base
{
public:
    // void process(long value) const override {}   // error: doesn't override anything!
    void process(int value) const override { (void)value; }   // correct
};

int main()
{
    Derived d;
    d.process(1);
}
```

Without `override`, the wrong signature (`long` instead of `int`) would silently create a **new, unrelated** function, and calls through a `Base&` would never reach it. With `override`, the compiler tells you immediately.

### final: no further overriding

`final` stops further inheritance or overriding:

```cpp
class Shape
{
public:
    virtual ~Shape() = default;
    virtual void draw() const {}
};

class Circle final : public Shape   // nobody can inherit from Circle
{
public:
    void draw() const override {}
};

// class Ellipse : public Circle {};   // error: Circle is final

int main() {}
```

You can also mark a single function `final` (`void draw() const final;`) to stop derived classes from overriding just that one.

### The virtual destructor rule

If a class is meant to be used polymorphically (it has virtual functions and you'll delete derived objects through a base pointer), **its destructor must be virtual**:

```cpp
#include <iostream>
#include <memory>

class Base
{
public:
    virtual ~Base() { std::cout << "~Base\n"; }   // virtual!
};

class Derived : public Base
{
public:
    ~Derived() override { std::cout << "~Derived\n"; }
};

int main()
{
    std::unique_ptr<Base> p = std::make_unique<Derived>();
}   // prints ~Derived, then ~Base
```

Without `virtual` on `~Base()`, deleting a `Derived` through a `Base*` is undefined behavior, and in practice usually only `~Base` runs, so the derived part is never cleaned up. One word fixes it.

> **Rule:** a base class with virtual functions gets a virtual destructor. `virtual ~Base() = default;` is enough.

## 12. Abstract classes: pure interfaces

Sometimes the base class has no sensible default. What's the area of a generic "shape"? Rather than returning a fake `0.0`, you can make the function **pure virtual** with `= 0`:

```cpp
#include <iostream>
#include <memory>
#include <vector>

class Shape
{
public:
    virtual ~Shape() = default;
    virtual double area() const = 0;   // pure virtual: no implementation here
};

class Circle : public Shape
{
public:
    explicit Circle(double r) : r_{r} {}
    double area() const override { return 3.14159 * r_ * r_; }

private:
    double r_;
};

class Rectangle : public Shape
{
public:
    Rectangle(double w, double h) : w_{w}, h_{h} {}
    double area() const override { return w_ * h_; }

private:
    double w_;
    double h_;
};

double total_area(const std::vector<std::unique_ptr<Shape>>& shapes)
{
    double total = 0.0;
    for (const auto& s : shapes)
        total += s->area();
    return total;
}

int main()
{
    // Shape s;   // error: can't create an object of an abstract class

    std::vector<std::unique_ptr<Shape>> shapes;
    shapes.push_back(std::make_unique<Circle>(1.0));
    shapes.push_back(std::make_unique<Rectangle>(2.0, 3.0));

    std::cout << "total area: " << total_area(shapes) << '\n';   // 9.14159
}
```

A class with at least one pure virtual function is **abstract**:

- You **can't create objects** of it directly.
- Every derived class **must** implement the pure virtual functions (or it's abstract too).
- You **can** use pointers and references to it, which is the whole point.

An abstract class with only pure virtual functions is an **interface**: a contract that says "anything that claims to be a `Shape` can tell you its area". Code like `total_area` depends only on that contract, never on concrete classes.

## 13. Composition vs. inheritance

Inheritance is powerful, but it's often overused. The alternative is **composition**: building a class *out of* other objects, by making them members.

- **Inheritance** = "is-a": a `Circle` is a `Shape`.
- **Composition** = "has-a": a `Car` has an `Engine`.

```cpp
#include <iostream>

class Engine
{
public:
    void start() const { std::cout << "engine started\n"; }
};

// ❌ Wrong: a car is not an engine
// class Car : public Engine {};

// ✅ Right: a car has an engine
class Car
{
public:
    void drive() const
    {
        engine_.start();
        std::cout << "car is driving\n";
    }

private:
    Engine engine_;   // composition: the engine is a member
};

int main()
{
    Car car;
    car.drive();
}
```

### Why composition is often better

| | Inheritance | Composition |
|---|---|---|
| Relationship | "is-a" | "has-a" |
| Coupling | tight: derived classes depend on the base's details | loose: only the member's public interface is used |
| Flexibility | fixed when you compile | parts can be swapped or changed |
| Exposes | everything public from the base | only what you choose to forward |
| Typical risk | deep, fragile class hierarchies | slightly more forwarding code |

A classic trap is inheriting **just to reuse code**. If `Stack` inherits from `std::vector`, users can suddenly call `insert()` in the middle of your stack, breaking its rules. With a `std::vector` **member**, you expose only `push`, `pop` and `top`.

### Flexible composition

Composition combines nicely with interfaces. Here a `Logger` *has a* destination, and the destination can be swapped without changing `Logger` at all:

```cpp
#include <iostream>
#include <memory>
#include <string>

class Output   // interface
{
public:
    virtual ~Output() = default;
    virtual void write(const std::string& text) = 0;
};

class ConsoleOutput : public Output
{
public:
    void write(const std::string& text) override { std::cout << "[console] " << text << '\n'; }
};

class MemoryOutput : public Output
{
public:
    void write(const std::string& text) override { buffer_ += text + '\n'; }
    const std::string& contents() const { return buffer_; }

private:
    std::string buffer_;
};

class Logger
{
public:
    explicit Logger(std::unique_ptr<Output> out) : out_{std::move(out)} {}
    void log(const std::string& message) { out_->write(message); }

private:
    std::unique_ptr<Output> out_;   // Logger HAS an output
};

int main()
{
    Logger console_logger(std::make_unique<ConsoleOutput>());
    console_logger.log("hello");   // [console] hello

    auto memory = std::make_unique<MemoryOutput>();
    MemoryOutput* view = memory.get();     // keep a non-owning pointer to inspect it
    Logger test_logger(std::move(memory));
    test_logger.log("captured for a test");
    std::cout << view->contents();         // captured for a test
}
```

This uses both tools where each fits best: **inheritance** for the "is-a" relationship (`ConsoleOutput` is an `Output`), and **composition** for the "has-a" relationship (`Logger` has an `Output`).

> **Guideline:** prefer composition. Use public inheritance when there's a true "is-a" relationship and you want polymorphism. Keep hierarchies shallow.

## 14. Common mistakes

| Mistake | Why it hurts | Do this instead |
|---|---|---|
| Public data members in classes with rules | Anyone can break the invariants | Private data, public operations |
| Missing `const` on reading functions | Can't use the object through `const&` | Mark every read-only member function `const` |
| Assigning in the constructor body | Double work; impossible for `const`/reference members | Use the member initializer list |
| Initializer list in a different order than declarations | Members are initialized in *declaration* order; may read garbage | Keep both in the same order |
| Expecting a default constructor after writing another one | The compiler stops generating it | Add `ClassName() = default;` |
| Single-argument constructor without `explicit` | Surprise implicit conversions | Mark it `explicit` |
| Base class without a virtual destructor | Deleting through a base pointer is undefined behavior | `virtual ~Base() = default;` |
| Forgetting `override` | A typo silently creates a new function | Always write `override` |
| Inheriting just to reuse code | Tight coupling, leaks the base's interface | Composition |
| **Object slicing**: `Base b = derived;` | The derived part is cut off; virtual calls use `Base` | Use `Base&`, `Base*` or smart pointers |
| Deep inheritance hierarchies | Hard to understand and change | Shallow hierarchies, interfaces, composition |
| Raw `new`/`delete` for polymorphic objects | Leaks and double deletes | `std::unique_ptr<Base>` with `std::make_unique<Derived>()` |

That **slicing** row deserves a closer look, because it surprises almost everyone:

```cpp
#include <iostream>

class Base
{
public:
    virtual ~Base() = default;
    virtual void hello() const { std::cout << "Base\n"; }
};

class Derived : public Base
{
public:
    void hello() const override { std::cout << "Derived\n"; }
};

int main()
{
    Derived d;

    Base sliced = d;     // copies only the Base part: the object IS a Base now
    sliced.hello();      // Base

    Base& ref = d;       // a reference to the real object
    ref.hello();         // Derived
}
```

Polymorphism only works through **references and pointers**. Copying a derived object into a base-class *value* cuts it down to just the base part.

## 15. Cheat sheet

- **Class** = your own type: data + functions. **Object** = one instance of it.
- `class` members are private by default, `struct` members public. Use `struct` for plain data.
- **Keep data `private`**, expose a small public interface. Mark read-only functions **`const`**.
- **Constructor**: same name as the class, no return type, makes the object valid. Use the **initializer list** (in declaration order).
- Writing any constructor removes the implicit default constructor; bring it back with `= default`.
- Mark single-argument constructors **`explicit`**.
- **Destructor** (`~Name`): runs automatically, in reverse order of creation. The basis of RAII.
- **`= default`** asks for the normal version; **`= delete`** forbids an operation (e.g. copying).
- **Copy** duplicates, **move** transfers. Prefer the **Rule of Zero**.
- **Encapsulation**: protect invariants, offer meaningful operations, make misuse hard.
- **Inheritance** = "is-a". **Composition** = "has-a". Prefer composition.
- **`virtual`** + **`override`** = polymorphism through references and pointers.
- Polymorphic base class → **virtual destructor**.
- **Pure virtual** (`= 0`) makes a class abstract: an interface.
- Beware **slicing**: never copy derived objects into base-class values.

## Conclusion

Object-oriented programming in C++ isn't really about syntax. It's about **designing types that protect themselves**. A good class starts every object in a valid state (constructors), keeps it valid no matter how it's used (encapsulation and invariants), and cleans up after itself automatically (destructors). Inheritance and virtual functions add one more tool: the ability to write code against a general interface and let different types plug into it.

Modern C++ adds an important dose of restraint. Prefer composition to inheritance. Prefer small interfaces to big ones. Prefer letting members manage themselves (the Rule of Zero) over writing special functions by hand. Use `override`, `final`, `= delete` and `explicit` to let the compiler catch your mistakes.

If you remember just one question from this post, make it this one: ***"Can someone use my class to create an invalid object?"*** If the answer is no, you've designed a good class.

**Try it yourself:** write a `Temperature` class that stores Kelvin internally, can never go below absolute zero, and offers `celsius()`, `fahrenheit()` and `kelvin()` getters. Then change the internal storage to Celsius, and check that no code using the class needs to change.

---

*If you found this useful, share it with someone who's still making every member `public`. Earlier in this series: [RAII in C++](/blog/raii-cpp), which goes deeper into destructors, move semantics and the Rule of Zero, and [C++ Templates](/blog/templates-cpp), the other big way C++ lets you write reusable code.*

### Further reading

- [Classes on cppreference](https://en.cppreference.com/w/cpp/language/classes)
- [Constructors and member initializer lists on cppreference](https://en.cppreference.com/w/cpp/language/constructor)
- [Virtual functions on cppreference](https://en.cppreference.com/w/cpp/language/virtual)
- [C++ Core Guidelines: Classes and class hierarchies](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#S-class)
- [C++ Core Guidelines: C.35, a base class destructor should be public and virtual, or protected and non-virtual](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rc-dtor-virtual)
