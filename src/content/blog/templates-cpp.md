---
title: "C++ Templates for Beginners: Write It Once, Use It With Any Type (Plus Type Traits and Concepts)"
description: "A plain-language guide to generic programming in modern C++: function and class templates, non-type parameters, type deduction and CTAD, type traits like is_same, is_integral, remove_reference and decay, and C++20 concepts with requires clauses, with compilable examples."
publishedAt: 2026-12-19
draft: false
tags: [cpp, modern-cpp, templates, generic-programming, type-traits, concepts, cpp20]
---

# C++ Templates for Beginners: Write It Once, Use It With Any Type (Plus Type Traits and Concepts)

> **TL;DR:** A **template** is a recipe the compiler uses to write code for you. You write `maximum<T>` once, and the compiler creates `maximum<int>`, `maximum<double>`, `maximum<std::string>` as needed, each one as fast as if you'd written it by hand. **Type traits** (`<type_traits>`) let a template *ask questions about types* at compile time ("is `T` an integer?"). **Concepts** (C++20) let a template *state its requirements* up front ("`T` must be an integer"), which turns pages of confusing errors into one clear message.

Suppose you need a function that returns the larger of two values. For `int`s:

```cpp
int maximum(int a, int b)
{
    return (a < b) ? b : a;
}
```

Then you need it for `double`. Then for `std::string`. Then for your own `Money` type. Each time you copy the function, change the type, and hope you didn't introduce a typo in one of the copies. When you find a bug, you have to fix it in every copy.

The logic is *identical* every time. Only the type changes. So C++ lets you write the logic **once**, with the type left as a blank to fill in:

```cpp
template <typename T>
T maximum(const T& a, const T& b)
{
    return (a < b) ? b : a;
}
```

That's a **template**. It's the foundation of **generic programming**, and it's everywhere in modern C++: `std::vector<int>`, `std::unique_ptr<Widget>`, `std::optional<std::string>` and `std::sort` are all templates. Once you understand them, a huge part of the standard library suddenly makes sense.

This post covers templates from the ground up, then two tools that make them smarter and safer: **type traits** and **concepts**.

## Contents

