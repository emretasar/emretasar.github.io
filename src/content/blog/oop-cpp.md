---
title: "Object-Oriented Programming in Modern C++ for Beginners: Abstraction, Encapsulation, Inheritance and Polymorphism"
description: "A plain-language guide to OOP in modern C++: classes and objects, public, protected and private, the four principles (abstraction, encapsulation, inheritance and polymorphism), virtual functions, override, abstract classes, and when to prefer composition, with compilable examples and interview-ready definitions."
publishedAt: 2026-11-21
draft: false
tags: [cpp, modern-cpp, oop, classes, abstraction, encapsulation, inheritance, polymorphism]
---

# Object-Oriented Programming in Modern C++ for Beginners: Abstraction, Encapsulation, Inheritance and Polymorphism

> **TL;DR:** A **class** bundles data and the operations on that data into your own type. OOP rests on four principles. **Abstraction**: show *what* a class does, hide *how* it does it. **Encapsulation**: keep the data **private** and offer a small set of **public** functions, so the class can protect its rules (its *invariants*). **Inheritance**: build a new class on top of an existing one. **Polymorphism**: treat different types through one common interface, using **virtual** functions. Use inheritance for real "is-a" relationships only; for everything else, build classes out of other classes (**composition**).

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

This post starts with the basics: **classes, objects and access specifiers**. Then it goes through the four principles of OOP one by one: **abstraction**, **encapsulation**, **inheritance** and **polymorphism**. The [conclusion](#conclusion) sums up each principle in a few sentences you can use in an interview.

The details of constructors, destructors, copying and moving have their own post: [Special Member Functions and Rule of 0-3-5](/blog/special-member-functions-cpp).

## Contents

- [Object-Oriented Programming in Modern C++ for Beginners: Abstraction, Encapsulation, Inheritance and Polymorphism](#object-oriented-programming-in-modern-c-for-beginners-abstraction-encapsulation-inheritance-and-polymorphism)
  - [Contents](#contents)
  - [1. What is a class?](#1-what-is-a-class)
    - [class vs. struct](#class-vs-struct)
  - [2. Members: data and functions](#2-members-data-and-functions)
    - [Every object has its own state](#every-object-has-its-own-state)
    - [const member functions](#const-member-functions)
  - [3. Access specifiers: public, protected and private](#3-access-specifiers-public-protected-and-private)
    - [protected: shared with derived classes](#protected-shared-with-derived-classes)
  - [4. Abstraction: show what, hide how](#4-abstraction-show-what-hide-how)
    - [Interface vs. implementation](#interface-vs-implementation)
    - [Header and source files](#header-and-source-files)
  - [5. Encapsulation: making classes hard to misuse](#5-encapsulation-making-classes-hard-to-misuse)
    - [Start in a valid state](#start-in-a-valid-state)
    - [Protect your invariants](#protect-your-invariants)
    - [Offer operations, not raw data](#offer-operations-not-raw-data)
    - [Signs of a clean interface](#signs-of-a-clean-interface)
    - [Abstraction vs. encapsulation](#abstraction-vs-encapsulation)
  - [6. Inheritance](#6-inheritance)
    - [The "is-a" test](#the-is-a-test)
  - [7. Polymorphism and virtual functions](#7-polymorphism-and-virtual-functions)
    - [override: let the compiler check you](#override-let-the-compiler-check-you)
    - [final: no further overriding](#final-no-further-overriding)
    - [The virtual destructor rule](#the-virtual-destructor-rule)
  - [8. Abstract classes: pure interfaces](#8-abstract-classes-pure-interfaces)
  - [9. Composition vs. inheritance](#9-composition-vs-inheritance)
    - [Why composition is often better](#why-composition-is-often-better)
    - [Flexible composition](#flexible-composition)
  - [10. Common mistakes](#10-common-mistakes)
  - [11. Cheat sheet](#11-cheat-sheet)
  - [Conclusion](#conclusion)
    - [The four principles of OOP, interview-ready](#the-four-principles-of-oop-interview-ready)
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

## 3. Access specifiers: public, protected and private

**Access specifiers** decide who can use which members. C++ has three:

- **`public:`** members can be used by anyone.
- **`protected:`** members can be used by the class itself and by classes that inherit from it (*derived classes*).
- **`private:`** members can only be used by the class's own member functions.

| Who can use the member? | `public` | `protected` | `private` |
|---|---|---|---|
| The class itself | ✅ | ✅ | ✅ |
| A derived class | ✅ | ✅ | ❌ |
| Everyone else | ✅ | ❌ | ❌ |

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

### protected: shared with derived classes

`protected` only matters once another class **inherits** from yours (inheritance is explained in section 6). It says: *"derived classes may use this, but the outside world may not."*

```cpp
#include <iostream>

class Sensor
{
public:
    double value() const { return value_; }   // for everyone

protected:
    void store(double value)                  // for Sensor and derived classes
    {
        if (value >= 0.0)
            value_ = value;
    }

private:
    double value_{0.0};                       // for Sensor only
};

class DistanceSensor : public Sensor   // DistanceSensor inherits from Sensor
{
public:
    void measure()
    {
        store(4.2);        // OK: store() is protected, and this is a derived class
        // value_ = 4.2;   // error: value_ is private, even for derived classes
    }
};

int main()
{
    DistanceSensor sensor;
    sensor.measure();
    std::cout << sensor.value() << '\n';   // 4.2
    // sensor.store(1.0);   // error: store() is protected
}
```

Notice that the data itself is still `private`. With protected *data*, any derived class could change it freely and skip the check in `store()`. Private data with protected *functions* keeps the base class in control of its own rules.

The simple default rule:

> **Keep data private. Make functions public only if users truly need them, and protected only if derived classes do.**

## 4. Abstraction: show what, hide how

**Abstraction** means showing *what* a class can do and hiding *how* it does it. Think of a coffee machine: you press a button and get coffee. You don't need to know how it heats the water or grinds the beans.

A class can work the same way:

```cpp
#include <iostream>

class CoffeeMachine
{
public:
    void make_coffee()   // the "button": all that users need to know
    {
        heat_water();
        grind_beans();
        brew();
    }

private:                 // the details: hidden from users
    void heat_water() { std::cout << "heating water\n"; }
    void grind_beans() { std::cout << "grinding beans\n"; }
    void brew() { std::cout << "brewing\n"; }
};

int main()
{
    CoffeeMachine machine;
    machine.make_coffee();   // one simple call
}
```

Users call one function. The steps behind it, and their order, are not their problem. You already rely on this every day: you call `push_back()` on a `std::vector` without thinking about how it manages its memory.

### Interface vs. implementation

Take the `Temperature` class from section 3. Like every class, it has two sides:

- The **interface** is the public part: *what* users can do (`set_celsius`, `celsius`, `fahrenheit`).
- The **implementation** is the private part: *how* the class does it (storing a `double` in Celsius).

Users only depend on the interface. So you can change the implementation later without breaking anyone. Maybe you decide to store Kelvin internally: as long as `celsius()` and `fahrenheit()` still return the right numbers, no other code needs to change.

If `celsius_` were public, someone somewhere would write `t.celsius_ = ...`, and you could never change it again.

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

Abstraction can go one step further: a class that describes *only* the "what", with no "how" at all. In C++, you build that with an **abstract class**. It needs virtual functions, so we'll get to it in section 8.

## 5. Encapsulation: making classes hard to misuse

**Encapsulation** means keeping data and the functions that work on it together in one class, and controlling who can touch that data. It's not secrecy for its own sake. It's about **protecting the rules** of the class, so that it's always in a valid state no matter how it's used.

### Start in a valid state

An **invariant** is a rule that must *always* be true for a valid object: "the balance is never negative", "width and height are positive", "begin is not after end".

The first place to protect an invariant is the **constructor**, the function that runs automatically when an object is created. It has the same name as the class and no return type:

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

The part after the colon is the **member initializer list**: it gives the members their starting values. Throwing from a constructor means the object is **never created**. So there's no such thing as a half-valid `Rectangle` floating around.

### Protect your invariants

A valid start isn't enough: the object also has to *stay* valid. Here's a weak design:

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

> 💡 The `explicit` keyword stops the compiler from silently turning a plain `int` into a `Percentage`. Use it on constructors that take a single argument.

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
- **Dangerous operations are impossible.** Hide what shouldn't be touched (`private`), and don't offer what shouldn't be done.

> **The goal of encapsulation:** make the right way easy and the wrong way impossible (or at least hard).

### Abstraction vs. encapsulation

These two are easy to mix up, because both of them hide something. The difference is *what* they hide, and *why*:

| | Abstraction | Encapsulation |
|---|---|---|
| Hides | complexity | data |
| Question | *What* can this object do? | *Who* may change its data? |
| Goal | easy to use | hard to misuse |
| Tools in C++ | public functions, abstract classes | classes, `private`, `protected` |

`CoffeeMachine` is mostly about abstraction: one button instead of three steps. `BankAccount` is mostly about encapsulation: nobody can touch `balance_` directly. Good classes usually do both.

## 6. Inheritance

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
- The derived class's constructor must construct the base part, in its **initializer list**: `: Animal{std::move(name)}`. (`std::move` hands the string over instead of copying it.)
- `Dog` can't touch `Animal`'s **private** members directly (it uses the public `name()` instead). If `Animal` wanted to share something with derived classes but nobody else, it would make it **`protected`** (section 3).

### The "is-a" test

Public inheritance means **"is-a"**: a `Dog` *is an* `Animal`. Anywhere an `Animal` is expected, a `Dog` should work just as well.

Before inheriting, say the sentence out loud:

- "A dog **is an** animal." ✅ Inheritance fits.
- "A car **is an** engine." ❌ No! A car **has an** engine. That's composition (section 9).

## 7. Polymorphism and virtual functions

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

This is **run-time polymorphism**: the right function is chosen while the program runs. C++ also has **compile-time polymorphism**, where the compiler chooses: function overloading (same name, different parameters) and [templates](/blog/templates-cpp). In OOP, "polymorphism" usually means the run-time kind.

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

A **destructor** (`~Base()`) runs automatically when an object is destroyed and cleans up after it. If a class is meant to be used polymorphically (it has virtual functions and you'll delete derived objects through a base pointer), **its destructor must be virtual**:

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

> **Rule:** a base class with virtual functions gets a virtual destructor. `virtual ~Base() = default;` is enough (`= default` asks the compiler to write the normal version).

## 8. Abstract classes: pure interfaces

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

An abstract class with only pure virtual functions is an **interface**: a contract that says "anything that claims to be a `Shape` can tell you its area". Code like `total_area` depends only on that contract, never on concrete classes. This is the abstraction from section 4 in its purest form: all *what*, no *how*.

## 9. Composition vs. inheritance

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

## 10. Common mistakes

| Mistake | Why it hurts | Do this instead |
|---|---|---|
| Public data members in classes with rules | Anyone can break the invariants | Private data, public operations |
| `protected` data members | Every derived class can break the invariants | Private data, `protected` functions |
| Missing `const` on reading functions | Can't use the object through `const&` | Mark every read-only member function `const` |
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

## 11. Cheat sheet

- **Class** = your own type: data + functions. **Object** = one instance of it.
- `class` members are private by default, `struct` members public. Use `struct` for plain data.
- **`public`**: everyone. **`protected`**: the class and its derived classes. **`private`**: the class only.
- **Keep data `private`**, expose a small public interface. Mark read-only functions **`const`**.
- **Abstraction**: show *what*, hide *how*.
- **Encapsulation**: protect invariants (starting in the constructor), offer meaningful operations, make misuse hard.
- **Inheritance** = "is-a". **Composition** = "has-a". Prefer composition.
- **`virtual`** + **`override`** = polymorphism through references and pointers.
- Polymorphic base class → **virtual destructor**.
- **Pure virtual** (`= 0`) makes a class abstract: an interface.
- Beware **slicing**: never copy derived objects into base-class values.

## Conclusion

Object-oriented programming in C++ isn't really about syntax. It's about **designing types that protect themselves**. A good class offers a simple interface (abstraction) and keeps every object valid no matter how it's used (encapsulation). Inheritance and virtual functions add one more tool: the ability to write code against a general interface and let different types plug into it (polymorphism).

Modern C++ adds an important dose of restraint. Prefer composition to inheritance. Prefer small interfaces to big ones. Prefer shallow hierarchies to deep ones. Use `private`, `const`, `override` and `final` to let the compiler catch your mistakes.

If you remember just one question from this post, make it this one: ***"Can someone use my class to create an invalid object?"*** If the answer is no, you've designed a good class.

**Try it yourself:** write a `Temperature` class that stores Kelvin internally, can never go below absolute zero, and offers `celsius()`, `fahrenheit()` and `kelvin()` getters. Then change the internal storage to Celsius, and check that no code using the class needs to change.

### The four principles of OOP, interview-ready

"What are the four principles of OOP?" is a classic interview question. Here's a short answer for each one, with an example you can give.

**1. Abstraction: show what, hide how**

Abstraction means showing only what an object does and hiding how it does it. Users get a simple interface and don't need to know the details behind it. In C++, we do this with public functions and abstract classes.

*Example:* you call `make_coffee()` on a coffee machine without knowing how it heats the water.

**2. Encapsulation: keep the data safe**

Encapsulation means keeping data and the functions that work on it together in one class, and controlling access to that data. In C++, we make the data `private` and let users change it only through public functions, so the object always stays valid.

*Example:* a `BankAccount` offers `deposit()` and `withdraw()`, but nobody can set the balance directly.

**3. Inheritance: build on an existing class**

Inheritance means creating a new class from an existing one. The derived class gets the members of the base class, can add its own, and can override virtual functions. It should describe an "is-a" relationship.

*Example:* a `Dog` is an `Animal`. It can `eat()` like every animal, and it adds its own `bark()`.

**4. Polymorphism: one interface, many behaviors**

Polymorphism means the same function call can do different things depending on the object's real type. In C++, we do this with virtual functions: we call the function through a base class pointer or reference, and the derived class's version runs. Overloading and templates are the compile-time kind of polymorphism.

*Example:* calling `area()` through a `Shape` pointer gives the right result for both a `Circle` and a `Square`.

> 💡 A common follow-up is *"What's the difference between abstraction and encapsulation?"* Short answer: abstraction hides **complexity**, so the class is easy to use. Encapsulation hides **data**, so the class is hard to misuse.

---

*If you found this useful, share it with someone who's still making every member `public`. Earlier in this series: [Special Member Functions and Rule of 0-3-5](/blog/special-member-functions-cpp), which covers constructors, destructors, copying and moving, and [RAII in C++](/blog/raii-cpp), which shows how classes manage resources. Related: [C++ Templates](/blog/templates-cpp), the other big way C++ lets you write reusable code.*

### Further reading

- [Classes on cppreference](https://en.cppreference.com/w/cpp/language/classes)
- [Access specifiers on cppreference](https://en.cppreference.com/w/cpp/language/access)
- [Virtual functions on cppreference](https://en.cppreference.com/w/cpp/language/virtual)
- [Abstract classes on cppreference](https://en.cppreference.com/w/cpp/language/abstract_class)
- [C++ Core Guidelines: Classes and class hierarchies](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#S-class)
- [C++ Core Guidelines: C.35, a base class destructor should be public and virtual, or protected and non-virtual](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rc-dtor-virtual)
