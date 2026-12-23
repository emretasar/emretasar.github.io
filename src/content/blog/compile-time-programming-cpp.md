---
title: "Compile-Time Programming in C++ for Beginners: constexpr, consteval and constinit Explained"
description: "A plain-language guide to doing work while your C++ program compiles: constexpr variables and functions, if constexpr, static_assert, lookup tables, consteval for compile-time-only checks and constinit for safe global initialization, with compilable examples."
publishedAt: 2026-12-23
tags: [cpp, modern-cpp, constexpr, consteval, constinit, cpp20]
draft: false
---


# Compile-Time Programming in C++ for Beginners: constexpr, consteval and constinit Explained

> **TL;DR:** C++ can run some of your code **while it compiles**, so the answer is already baked into the program before it starts. `constexpr` means "this *can* be computed at compile time" (and it can still run normally at run time too). `consteval` means "this *must* be computed at compile time", which turns bad input into a compile error. `constinit` is about globals: "this variable *must* be set up before the program starts", but it can still change later. The big win isn't only speed. It's **catching mistakes before the program ever runs**.

Every C++ program lives through two very different moments:

1. **Compile time**: the compiler reads your code and turns it into an executable.
2. **Run time**: the user starts the executable and it does its job.

Most of the time we think only about run time. But some answers never change between runs. The number of seconds in a day. The square of 12. Whether 64 is a power of two. Why should every user's computer calculate those again, every time the program starts?

```cpp
constexpr int seconds_per_day = 24 * 60 * 60;   // computed by the compiler, once
```

That one keyword, `constexpr`, asks the compiler to do the work. The finished program just contains the number `86400`.

This post explains the three "compile-time" keywords of modern C++, what each one promises, and how they help you write programs that are safer, not just faster.

## Contents