1. [Function templates](#1-function-templates)
2. [How templates really work](#2-how-templates-really-work)
3. [Type deduction: letting the compiler fill in the blanks](#3-type-deduction-letting-the-compiler-fill-in-the-blanks)
4. [Class templates](#4-class-templates)
5. [Non-type template parameters](#5-non-type-template-parameters)
6. [Why generic programming is worth it](#6-why-generic-programming-is-worth-it)
7. [Type traits: asking questions about types](#7-type-traits-asking-questions-about-types)
8. [Transforming types: remove_reference and decay](#8-transforming-types-remove_reference-and-decay)
9. [The problem concepts solve](#9-the-problem-concepts-solve)
10. [Concepts: stating what a template needs](#10-concepts-stating-what-a-template-needs)
11. [Writing your own concepts](#11-writing-your-own-concepts)
12. [Common mistakes](#12-common-mistakes)
13. [Cheat sheet](#13-cheat-sheet)

## 1. Function templates

A function template starts with `template <typename T>`. `T` is a **template parameter**: a placeholder for a type that will be chosen later. You can then use `T` inside the function anywhere you'd normally write a type.

```cpp
#include <iostream>
#include <string>

template <typename T>
T maximum(const T& a, const T& b)
{
    return (a < b) ? b : a;
}

int main()
{
    std::cout << maximum(10, 20) << '\n';                                  // 20
    std::cout << maximum(3.14, 2.71) << '\n';                              // 3.14
    std::cout << maximum(std::string("Alpha"), std::string("Beta")) << '\n';  // Beta
}
```

One definition, three different types. You didn't have to tell the compiler which type to use: it looked at the arguments and worked it out.

> 💡 `typename` and `class` mean exactly the same thing in a template parameter list: `template <class T>` is identical to `template <typename T>`. Most modern code uses `typename`.

### More than one type parameter

A template can have several parameters. Here the two arguments may have different types, and `auto` lets the compiler figure out the result type:

```cpp
#include <iostream>

template <typename T1, typename T2>
auto add(T1 a, T2 b)
{
    return a + b;   // int + double gives double
}

int main()
{
    std::cout << add(10, 2.5) << '\n';   // 12.5
}
```

### Choosing the type yourself

Usually the compiler works out `T` on its own. You can also say it explicitly with angle brackets:

```cpp
#include <iostream>

template <typename T>
T square(T value)
{
    return value * value;
}

int main()
{
    std::cout << square(5) << '\n';           // T deduced as int: 25
    std::cout << square<double>(2.5) << '\n'; // T given explicitly: 6.25
    std::cout << square<double>(3) << '\n';   // 3 is converted to double: 9
}
```

### Templates and normal functions together

Templates can live alongside ordinary functions with the same name. When both match equally well, the compiler **prefers the normal (non-template) function**:

```cpp
#include <iostream>

void print(int value)
{
    std::cout << "normal function: " << value << '\n';
}

template <typename T>
void print(const T& value)
{
    std::cout << "template: " << value << '\n';
}

int main()
{
    print(42);     // normal function: 42 (exact match, non-template wins)
    print(3.14);   // template: 3.14 (only the template fits a double exactly)
}
```

This is handy when one particular type needs special handling.

## 2. How templates really work

Here's the most important mental model: **a template is not code. It's a recipe for code.**

When the compiler sees `maximum(10, 20)`, it takes the recipe, replaces `T` with `int`, and writes a real function, as if you had typed:

```cpp
int maximum(const int& a, const int& b)
{
    return (a < b) ? b : a;
}
```

This step is called **instantiation**, and the resulting function is an **instantiation** (or *specialization*) of the template. Every different type you use creates another one. If you never use a template with `double`, no `double` version is ever generated.

A few important consequences follow:

- **No speed cost.** The generated function is just as fast as the hand-written one. This is what C++ programmers mean by **zero-overhead abstraction**: you get the convenience without paying for it at run time.
- **The type must support every operation the template uses.** `maximum` uses `<`. If `T` has no `<`, instantiation fails with a compile error.
- **Templates usually live in header files.** The compiler needs the full recipe wherever the template is used, so you can't hide the body in a `.cpp` file like you would with a normal function.
- **Templates are not macros.** A macro is blind text replacement. A template is fully understood and type-checked by the compiler.

Here's what happens when a type doesn't support a required operation:

```cpp
#include <iostream>

template <typename T>
T maximum(const T& a, const T& b)
{
    return (a < b) ? b : a;
}

struct Point
{
    int x;
    int y;
};

int main()
{
    std::cout << maximum(1, 2) << '\n';   // fine

    // Point p{1, 2}, q{3, 4};
    // maximum(p, q);   // compile error: no operator< for Point
}
```

That's a good thing: the mistake is caught by the compiler, not at run time. The not-so-good thing is that the error message can be long and confusing. Concepts (section 10) fix that.

## 3. Type deduction: letting the compiler fill in the blanks

**Type deduction** is how the compiler figures out `T` from the arguments you pass.

```cpp
#include <iostream>

template <typename T>
T minimum(const T& a, const T& b)
{
    return (a < b) ? a : b;
}

int main()
{
    std::cout << minimum(7, 3) << '\n';       // T = int
    std::cout << minimum(2.5, 9.1) << '\n';   // T = double
}
```

### When deduction fails

What about `minimum(10, 2.5)`? The first argument says `T = int`, the second says `T = double`. `T` can only be one type, so the compiler gives up with an error. It does **not** quietly convert one of them.

You have three ways out:

```cpp
#include <iostream>

template <typename T>
T minimum(const T& a, const T& b)
{
    return (a < b) ? a : b;
}

int main()
{
    // minimum(10, 2.5);                             // error: T can't be both int and double

    std::cout << minimum<double>(10, 2.5) << '\n';   // 1. say T explicitly
    std::cout << minimum(10.0, 2.5) << '\n';         // 2. make the types match
    // 3. or redesign the template with two type parameters, like add() above
}
```

### Class template argument deduction (CTAD)

For **class** templates, you traditionally had to spell out the types: `std::pair<int, std::string>`. Since C++17, the compiler can deduce them from the constructor arguments too. This is called **CTAD**:

```cpp
#include <iostream>
#include <string>
#include <utility>
#include <vector>

int main()
{
    std::pair p(10, std::string("Compiler"));   // deduced: std::pair<int, std::string>
    std::vector v{1, 2, 3};                      // deduced: std::vector<int>

    std::cout << p.first << ' ' << p.second << ' ' << v.size() << '\n';
}
```

### A peek at forwarding references

You'll often see template functions that take `T&&`:

```cpp
template <typename T>
void inspect(T&& value);
```

When `T` is deduced, `T&&` is special: it's a **forwarding reference** that can bind to *anything*, both named variables (lvalues) and temporaries (rvalues), and it remembers which one it got. This is the building block of "perfect forwarding" (`std::forward`), which lets a function pass its arguments on to another function exactly as it received them. It's an advanced topic, but now you'll recognize it when you see it.

## 4. Class templates

A **class template** describes a whole family of classes. You've been using them all along: `std::vector<T>`, `std::array<T, N>`, `std::optional<T>`, `std::unique_ptr<T>`.

Let's write a simple one:

```cpp
#include <iostream>
#include <string>

template <typename T>
class Box
{
public:
    explicit Box(const T& value) : value_(value) {}

    const T& get() const { return value_; }
    void set(const T& value) { value_ = value; }

private:
    T value_;
};

int main()
{
    Box<int> a(100);
    Box<std::string> b("Modern C++");

    std::cout << a.get() << '\n';   // 100
    std::cout << b.get() << '\n';   // Modern C++
}
```

An important detail: **`Box<int>` and `Box<std::string>` are completely different classes.** They're generated from the same recipe, but you can't assign one to the other, and they share nothing at run time.

### Several type parameters

```cpp
#include <iostream>
#include <string>

template <typename K, typename V>
class KeyValue
{
public:
    KeyValue(const K& key, const V& value) : key_(key), value_(value) {}

    const K& key() const { return key_; }
    const V& value() const { return value_; }

private:
    K key_;
    V value_;
};

int main()
{
    KeyValue<int, std::string> item(1, "Compiler");
    std::cout << item.key() << ": " << item.value() << '\n';   // 1: Compiler
}
```

### Defining member functions outside the class

You can define members outside the class body, but each definition must repeat the template header, and the class name gets its parameters (`Holder<T>::`):

```cpp
#include <iostream>

template <typename T>
class Holder
{
public:
    explicit Holder(const T& value);
    void show() const;

private:
    T value_;
};

template <typename T>
Holder<T>::Holder(const T& value) : value_(value) {}

template <typename T>
void Holder<T>::show() const
{
    std::cout << value_ << '\n';
}

int main()
{
    Holder<int> h(50);
    h.show();   // 50
}
```

Remember: these definitions still belong in the header file, next to the class.

## 5. Non-type template parameters

Template parameters don't have to be types. They can also be **constant values**, like a number. The value must be known at compile time.

```cpp
#include <iostream>

template <typename T, int Size>
class FixedBuffer
{
public:
    constexpr int size() const { return Size; }

    T& operator[](int index) { return data_[index]; }
    const T& operator[](int index) const { return data_[index]; }

private:
    T data_[Size]{};   // the size is part of the type, no heap allocation needed
};

int main()
{
    FixedBuffer<int, 4> buffer;
    buffer[0] = 10;
    buffer[1] = 20;

    std::cout << buffer.size() << '\n';                     // 4
    std::cout << buffer[0] << ' ' << buffer[1] << '\n';     // 10 20
}
```

This is exactly how `std::array<int, 4>` works: the size is a template parameter, so it's baked into the type. `FixedBuffer<int, 4>` and `FixedBuffer<int, 5>` are different types.

## 6. Why generic programming is worth it

| Benefit | What it means |
|---|---|
| **No duplication** | Write the algorithm once; fix bugs once. |
| **Type safety** | Unlike `void*` tricks, everything is checked by the compiler. |
| **Zero overhead** | Generated code is as fast as hand-written code. |
| **Consistency** | Every type gets the same, tested behavior. |
| **Higher-level thinking** | You describe *capabilities*, not specific types. |

That last point is worth a moment. Without templates you think: *"How do I sort a vector of integers?"* With templates you think: *"How do I sort a range of elements that can be compared?"* The second question gives you one solution that works for integers, strings, dates, and types that don't exist yet. That's how `std::sort` works.

Here's a small generic helper that works with a vector of anything printable:

```cpp
#include <iostream>
#include <string>
#include <vector>

template <typename T>
void print_container(const std::vector<T>& values)
{
    for (const auto& value : values)
        std::cout << value << ' ';
    std::cout << '\n';
}

int main()
{
    print_container(std::vector<int>{1, 2, 3, 4});
    print_container(std::vector<double>{1.5, 2.5, 3.5});
    print_container(std::vector<std::string>{"templates", "are", "fun"});
}
```

## 7. Type traits: asking questions about types

Sometimes a template needs to behave differently depending on what `T` is. Is it a whole number? Is it exactly `std::string`? Is it a reference? The `<type_traits>` header provides **type traits**: small compile-time tools that answer such questions.

They come in three flavors:

| Kind | Does what | Examples |
|---|---|---|
| **Predicates** | yes/no question about one type | `is_integral`, `is_floating_point`, `is_pointer` |
| **Relations** | compare two types | `is_same`, `is_base_of`, `is_convertible` |
| **Transformations** | produce a modified type | `remove_reference`, `remove_const`, `decay` |

Everything happens **at compile time**. Type traits never look at run-time values; they only look at types, and they cost nothing when the program runs.

### `_v` and `_t`: the short forms

Each trait has a long form and a modern short form. Always use the short one:

| Long form (old) | Short form (C++17/14) |
|---|---|
| `std::is_same<T, U>::value` | `std::is_same_v<T, U>` |
| `std::is_integral<T>::value` | `std::is_integral_v<T>` |
| `typename std::remove_reference<T>::type` | `std::remove_reference_t<T>` |
| `typename std::decay<T>::type` | `std::decay_t<T>` |

Rule of thumb: `_v` gives you a **value** (`true`/`false`), `_t` gives you a **type**.

### std::is_same: are these exactly the same type?

```cpp
#include <iostream>
#include <type_traits>

int main()
{
    std::cout << std::boolalpha;
    std::cout << std::is_same_v<int, int> << '\n';           // true
    std::cout << std::is_same_v<int, double> << '\n';        // false
    std::cout << std::is_same_v<int, const int> << '\n';     // false: const makes it different
    std::cout << std::is_same_v<int, int&> << '\n';          // false: a reference is different
    std::cout << std::is_same_v<long, unsigned long> << '\n';// false
}
```

`is_same` is strict: `int`, `const int` and `int&` are all different types to it.

### std::is_integral: is this a whole-number type?

`is_integral_v<T>` is `true` for `bool`, all the `char` types, `short`, `int`, `long`, `long long` and their `unsigned` versions (also with `const`). It's `false` for `double`, pointers, classes and everything else.

```cpp
#include <iostream>
#include <type_traits>

int main()
{
    std::cout << std::boolalpha;
    std::cout << std::is_integral_v<int> << '\n';                  // true
    std::cout << std::is_integral_v<const unsigned int> << '\n';   // true
    std::cout << std::is_integral_v<double> << '\n';               // false
    std::cout << std::is_integral_v<int*> << '\n';                 // false: a pointer is not an integer
}
```

### Using traits to choose code: if constexpr

Traits really shine together with `if constexpr`, which picks a branch **at compile time** and throws away the other one:

```cpp
#include <iostream>
#include <string>
#include <type_traits>

template <typename T>
void describe(const T& value)
{
    if constexpr (std::is_same_v<T, std::string>)
        std::cout << "a string of length " << value.size() << '\n';
    else if constexpr (std::is_integral_v<T>)
        std::cout << "a whole number: " << value << '\n';
    else
        std::cout << "something else: " << value << '\n';
}

int main()
{
    describe(std::string("hello"));   // a string of length 5
    describe(42);                     // a whole number: 42
    describe(3.14);                   // something else: 3.14
}
```

When `T` is `int`, the line with `value.size()` would never compile (an `int` has no `.size()`). With `if constexpr`, that branch is thrown away for `int` before it's checked.

### Using traits to reject wrong types: static_assert

```cpp
#include <type_traits>

template <typename T>
T double_it(T value)
{
    static_assert(std::is_integral_v<T>, "T must be an integral type");
    return value * 2;
}

int main()
{
    double_it(8);        // fine
    // double_it(3.5);   // compile error: "T must be an integral type"
}
```

A clear message, right at the start, instead of a confusing failure somewhere deep inside.

## 8. Transforming types: remove_reference and decay

Some traits don't answer a question. They **produce a new type**.

### std::remove_reference: strip the `&`

`remove_reference_t<T>` removes a reference from a type, if there is one:

| `T` | `std::remove_reference_t<T>` |
|---|---|
| `int` | `int` |
| `int&` | `int` |
| `int&&` | `int` |
| `const int&` | `const int` (the `const` stays) |

Why would you need that? Because when templates deduce types (especially with the `T&&` forwarding references from section 3), `T` often ends up **being** a reference type like `int&`. If you want the plain type underneath, you strip the reference:

```cpp
#include <iostream>
#include <type_traits>

template <typename T>
void inspect(T&& value)
{
    using Plain = std::remove_reference_t<T>;   // T might be int&; Plain is int

    std::cout << std::boolalpha
              << "T is int? " << std::is_same_v<T, int>
              << ", Plain is int? " << std::is_same_v<Plain, int> << '\n';
    (void)value;
}

int main()
{
    int x = 5;
    inspect(x);    // T is int? false, Plain is int? true   (T was deduced as int&)
    inspect(10);   // T is int? true,  Plain is int? true
}
```

### std::decay: "what would I get if I passed this by value?"

`decay_t<T>` goes further. It gives you the type you'd get if you passed a `T` to a function **by value**:

- removes references (`int&` → `int`)
- removes top-level `const` and `volatile` (`const int` → `int`)
- turns arrays into pointers (`int[5]` → `int*`)
- turns functions into function pointers (`int(double)` → `int(*)(double)`)

```cpp
#include <type_traits>

static_assert(std::is_same_v<std::decay_t<int>, int>);
static_assert(std::is_same_v<std::decay_t<const int>, int>);
static_assert(std::is_same_v<std::decay_t<int&>, int>);
static_assert(std::is_same_v<std::decay_t<const int&>, int>);
static_assert(std::is_same_v<std::decay_t<int[5]>, int*>);
static_assert(std::is_same_v<std::decay_t<int(double)>, int (*)(double)>);

int main() {}
```

It's most useful when a class template wants to **store** a copy of something, whatever form it arrived in:

```cpp
#include <iostream>
#include <utility>
#include <type_traits>

template <typename T>
class ValueHolder
{
public:
    explicit ValueHolder(T&& value) : value_(std::forward<T>(value)) {}
    const std::decay_t<T>& get() const { return value_; }

private:
    std::decay_t<T> value_;   // always a plain value, never a reference
};

int main()
{
    int x = 42;
    ValueHolder<int&> a(x);         // T = int&, but it stores a plain int (a copy)
    x = 0;
    std::cout << a.get() << '\n';   // 42: changing x didn't affect the stored copy
}
```

**Which one to use?** If you only want to strip references, use `remove_reference_t` (or C++20's `std::remove_cvref_t`, which also strips `const`). Use `decay_t` only when you really want "pass-by-value" behavior, including the array and function conversions.

## 9. The problem concepts solve

Look at this innocent-looking template:

```cpp
template <typename T>
T divide(T a, T b)
{
    return a / b;
}
```

Its signature says "give me any `T`". But that's not true: it only works for types that support `/`. The real requirement is **hidden inside the body**.

When someone calls it with the wrong type, the compiler only notices deep inside the instantiation, and the error message points at the body, not at the caller's mistake. In real template code (say, calling `std::sort` on a `std::list`), that can produce dozens or hundreds of lines of errors.

### The old fix: SFINAE and enable_if

Before C++20, programmers restricted templates with a trick called **SFINAE** ("Substitution Failure Is Not An Error"): if substituting a type into a template's signature produces something invalid, the compiler silently ignores that template instead of reporting an error. Combined with `std::enable_if`, you could switch templates on and off:

```cpp
#include <iostream>
#include <type_traits>

// "This function exists only if T is integral."
template <typename T>
std::enable_if_t<std::is_integral_v<T>, void> print_value(T value)
{
    std::cout << "integral: " << value << '\n';
}

int main()
{
    print_value(7);
    // print_value(3.5);   // rejected: no matching function
}
```

It works, but the rule is buried inside the return type. You have to decode it to understand what the function accepts. You'll still meet this style in older code and libraries, so it's worth recognizing, but modern C++ has something much better.

## 10. Concepts: stating what a template needs

A **concept** (C++20) is a named, compile-time rule about types: "`T` must be an integer", "`T` must support `+`", "`T` must be printable". You put it right in the template's signature, where everyone can see it.

The same function as above, written with a concept:

```cpp
#include <concepts>
#include <iostream>

template <std::integral T>      // read it as: "T, which must be integral"
void print_value(T value)
{
    std::cout << "integral: " << value << '\n';
}

int main()
{
    print_value(7);
    // print_value(3.5);   // error: the constraint std::integral<double> is not satisfied
}
```

Compare the two versions. The concept version says what it means, in plain words, in the place you'd look first. And the error message now tells you exactly which requirement failed.

### Ready-made concepts in `<concepts>`

The standard library provides many concepts. A few useful ones:

| Concept | Means |
|---|---|
| `std::integral<T>` | `T` is a whole-number type |
| `std::floating_point<T>` | `T` is `float`, `double` or `long double` |
| `std::same_as<T, U>` | `T` and `U` are the same type |
| `std::convertible_to<From, To>` | `From` can be converted to `To` |
| `std::derived_from<D, B>` | `D` inherits from `B` |
| `std::equality_comparable<T>` | `T` supports `==` and `!=` |
| `std::totally_ordered<T>` | `T` supports `<`, `>`, `<=`, `>=` |
| `std::invocable<F, Args...>` | `F` can be called with `Args...` |

### Four ways to write a constraint

All four of these mean the same thing. Pick whichever reads best:

```cpp
#include <concepts>
#include <iostream>

// 1. Concept instead of 'typename'
template <std::integral T>
T twice_a(T value) { return value * 2; }

// 2. A 'requires' clause after the template header
template <typename T>
    requires std::integral<T>
T twice_b(T value) { return value * 2; }

// 3. A trailing 'requires' clause
template <typename T>
T twice_c(T value) requires std::integral<T> { return value * 2; }

// 4. Abbreviated syntax with 'auto' (shortest, great for small functions)
auto twice_d(std::integral auto value) { return value * 2; }

int main()
{
    std::cout << twice_a(1) << twice_b(2) << twice_c(3) << twice_d(4) << '\n';   // 2468
}
```

The `requires` clause (forms 2 and 3) is handy when you want to **combine** conditions with `&&` and `||`:

```cpp
#include <concepts>
#include <iostream>

template <typename T>
    requires(std::integral<T> || std::floating_point<T>)
T square(T value)
{
    return value * value;
}

template <typename T>
    requires std::integral<T> && (sizeof(T) >= 4)
void process_large_integral(T value)
{
    std::cout << "processing " << value << '\n';
}

int main()
{
    std::cout << square(4) << ' ' << square(1.5) << '\n';   // 16 2.25
    process_large_integral(100);                            // int is 4 bytes: OK
    // process_large_integral(short{1});                    // short is too small: rejected
}
```

### Constraining class templates

Concepts work on class templates too:

```cpp
#include <concepts>
#include <iostream>

template <std::integral T>
class IdGenerator
{
public:
    T next() { return ++current_; }

private:
    T current_{0};
};

int main()
{
    IdGenerator<int> ids;
    std::cout << ids.next() << ' ' << ids.next() << '\n';   // 1 2

    // IdGenerator<double> bad;   // error: double does not satisfy std::integral
}
```

## 11. Writing your own concepts

When the standard concepts don't describe what you need, write your own with the `concept` keyword and a **requires expression**. A requires expression lists pieces of code that must compile for the type:

```cpp
#include <concepts>
#include <iostream>

template <typename T>
concept Divisible = requires(T a, T b) {
    a / b;   // "for any a and b of type T, the expression a / b must be valid"
};

template <Divisible T>
T divide(T a, T b)
{
    return a / b;
}

int main()
{
    std::cout << divide(10, 4) << ' ' << divide(10.0, 4.0) << '\n';   // 2 2.5
}
```

Now `divide`'s signature *says* what it needs. Try it with a `std::string` and the error message says something like: *"the constraint `Divisible<std::string>` was not satisfied, because `a / b` is invalid"*. That's the real problem, stated clearly.

### Checking the result type too

A requirement in braces followed by `->` also checks what the expression **returns**:

```cpp
#include <concepts>
#include <iostream>
#include <string>

template <typename T>
concept Addable = requires(T a, T b) {
    { a + b } -> std::same_as<T>;   // a + b must exist AND produce exactly a T
};

template <Addable T>
T add_values(const T& a, const T& b)
{
    return a + b;
}

int main()
{
    std::cout << add_values(2, 3) << '\n';                                  // 5
    std::cout << add_values(std::string("con"), std::string("cat")) << '\n';  // concat
}
```

### A practical one: "can be printed"

```cpp
#include <concepts>
#include <iostream>
#include <ostream>
#include <string>

template <typename T>
concept Printable = requires(std::ostream& os, const T& value) {
    os << value;   // T must work with <<
};

template <Printable T>
void print_twice(const T& value)
{
    std::cout << value << ' ' << value << '\n';
}

int main()
{
    print_twice(123);
    print_twice(std::string("Templates"));
}
```

### Several requirements in one concept

```cpp
#include <concepts>
#include <iostream>

template <typename T>
concept EqualityComparable = requires(const T& a, const T& b) {
    { a == b } -> std::convertible_to<bool>;
    { a != b } -> std::convertible_to<bool>;
};

template <EqualityComparable T>
bool are_different(const T& a, const T& b)
{
    return a != b;
}

int main()
{
    std::cout << std::boolalpha << are_different(1, 2) << '\n';   // true
}
```

### Tips for good concepts

- **Use a standard concept if one already fits.** Don't write your own `MyIntegral`.
- **Name concepts after meaning**: `Printable`, `Addable`, `Serializable`, `Hashable`. A good name *is* the error message.
- **Keep them small and focused.** Small concepts are easier to read and combine.
- **Constrain at the interface**, in the signature, not with checks hidden in the body.
- **Describe what the template logically needs**, not an arbitrary list of types you happened to test.

## 12. Common mistakes

| Mistake | Why it hurts | Do this instead |
|---|---|---|
| Thinking templates are macros | They're typed and checked by the compiler, not text replacement | Treat them as compile-time recipes for real code |
| Putting the template body in a `.cpp` file | Linker errors: the compiler needs the full recipe where it's used | Keep template definitions in headers |
| Forgetting `T` must support every operation used | Confusing errors deep inside the template | State requirements with a concept |
| `minimum(10, 2.5)` and expecting conversion | Deduction needs one consistent `T` | `minimum<double>(10, 2.5)` or matching argument types |
| Copy-pasting nearly identical functions for each type | Duplicated bugs, more to maintain | One good template |
| Expecting `is_same_v<int, int&>` to be `true` | `is_same` is exact; references and `const` count | Normalize first with `remove_reference_t` / `remove_cvref_t` / `decay_t` |
| Using `decay_t` when you only meant "drop the `&`" | Also strips `const` and turns arrays into pointers | `remove_reference_t` |
| Writing `typename std::decay<T>::type` | Correct but noisy | `std::decay_t<T>`, `std::is_same_v<T, U>` |
| Thinking traits or concepts check run-time values | They only look at types, at compile time | Use normal `if` for run-time values |
| `enable_if` tricks in new C++20 code | Hard to read and to debug | Concepts and `requires` |
| Huge, clever concepts | Hard to understand and reuse | Small, well-named concepts |

## 13. Cheat sheet

- **Function template:** `template <typename T> T f(T x);` The compiler generates a version per type used.
- **Class template:** `template <typename T> class Box { ... };` `Box<int>` and `Box<double>` are separate classes.
- **Non-type parameter:** `template <typename T, int N>`: compile-time values like sizes.
- **Deduction:** the compiler figures out `T` from arguments. Mismatched types fail; fix with `f<double>(...)`.
- **CTAD (C++17):** `std::pair p(1, 2.0);` `std::vector v{1, 2, 3};`
- **Templates live in headers.** Zero run-time cost.
- **Type traits** (`<type_traits>`): `is_same_v`, `is_integral_v` (questions); `remove_reference_t`, `decay_t` (transformations). `_v` = value, `_t` = type.
- **Use traits with** `if constexpr` (choose code) and `static_assert` (reject types).
- **Concepts (C++20):** `template <std::integral T>`, `requires` clauses, `void f(std::integral auto x)`.
- **Custom concept:** `template <typename T> concept Addable = requires(T a, T b) { { a + b } -> std::same_as<T>; };`
- Prefer **concepts over `enable_if`/SFINAE** in new code.

## Conclusion

Templates are how C++ achieves something that sounds impossible: code that is **general** (works with any suitable type), **safe** (fully checked by the compiler) and **fast** (no run-time cost at all). They're the reason one `std::vector` and one `std::sort` serve millions of programs and every type imaginable.

For a long time, the price of that power was confusing error messages and hidden requirements. Type traits gave templates a way to *ask* about types, and concepts finally gave them a way to *say* what they need, out loud, in the signature. Together, they make modern generic code something you can read as easily as you write it.

Start simple: the next time you're about to copy a function just to change a type, write a template instead. Then add a concept to say what that type must be able to do.

**Try it yourself:** write a template `average(const std::vector<T>&)` that returns the mean of the elements. Constrain it so it only accepts numbers (`std::integral<T> || std::floating_point<T>`), then try calling it with a `std::vector<std::string>` and read the error message the compiler gives you.

---

*If you found this useful, share it with someone who's still copy-pasting `maximum_int` and `maximum_double`. Earlier in this series: [RAII in C++](/blog/raii-cpp) and [C++ Lambdas](/blog/lambdas-cpp). Related: [Compile-Time Programming](/blog/compile-time-programming-cpp).*

### Further reading

- [Templates on cppreference](https://en.cppreference.com/w/cpp/language/templates)
- [Type support (type traits) on cppreference](https://en.cppreference.com/w/cpp/meta)
- [Constraints and concepts on cppreference](https://en.cppreference.com/w/cpp/language/constraints)
- [Concepts library (`<concepts>`) on cppreference](https://en.cppreference.com/w/cpp/concepts)
- [Concepts on Microsoft Learn](https://learn.microsoft.com/en-us/cpp/cpp/constraints-and-concepts)