- [Compile-Time Programming in C++ for Beginners: constexpr, consteval and constinit Explained](#compile-time-programming-in-c-for-beginners-constexpr-consteval-and-constinit-explained)
  - [Contents](#contents)
  - [1. Compile time vs. run time](#1-compile-time-vs-run-time)
    - [Why bother?](#why-bother)
  - [2. constexpr variables](#2-constexpr-variables)
  - [3. constexpr functions: one function, two worlds](#3-constexpr-functions-one-function-two-worlds)
    - [What can a constexpr function contain?](#what-can-a-constexpr-function-contain)
  - [4. static\_assert: tests that run while you compile](#4-static_assert-tests-that-run-while-you-compile)
  - [5. if constexpr: choosing code at compile time](#5-if-constexpr-choosing-code-at-compile-time)
  - [6. constexpr objects and lookup tables](#6-constexpr-objects-and-lookup-tables)
    - [Your own types can be constexpr too](#your-own-types-can-be-constexpr-too)
    - [Lookup tables, built by the compiler](#lookup-tables-built-by-the-compiler)
    - [Knowing which world you're in](#knowing-which-world-youre-in)
  - [7. consteval: compile time only](#7-consteval-compile-time-only)
    - [The killer feature: validation that can't be skipped](#the-killer-feature-validation-that-cant-be-skipped)
    - [constexpr or consteval?](#constexpr-or-consteval)
  - [8. constinit: safe globals](#8-constinit-safe-globals)
    - [The problem: who starts first?](#the-problem-who-starts-first)
    - [The fix: guarantee early initialization](#the-fix-guarantee-early-initialization)
    - [The three keywords side by side](#the-three-keywords-side-by-side)
  - [9. Putting it all together](#9-putting-it-all-together)
  - [10. How much should you do at compile time?](#10-how-much-should-you-do-at-compile-time)
  - [11. Common mistakes](#11-common-mistakes)
  - [12. Cheat sheet](#12-cheat-sheet)
  - [Conclusion](#conclusion)
    - [Further reading](#further-reading)

## 1. Compile time vs. run time

A value is a **compile-time constant** (the standard calls it a *constant expression*) when the compiler can work it out completely, without running the program. `2 + 3` is one. A number the user types in is not, because nobody knows it until the program runs.

Some places in C++ **require** a compile-time constant:

- the size of a built-in array or `std::array`: `std::array<int, N>`
- template arguments: `Buffer<16>`
- `case` labels in a `switch`
- `static_assert` conditions

So compile-time programming isn't just an optimization trick. It's how you produce the values that those places need.

### Why bother?

| Benefit | What it means for you |
|---|---|
| **Earlier errors** | A wrong value is reported by the compiler, not by a user at 3 a.m. |
| **Zero run-time cost** | Tables and constants are already computed inside the executable. |
| **Stronger guarantees** | "This value can never be invalid" becomes something the compiler checks. |
| **Readable code** | Modern C++ uses normal functions and loops for this, not cryptic tricks. |

That last row matters. In older C++, compile-time calculations required complicated template tricks that few people could read. `constexpr` lets you write the same thing as an ordinary function.

## 2. constexpr variables

A `constexpr` variable is a constant whose value **must** be known at compile time:

```cpp
#include <array>
#include <iostream>

constexpr int buffer_size = 256;
std::array<int, buffer_size> data{};      // OK: the size is known at compile time

int main()
{
    constexpr double pi = 3.14159265358979;
    constexpr double circle = 2 * pi;     // also computed by the compiler

    std::cout << data.size() << ' ' << circle << '\n';
}
```

If you try to initialize it with something only known at run time, the compiler refuses:

```cpp
#include <iostream>

int main()
{
    int n = 0;
    std::cin >> n;

    const int a = n;         // OK: const just means "won't change after this"
    // constexpr int b = n;  // error: n is not known at compile time

    std::cout << a << '\n';
}
```

This shows the difference between two keywords people often mix up:

- **`const`** means *"I promise not to change this."* The value may come from anywhere, even user input.
- **`constexpr`** means *"this value is known at compile time"* (and is therefore also `const`).

## 3. constexpr functions: one function, two worlds

A `constexpr` **function** is a normal function that the compiler is *allowed* to run at compile time, when it's given compile-time inputs.

```cpp
#include <iostream>

constexpr int square(int x)
{
    return x * x;
}

int main()
{
    constexpr int a = square(12);   // computed by the compiler: a is 144

    int n = 0;
    std::cin >> n;
    std::cout << square(n) << '\n'; // computed at run time, like any function

    std::cout << a << '\n';
}
```

This is the single most important thing to understand about `constexpr`:

> **`constexpr` on a function means "may run at compile time", not "always runs at compile time".**

With constant inputs, in a place that needs a constant (like initializing a `constexpr` variable), the compiler runs it during compilation. With run-time inputs, it simply runs as a normal function. **One function serves both worlds**, so you never need to write two versions.

### What can a constexpr function contain?

Early on (C++11), a `constexpr` function could hold just a single `return` statement. Each new standard has relaxed the rules. Today you can use local variables, loops, `if`/`switch`, and even `std::vector` and `std::string` inside the function (C++20), as long as everything is cleaned up before the function ends.

```cpp
#include <array>
#include <cstddef>

constexpr int sum_array(const std::array<int, 5>& arr)
{
    int total = 0;
    for (std::size_t i = 0; i < arr.size(); ++i)   // a normal loop
        total += arr[i];
    return total;
}

constexpr std::array<int, 5> values{1, 2, 3, 4, 5};
constexpr int result = sum_array(values);   // 15, computed while compiling

static_assert(result == 15);

int main() {}
```

It's just a normal function with a normal loop. That's the beauty of modern compile-time code.

There are still some things the compiler can't do during compilation, for example reading files, printing, using `static` local variables or calling a function that isn't `constexpr`. If you use those in a path the compiler needs to evaluate, you'll get a compile error that points to the problem.

## 4. static_assert: tests that run while you compile

`static_assert(condition, "message")` checks a condition **at compile time**. If the condition is false, the build fails with your message. It's like a unit test that runs every single time you compile.

```cpp
constexpr bool is_power_of_two(unsigned int x)
{
    return x != 0 && (x & (x - 1)) == 0;
}

static_assert(is_power_of_two(64));
static_assert(!is_power_of_two(48));
static_assert(sizeof(int) >= 4, "this code assumes at least 32-bit int");

int main() {}
```

It's also perfect for rules that a type must follow. Here a buffer simply cannot be created with a size of zero or less:

```cpp
template <int N>
struct Buffer
{
    static_assert(N > 0, "Buffer size must be positive");
    int data[N]{};
};

int main()
{
    Buffer<16> ok;
    // Buffer<0> bad;   // compile error: "Buffer size must be positive"
    (void)ok;
}
```

The mistake can never reach a running program. This idea, **making illegal states impossible to build**, is one of the most valuable things compile-time programming gives you.

## 5. if constexpr: choosing code at compile time

In templates, you sometimes need different code for different types. A normal `if` doesn't work well for that, because **both** branches must compile for every type, even the branch that never runs. `if constexpr` (C++17) decides **at compile time** and throws away the branch that doesn't apply:

```cpp
#include <iostream>
#include <string>
#include <type_traits>

template <typename T>
std::string describe(const T& value)
{
    if constexpr (std::is_integral_v<T>)
        return "integer: " + std::to_string(value);
    else if constexpr (std::is_floating_point_v<T>)
        return "decimal: " + std::to_string(value);
    else
        return "text: " + std::string(value);
}

int main()
{
    std::cout << describe(42) << '\n';                    // integer: 42
    std::cout << describe(3.5) << '\n';                   // decimal: 3.500000
    std::cout << describe(std::string("hello")) << '\n';  // text: hello
}
```

When `T` is `std::string`, the `std::to_string(value)` line would not compile (there's no `to_string` for strings). With `if constexpr`, that branch is discarded before it's ever checked, so it's fine.

`std::is_integral_v<T>` is a **type trait**: a compile-time question about a type. The `<type_traits>` header has dozens of them (`is_pointer_v`, `is_same_v`, `is_class_v`...), and they pair naturally with `if constexpr`.

## 6. constexpr objects and lookup tables

### Your own types can be constexpr too

Give a class a `constexpr` constructor and `constexpr` member functions, and you can create and use its objects at compile time:

```cpp
class Point
{
public:
    constexpr Point(int x, int y) : x_(x), y_(y) {}

    constexpr int x() const { return x_; }
    constexpr int y() const { return y_; }

    constexpr Point operator+(const Point& other) const
    {
        return {x_ + other.x_, y_ + other.y_};
    }

private:
    int x_;
    int y_;
};

constexpr Point a{10, 20};
constexpr Point b{1, 2};
constexpr Point c = a + b;

static_assert(c.x() == 11 && c.y() == 22);

int main() {}
```

This is very useful for small "value" types: points, sizes, colors, units of measurement, version numbers.

### Lookup tables, built by the compiler

A classic use is a **lookup table**: a list of precomputed answers. Instead of filling it when the program starts, let the compiler fill it:

```cpp
#include <array>
#include <cstddef>
#include <iostream>

constexpr std::array<int, 10> make_squares()
{
    std::array<int, 10> table{};
    for (std::size_t i = 0; i < table.size(); ++i)
        table[i] = static_cast<int>(i * i);
    return table;
}

constexpr auto squares = make_squares();   // built during compilation

static_assert(squares[9] == 81);

int main()
{
    for (int s : squares)
        std::cout << s << ' ';   // 0 1 4 9 16 25 36 49 64 81
    std::cout << '\n';
}
```

At run time, the table is simply there, already filled in, like a constant in the executable. This pattern is handy for things like CRC checksum tables, sine tables in games, or character classification tables in parsers.

### Knowing which world you're in

Rarely, a function needs to behave a little differently at compile time and at run time, for example to use a fast platform-specific instruction at run time. C++20 offers `std::is_constant_evaluated()` (and C++23 the nicer `if consteval`):

```cpp
#include <iostream>
#include <type_traits>

constexpr int compute(int x)
{
    if (std::is_constant_evaluated())
        return x * x;       // path taken by the compiler
    else
        return x * x;       // path taken at run time (could use a faster trick here)
}

constexpr int at_compile_time = compute(5);

int main()
{
    int n = 5;
    std::cout << compute(n) << ' ' << at_compile_time << '\n';
}
```

> ⚠️ Use this sparingly. If the two paths produce *different results*, your code becomes very confusing to debug. Both paths should compute the same answer, just in different ways.

## 7. consteval: compile time only

`constexpr` *allows* compile-time evaluation. Sometimes you want to *require* it. That's what `consteval` (C++20) is for. A `consteval` function (also called an **immediate function**) must be evaluated at compile time, every single time it's called. Calling it with a run-time value is a compile error.

```cpp
#include <iostream>

consteval int cube(int x)
{
    return x * x * x;
}

int main()
{
    constexpr int a = cube(3);   // OK: 27, computed by the compiler
    std::cout << cube(4) << '\n';  // OK too: 4 is a constant, so this is computed while compiling

    int n = 4;
    // int r = cube(n);          // error: n is not a compile-time constant
    (void)n;
    std::cout << a << '\n';
}
```

### The killer feature: validation that can't be skipped

Why would you *want* to forbid run-time calls? Because then **any error inside the function becomes a compile error**. Look at this:

```cpp
consteval int checked_port(int port)
{
    if (port < 1 || port > 65535)
        throw "invalid port";   // at compile time, this becomes a compile error
    return port;
}

constexpr int server_port = checked_port(8080);      // fine
// constexpr int broken  = checked_port(70000);      // compile error: invalid port

int main() {}
```

The `throw` here never actually throws anything at run time. Because `consteval` functions only ever run inside the compiler, reaching the `throw` simply makes compilation fail. A typo in a configuration value is now caught the moment you build, not when a customer starts the server.

The same trick works for anything that must be valid by construction:

```cpp
struct Config
{
    int width;
    int height;
};

consteval Config make_config(int w, int h)
{
    if (w <= 0 || h <= 0)
        throw "dimensions must be positive";
    return {w, h};
}

constexpr Config window = make_config(800, 600);   // checked while compiling
// constexpr Config bad = make_config(800, -1);    // compile error

int main() {}
```

> 💡 This is exactly how C++20's `std::format` catches mistakes like `std::format("{} {}", 1)` (two placeholders but only one value) at compile time: the format string is checked by a `consteval` constructor.

### constexpr or consteval?

| | `constexpr` function | `consteval` function |
|---|---|---|
| Can run at compile time | ✅ | ✅ (always does) |
| Can run at run time | ✅ | ❌ |
| Can be called with user input | ✅ | ❌ |
| Errors become compile errors | only when evaluated at compile time | **always** |
| Use it for | general helpers useful in both worlds | validation, compile-time-only factories |

**Default to `constexpr`.** Reach for `consteval` only when running the function at run time would be wrong or pointless.

## 8. constinit: safe globals

`constinit` (C++20) solves a different problem. It's not about making something constant. It's about **when a global variable gets its starting value**.

### The problem: who starts first?

Global variables (and `static` variables) are set up before `main()` starts. Simple values like `int x = 0;` are filled in directly when the program loads. But a global that needs real code to run (calling a function, for example) is set up **dynamically**, in some order, just before `main()`.

Within one `.cpp` file that order is top to bottom. But **across different `.cpp` files, the order is not specified**. If a global in `a.cpp` uses a global in `b.cpp` during setup, it might read it before it's ready. This famous bug is called the **static initialization order fiasco**, and it can hide for years, then appear when you change compilers or link order.

### The fix: guarantee early initialization

`constinit` tells the compiler: *"This global must be initialized at compile time, with a constant. If it can't be, give me an error."* So the variable is ready before *any* code runs, and the ordering problem can't affect it.

```cpp
#include <iostream>

constinit int global_counter = 0;   // guaranteed to be ready before anything runs

int main()
{
    global_counter = 20;            // constinit is NOT const: you can still change it
    std::cout << global_counter << '\n';
}
```

The key point: **`constinit` is not `const`**. The value is set early and safely, but you're free to change it later.

It's especially useful for global counters and flags in multi-threaded programs:

```cpp
#include <atomic>
#include <iostream>

constinit std::atomic<int> active_sessions{0};   // ready before any thread starts

int main()
{
    active_sessions.fetch_add(1);
    std::cout << active_sessions.load() << '\n';
}
```

It also works for `thread_local` variables (`thread_local constinit int tls_id = 0;`), and for globals shared across files:

```cpp
// globals.hpp
#pragma once
extern constinit int default_timeout_ms;

// globals.cpp
constinit int default_timeout_ms = 5000;
```

If someone later changes the initializer to something that needs run-time code (like `= read_from_config();`), the compiler stops them right away.

### The three keywords side by side

| Keyword | Applies to | Promise | Can the value change? |
|---|---|---|---|
| `const` | variables | "I won't change it through this name" | no |
| `constexpr` | variables, functions | "can be computed at compile time" | no (for variables) |
| `consteval` | functions | "is **always** computed at compile time" | n/a |
| `constinit` | global, `static` and `thread_local` variables | "initialized at compile time, before anything runs" | **yes** |

## 9. Putting it all together

Here's a small example that uses all three keywords, each for its own job:

```cpp
#include <array>
#include <atomic>
#include <cstddef>

// consteval: a capacity outside 1..1024 can never compile.
consteval int checked_capacity(int n)
{
    if (n <= 0 || n > 1024)
        throw "capacity out of range";
    return n;
}

// constexpr: this buffer can be used at compile time *and* at run time.
template <typename T, int N>
class FixedBuffer
{
public:
    constexpr void set(std::size_t index, const T& value) { data_[index] = value; }
    constexpr const T& get(std::size_t index) const { return data_[index]; }
    constexpr std::size_t size() const { return N; }

private:
    std::array<T, N> data_{};
};

// constinit: safely initialized before main(), still changeable.
constinit std::atomic<int> live_buffers{0};

int main()
{
    constexpr int cap = checked_capacity(16);   // checked while compiling
    FixedBuffer<int, cap> buf{};

    buf.set(0, 42);
    live_buffers.fetch_add(1);

    return buf.get(0) == 42 ? 0 : 1;
}
```

- `checked_capacity` is **`consteval`**: a bad capacity is a build error.
- `FixedBuffer`'s member functions are **`constexpr`**: they work in both worlds.
- `live_buffers` is **`constinit`**: no start-up order surprises.

## 10. How much should you do at compile time?

Compile-time work isn't free. It moves the cost from your users' computers to **your build**. Heavy compile-time computation makes builds slower, and very clever compile-time code can be hard for the next person to understand.

A balanced approach:

- ✅ Use compile time for **constants, small tables and validation**. These are cheap and give real safety.
- ✅ Use it when it lets the compiler **reject invalid states** (bad sizes, bad config values, impossible combinations).
- ✅ Mark small, pure helper functions `constexpr` when compile-time use is natural.
- ❌ Don't mark everything `constexpr` "just in case".
- ❌ Don't push large computations into the compiler without a real reason.
- ❌ Don't trade readability for cleverness. Ordinary-looking `constexpr` functions beat template tricks.

> 💡 **Compiler commands:** everything here needs C++20. Use `cl /std:c++20 /EHsc /W4 main.cpp` with MSVC, `clang++ -std=c++20 -Wall -Wextra main.cpp` with Clang, or `g++ -std=c++20 -Wall -Wextra main.cpp` with GCC/MinGW. The `if consteval` mention needs C++23 (`/std:c++latest`, `-std=c++23`).

## 11. Common mistakes

| Mistake | Why it's wrong | Do this instead |
|---|---|---|
| Thinking a `constexpr` function always runs at compile time | It only does when the inputs are constants and the result is needed as a constant | Store the result in a `constexpr` variable (or use `consteval`) to force it |
| Confusing `const` and `constexpr` | `const` = won't change; `constexpr` = known at compile time | Use `constexpr` for true compile-time constants |
| Thinking `constinit` means constant | It only guarantees early initialization | Add `const` too if it shouldn't change (or just use `constexpr`) |
| Using `consteval` for a generally useful helper | Nobody can ever call it with run-time data | Use `constexpr` unless run-time use would be wrong |
| Normal `if` in templates for type-specific code | Both branches must compile for every type | `if constexpr` |
| Huge compile-time computations | Slow builds | Keep compile-time work small and purposeful |
| Clever compile-time code nobody can read | Hard to maintain | Plain `constexpr` functions with normal loops |
| `is_constant_evaluated()` paths that return different results | Confusing, hard-to-find bugs | Both paths should compute the same answer |

## 12. Cheat sheet

- **Compile time** = while the compiler builds your program. **Run time** = while the user runs it.
- `constexpr` **variable**: value known at compile time, and constant.
- `constexpr` **function**: *can* run at compile time, also runs normally at run time. One function, two worlds.
- `static_assert(cond, "msg")`: a check that runs while you compile.
- `if constexpr`: pick a branch at compile time; the other branch is thrown away (great in templates).
- `consteval`: *must* run at compile time. Errors inside become compile errors. Great for validation.
- `constinit`: globals/`static`/`thread_local` initialized before anything runs. **Not** const.
- Use compile-time programming to **catch mistakes early**, not just to go faster. Keep it readable.

## Conclusion

Compile-time programming used to be a dark art, full of template tricks that only experts could follow. Modern C++ turned it into something much friendlier: you write ordinary functions, add one keyword, and the compiler runs them for you.

The real gift isn't the few nanoseconds you save. It's that **mistakes move earlier**. A wrong port number, a buffer of size zero, a global that might not be ready yet: with `consteval`, `static_assert` and `constinit`, these become compile errors on your machine instead of mysterious failures on someone else's. And the earlier a bug is caught, the cheaper it is to fix.

**Try it yourself:** find a "magic number" or a small table that your program calculates at start-up. Turn the calculation into a `constexpr` function, store the result in a `constexpr` variable, and add a `static_assert` that checks one of the values. You've just written your first test that runs every time you compile.

---

*If you found this useful, share it with someone who still fills lookup tables in `main()`. Earlier in this series: [RAII in C++](/blog/raii-cpp) and [C++ Lambdas](/blog/lambdas-cpp). Related: [C++ Templates for Beginners](/blog/templates-cpp).*

### Further reading

- [constexpr specifier on cppreference](https://en.cppreference.com/w/cpp/language/constexpr)
- [consteval specifier on cppreference](https://en.cppreference.com/w/cpp/language/consteval)
- [constinit specifier on cppreference](https://en.cppreference.com/w/cpp/language/constinit)
- [Static initialization order fiasco (isocpp FAQ)](https://isocpp.org/wiki/faq/ctors#static-init-order)
- [C++ Core Guidelines: use constexpr for values that can be computed at compile time](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#con5-use-constexpr-for-values-that-can-be-computed-at-compile-time)
