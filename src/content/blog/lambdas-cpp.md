---
title: "C++ Lambdas: From One-Liners to Modern C++23, Without the Dangling References"
description: "Learn lambda expressions in modern C++ with clear, compilable examples: captures, init captures, generic and template lambdas, algorithms and ranges, std::function vs templates, C++17/20/23 features and the lifetime pitfalls that bite in production."
publishedAt: 2026-12-11
tags: [cpp, modern-cpp, lambdas, functional-programming, cpp20, cpp23]
draft: false
---

# C++ Lambdas: From One-Liners to Modern C++23, Without the Dangling References

> **TL;DR:** A lambda is the compiler writing a small class for you: the captures become data members and the body becomes `operator()`. That one fact explains everything else: why each lambda has its own type, why `mutable` exists, why templates beat `std::function`, and why capturing by reference can leave you holding a reference to a variable that no longer exists. Keep lambdas small, capture explicitly, and always ask *"will this lambda outlive what it captured?"*

Before C++11, sorting a vector in descending order looked like this:

```cpp
#include <algorithm>
#include <vector>

struct Descending
{
    bool operator()(int a, int b) const { return a > b; }
};

int main()
{
    std::vector<int> values{5, 2, 9, 1};
    std::sort(values.begin(), values.end(), Descending{});
}
```

A whole named struct, defined far away from where it's used, for one line of logic. Now the same thing with a lambda:

```cpp
#include <algorithm>
#include <vector>

int main()
{
    std::vector<int> values{5, 2, 9, 1};
    std::sort(values.begin(), values.end(), [](int a, int b) { return a > b; });
}
```

The logic sits exactly where it's used. That's the whole pitch for lambdas, and it's why they show up everywhere in modern C++: algorithms, callbacks, threads, event handlers, `std::visit`, ranges pipelines.

But lambdas also hide a few sharp edges. This post covers the basics, then goes further: what the compiler actually generates, how captures really work, what changed in C++14, 17, 20 and 23, and the lifetime bugs that catch even experienced developers.

## Contents

1. [Anatomy of a lambda](#1-anatomy-of-a-lambda)
2. [What a lambda really is](#2-what-a-lambda-really-is)
3. [Captures: value, reference and defaults](#3-captures-value-reference-and-defaults)
4. [Init captures and move-only types](#4-init-captures-and-move-only-types)
5. [Capturing `this` safely](#5-capturing-this-safely)
6. [The #1 lambda bug: dangling captures](#6-the-1-lambda-bug-dangling-captures)
7. [Passing and storing lambdas](#7-passing-and-storing-lambdas)
8. [Lambdas with algorithms and ranges](#8-lambdas-with-algorithms-and-ranges)
9. [Generic and template lambdas](#9-generic-and-template-lambdas)
10. [Lambdas through the standards: C++11 to C++23](#10-lambdas-through-the-standards-c11-to-c23)
11. [Handy patterns](#11-handy-patterns)
12. [Common mistakes](#12-common-mistakes)
13. [Cheat sheet](#13-cheat-sheet)

## 1. Anatomy of a lambda

The general form is:

```text
[captures] (parameters) specifiers -> return_type { body }
```

| Part | What it does | Optional? |
|---|---|---|
| `[captures]` | Which outside variables the lambda can use, and how | No (but can be empty: `[]`) |
| `(parameters)` | Same as a normal function's parameter list | Yes, if empty (since C++23 even with specifiers) |
| specifiers | `mutable`, `constexpr`, `consteval`, `static`, `noexcept` | Yes |
| `-> return_type` | Explicit return type | Yes, usually deduced |
| `{ body }` | The code | No |

A few lambdas, from simplest to fullest:

```cpp
#include <iostream>

int main()
{
    auto hello = [] { std::cout << "Hello from lambda\n"; };

    auto add = [](int a, int b) { return a + b; };

    auto divide = [](double a, double b) -> double { return a / b; };

    hello();
    std::cout << add(3, 4) << '\n';      // 7
    std::cout << divide(7, 2) << '\n';   // 3.5
}
```

Most of the time the return type is deduced, just like `auto` functions. You need `-> T` when different `return` statements would deduce different types, or when you want a conversion (for example, `-> double` when returning an `int` expression).

## 2. What a lambda really is

This is the single most useful mental model, so it gets its own section. When you write:

```cpp
int factor = 3;
auto times = [factor](int x) { return x * factor; };
```

the compiler generates something very close to this:

```cpp
class __lambda_1   // a unique, unnamed type
{
public:
    explicit __lambda_1(int factor) : factor_(factor) {}

    int operator()(int x) const   // note: const by default
    {
        return x * factor_;
    }

private:
    int factor_;                  // the capture is a data member
};

__lambda_1 times{factor};
```

Everything else in this post follows from that picture:

- **Every lambda has its own unique type.** Two lambdas with identical code still have different types. That's why you store them in `auto` and pass them as template parameters.
- **Captures are copied when the lambda is created**, not when it's called.
- **`operator()` is `const` by default**, so by-value captures can't be modified unless you add `mutable`.
- **A lambda with no captures has no state**, so it can convert to a plain function pointer.
- **Calling a lambda is an ordinary inline member call.** There's no hidden heap allocation or virtual dispatch. The compiler sees the body and can inline it completely.

> 💡 Want to see this for yourself? Paste a lambda into [cppinsights.io](https://cppinsights.io) and it shows you the class the compiler generates.

## 3. Captures: value, reference and defaults

Captures let a lambda use variables from the surrounding scope.

### By value: `[x]`

```cpp
#include <iostream>

int main()
{
    int x = 10;
    auto f = [x] { std::cout << x << '\n'; };

    x = 99;  // too late: f already has its own copy
    f();     // prints 10
}
```

The value is copied **at the moment the lambda is created**. This surprises people the first time, but it's just the class model again: the copy happens in the constructor.

### By reference: `[&x]`

```cpp
#include <iostream>

int main()
{
    int x = 10;
    auto f = [&x] { x += 5; };

    f();
    std::cout << x << '\n';  // 15
}
```

The lambda stores a reference, so it sees and modifies the original variable. Powerful, and also the source of the nastiest lambda bug (see [section 6](#6-the-1-lambda-bug-dangling-captures)).

### Default captures: `[=]` and `[&]`

- `[=]` captures every variable the body *uses* by value
- `[&]` captures every variable the body *uses* by reference

```cpp
int a = 1;
int b = 2;

auto sum = [=] { return a + b; };   // copies a and b
auto inc = [&] { ++a; ++b; };       // references to a and b
```

Only variables actually mentioned in the body are captured, not the whole scope.

### Mixed captures

You can set a default and then make exceptions:

```cpp
int a = 1;
int b = 2;

auto f = [a, &b] { b += a; };     // a by value, b by reference
auto g = [=, &b] { b += a; };     // everything by value, except b
auto h = [&, a] { b += a; };      // everything by reference, except a
```

### `mutable`: modifying your own copy

Because `operator()` is `const`, this doesn't compile:

```cpp
int x = 10;
auto f = [x] { x += 5; };   // error: x is read-only here
```

Add `mutable` to make `operator()` non-const:

```cpp
#include <iostream>

int main()
{
    int x = 10;

    auto counter = [x]() mutable { return ++x; };

    std::cout << counter() << '\n';  // 11
    std::cout << counter() << '\n';  // 12
    std::cout << x << '\n';          // 10: the original is untouched
}
```

The lambda now carries its own private state that survives between calls. That's handy for generators and counters, but remember: **copying the lambda copies the state too**. Algorithms are allowed to copy the function objects you pass them, so don't rely on a `mutable` lambda's internal counter after passing it to `std::for_each` and friends.

### Static and global variables are never captured

Variables with static storage duration (globals, `static` locals) aren't captured at all. The lambda simply refers to them directly, so `[=]` doesn't give you a copy of a global. If you need a snapshot, use an init capture: `[g = global_value]`.

## 4. Init captures and move-only types

C++11 captures could only copy or reference existing variables. C++14 added **init captures**, which create a brand new member initialized from any expression:

```cpp
#include <iostream>
#include <memory>
#include <string>

int main()
{
    auto ptr = std::make_unique<int>(42);

    // Move a unique_ptr into the lambda: the lambda now owns it.
    auto f = [p = std::move(ptr)] { std::cout << *p << '\n'; };
    f();  // 42

    std::cout << (ptr ? "ptr still owns" : "ptr is empty") << '\n';  // empty

    // Compute a value once, at creation time.
    std::string name = "lambda";
    auto greet = [msg = "Hello, " + name + "!"] { std::cout << msg << '\n'; };
    greet();

    // Init captures can be references too.
    int counter = 0;
    auto bump = [&c = counter] { ++c; };
    bump();
    std::cout << counter << '\n';  // 1
}
```

Init captures are essential whenever you want a lambda to **own** a resource, for example when handing a buffer or a socket to a task that will run later. This connects directly to RAII and move semantics: the lambda's closure object becomes the owner, and the resource is released when the lambda is destroyed.

> ⚠️ A lambda that captures a move-only type (like `std::unique_ptr`) is itself move-only. It **cannot** be stored in `std::function`, which requires copyable callables. Use `std::move_only_function` (C++23) instead; see [section 7](#7-passing-and-storing-lambdas).

C++20 extended init captures to parameter packs, which is useful for perfectly forwarding arguments into a lambda:

```cpp
#include <iostream>
#include <string>
#include <utility>

template <typename... Args>
auto make_printer(Args&&... args)
{
    return [... captured = std::forward<Args>(args)] {
        ((std::cout << captured << ' '), ...);
        std::cout << '\n';
    };
}

int main()
{
    auto p = make_printer(1, std::string("two"), 3.0);
    p();  // 1 two 3
}
```

## 5. Capturing `this` safely

Inside a member function, lambdas often need the object's members. There are three ways to get them, and they behave very differently:

| Capture | What's stored | Safe if the lambda outlives the object? |
|---|---|---|
| `[this]` | The `this` pointer | ❌ No: dangling pointer |
| `[*this]` (C++17) | A **copy** of the whole object | ✅ Yes |
| `[self = shared_from_this()]` | A `shared_ptr` that keeps the object alive | ✅ Yes |

```cpp
#include <functional>
#include <iostream>
#include <string>

class Widget
{
public:
    explicit Widget(std::string name) : name_(std::move(name)) {}

    std::function<void()> by_pointer() const
    {
        return [this] { std::cout << name_ << '\n'; };   // refers to *this
    }

    std::function<void()> by_copy() const
    {
        return [*this] { std::cout << name_ << '\n'; };  // owns a copy
    }

private:
    std::string name_;
};

int main()
{
    std::function<void()> safe;
    {
        Widget w("temporary widget");
        safe = w.by_copy();
        // auto bad = w.by_pointer();  // would dangle after this block
    }
    safe();  // fine: the lambda has its own Widget copy
}
```

### The `[=]` trap and its C++20 fix

Before C++20, `[=]` inside a member function silently captured `this` **by pointer**, not the members by value. So code that *looked* like it copied everything actually held a pointer back to the object.

C++20 deprecated that implicit capture ([P0806](https://wg21.link/P0806)). If you use `[=]` and touch a member, compilers now warn you. Be explicit instead:

```cpp
[=, this]   // C++20: by value, and yes, I really mean the this pointer
[=, *this]  // C++17: by value, including a copy of the object
```

## 6. The #1 lambda bug: dangling captures

Here is the bug that every C++ developer writes at least once:

```cpp
#include <functional>
#include <iostream>

std::function<int()> make_counter()
{
    int count = 0;
    return [&count] { return ++count; };  // captures a local by reference
}   // count is destroyed here

int main()
{
    auto counter = make_counter();
    std::cout << counter() << '\n';  // undefined behavior: count no longer exists
}
```

It compiles. It might even print `1` in a debug build. Then it corrupts something in production.

The rule is simple and absolute: **a reference capture is only valid while the referenced variable is alive.** The lambda doesn't extend anything's lifetime. Fix it by capturing by value, so the lambda owns its state:

```cpp
#include <functional>
#include <iostream>

std::function<int()> make_counter()
{
    int count = 0;
    return [count]() mutable { return ++count; };  // owns its own copy
}

int main()
{
    auto counter = make_counter();
    std::cout << counter() << '\n';  // 1
    std::cout << counter() << '\n';  // 2
}
```

### Where dangling captures hide

The returned-lambda case is easy to spot. These are harder:

- **Callbacks registered for later**: event handlers, timers, signal/slot connections, UI callbacks.
- **Threads and async tasks**: `std::thread`, `std::async`, thread pools, `asio` handlers. The task may run after the function that created it has returned.
- **Coroutines**: a lambda coroutine's captures live in the *lambda object*, not the coroutine frame. If the lambda is a temporary, the captures die while the coroutine is still suspended.
- **`[this]` in async code**: the object can be destroyed before the callback runs.
- **`[=]` with pointers**: copying a pointer is not copying what it points to. `[=]` on a raw pointer or a `std::string_view` still dangles.

A practical rule of thumb:

> **If the lambda is called right here and now (algorithms, immediate calls), `[&]` is fine and efficient. If the lambda escapes the current scope (returned, stored, sent to another thread), capture by value or by owning pointer, and list the captures explicitly.**

### Threads: give each task what it needs

```cpp
#include <iostream>
#include <string>
#include <thread>
#include <vector>

int main()
{
    std::vector<std::jthread> workers;

    for (int id = 0; id < 3; ++id)
    {
        std::string job = "job-" + std::to_string(id);

        // id and job are copied into each thread's lambda.
        // [&] here would hand every thread a reference to a variable
        // that changes (id) or dies (job) before the thread uses it.
        workers.emplace_back([id, job = std::move(job)] {
            std::cout << "worker " << id << " runs " << job << '\n';
        });
    }
}   // std::jthread joins automatically (RAII again!)
```

> ⚠️ Lines from different threads may print interleaved. That's a separate problem (shared `std::cout`), not a lambda problem.

## 7. Passing and storing lambdas

Because every lambda has a unique, unnamed type, how do you write a function that accepts one? You have four options.

### Option 1: a template (the default)

```cpp
#include <iostream>

template <typename Func>
void execute(Func f)
{
    f();
}

int main()
{
    execute([] { std::cout << "Lambda executed\n"; });
}
```

The compiler generates a version of `execute` for this exact lambda type, so the call can be fully inlined. Zero overhead.

### Option 2: an `auto` parameter (C++20)

```cpp
#include <concepts>
#include <iostream>

void call(auto f)
{
    f();
}

// Better: say what you expect with a concept.
void call_twice(std::invocable auto f)
{
    f();
    f();
}

int main()
{
    call([] { std::cout << "Called\n"; });
    call_twice([] { std::cout << "Twice\n"; });
}
```

`void call(auto f)` is just shorter syntax for the template in option 1. Adding a concept like `std::invocable<int>` or `std::predicate<int>` gives you much clearer error messages when someone passes the wrong thing.

### Option 3: `std::function` (when you need to store it)

```cpp
#include <functional>
#include <iostream>
#include <vector>

class Button
{
public:
    void on_click(std::function<void()> handler)
    {
        handlers_.push_back(std::move(handler));
    }

    void click() const
    {
        for (const auto& h : handlers_)
            h();
    }

private:
    std::vector<std::function<void()>> handlers_;
};

int main()
{
    Button b;
    int clicks = 0;

    b.on_click([] { std::cout << "clicked!\n"; });
    b.on_click([&clicks] { ++clicks; });  // OK only because b dies before clicks

    b.click();
    b.click();
    std::cout << "clicks: " << clicks << '\n';  // 2
}
```

`std::function` uses **type erasure**: it can hold *any* callable with a matching signature, so lambdas of different types can live in the same vector. That's exactly what you need for callbacks and plugin systems.

The price:

- an indirect call that the optimizer usually can't inline
- possibly a heap allocation if the lambda's captures are too big for the small-buffer optimization
- it requires the callable to be **copyable**

### Option 4: a function pointer (captureless lambdas only)

A lambda with an empty capture list has no state, so it converts implicitly to a plain function pointer. This is how you pass lambdas to C APIs:

```cpp
#include <cstdlib>
#include <iostream>

int main()
{
    int values[] = {5, 2, 9, 1};

    // qsort expects int(*)(const void*, const void*)
    std::qsort(values, 4, sizeof(int), [](const void* a, const void* b) {
        int x = *static_cast<const int*>(a);
        int y = *static_cast<const int*>(b);
        return (x > y) - (x < y);
    });

    for (int v : values)
        std::cout << v << ' ';   // 1 2 5 9
    std::cout << '\n';

    auto fp = +[](int x) { return x * 2; };  // unary + forces the conversion
    std::cout << fp(21) << '\n';             // 42
}
```

### Newer wrappers: `std::move_only_function` and `std::function_ref`

The standard library has filled the gaps in `std::function`:

| Wrapper | Owns the callable? | Copyable? | Typical use |
|---|---|---|---|
| `std::function` (C++11) | yes | yes, and requires copyable callables | general stored callbacks |
| `std::move_only_function` (C++23) | yes | move only, accepts move-only lambdas | task queues, lambdas holding `unique_ptr` |
| `std::function_ref` (C++26) | **no**, just a reference | yes, cheap | function parameters that call the callable immediately |
| template / `auto` | n/a | n/a | performance-critical generic code |

```cpp
// C++23
#include <functional>
#include <iostream>
#include <memory>
#include <queue>

int main()
{
    std::queue<std::move_only_function<void()>> tasks;

    auto data = std::make_unique<int>(7);
    tasks.push([d = std::move(data)] { std::cout << "task sees " << *d << '\n'; });
    // std::function<void()> would refuse this lambda: it isn't copyable.

    while (!tasks.empty())
    {
        tasks.front()();
        tasks.pop();
    }
}
```

**Decision guide:** use a template or `auto` parameter when the callable is used during the call; use `std::function` (or `std::move_only_function`) when you need to store it; use function pointers only for C interop.

## 8. Lambdas with algorithms and ranges

This is where lambdas earn their keep every day.

### The classic algorithms

```cpp
#include <algorithm>
#include <iostream>
#include <numeric>
#include <vector>

int main()
{
    std::vector<int> values{10, 15, 20, 25, 3, 8};

    // for_each: do something with every element
    std::for_each(values.begin(), values.end(), [](int v) { std::cout << v << ' '; });
    std::cout << '\n';

    // find_if: first element matching a predicate
    auto it = std::find_if(values.begin(), values.end(), [](int v) { return v > 18; });
    if (it != values.end())
        std::cout << "first > 18: " << *it << '\n';   // 20

    // count_if with captured state
    int threshold = 9;
    auto count = std::count_if(values.begin(), values.end(),
                               [threshold](int v) { return v > threshold; });
    std::cout << "above " << threshold << ": " << count << '\n';  // 4

    // sort with a custom comparator
    std::sort(values.begin(), values.end(), [](int a, int b) { return a > b; });

    // accumulate with a custom operation
    int sum_of_squares = std::accumulate(values.begin(), values.end(), 0,
                                         [](int acc, int v) { return acc + v * v; });
    std::cout << "sum of squares: " << sum_of_squares << '\n';
}
```

### Sorting real data

Lambdas really shine when the comparison depends on a member:

```cpp
#include <algorithm>
#include <iostream>
#include <string>
#include <vector>

struct Employee
{
    std::string name;
    int age;
    double salary;
};

int main()
{
    std::vector<Employee> staff{
        {"Ada", 36, 9500.0}, {"Linus", 28, 7200.0}, {"Grace", 45, 11000.0}};

    std::sort(staff.begin(), staff.end(),
              [](const Employee& a, const Employee& b) { return a.salary > b.salary; });

    // C++20 ranges: sort by a projection, no comparator lambda needed
    std::ranges::sort(staff, {}, &Employee::age);

    for (const auto& e : staff)
        std::cout << e.name << " (" << e.age << ")\n";
}
```

> 💡 Take parameters as `const T&` in comparators for anything bigger than a few bytes. Taking `Employee` by value would copy two objects (including a `std::string`) on every comparison.

### Functional-style pipelines with C++20 ranges

With classic algorithms, "keep the even numbers, then square them" needs a temporary vector and two passes:

```cpp
#include <algorithm>
#include <iterator>
#include <vector>

int main()
{
    std::vector<int> values{1, 2, 3, 4, 5, 6};
    std::vector<int> result;

    std::copy_if(values.begin(), values.end(), std::back_inserter(result),
                 [](int v) { return v % 2 == 0; });

    std::transform(result.begin(), result.end(), result.begin(),
                   [](int v) { return v * v; });
}
```

C++20 ranges let you compose the same lambdas into a lazy pipeline, with no temporary container:

```cpp
#include <iostream>
#include <ranges>
#include <vector>

int main()
{
    std::vector<int> values{1, 2, 3, 4, 5, 6};

    auto even_squares = values
                      | std::views::filter([](int v) { return v % 2 == 0; })
                      | std::views::transform([](int v) { return v * v; });

    for (int v : even_squares)
        std::cout << v << ' ';   // 4 16 36
    std::cout << '\n';
}
```

This is the functional style in its natural form: functions treated as values, small composable steps, no explicit loops, and no mutation of the input.

> ⚠️ Views are lazy and hold references to their source. Don't return a view built over a local vector from a function, and don't let the lambdas inside capture locals by reference if the view escapes. It's the same dangling rule as [section 6](#6-the-1-lambda-bug-dangling-captures).

## 9. Generic and template lambdas

### Generic lambdas (C++14)

Use `auto` in the parameter list, and the lambda's `operator()` becomes a template:

```cpp
#include <iostream>
#include <string>

int main()
{
    auto add = [](auto a, auto b) { return a + b; };

    std::cout << add(1, 2) << '\n';                            // 3
    std::cout << add(2.5, 3.5) << '\n';                        // 6
    std::cout << add(std::string("con"), std::string("cat")) << '\n';  // concat
}
```

Generic lambdas are great with forwarding references when you want to pass arguments along unchanged:

```cpp
auto log_and_call = [](auto&& f, auto&&... args) {
    std::cout << "calling...\n";
    return std::forward<decltype(f)>(f)(std::forward<decltype(args)>(args)...);
};
```

### Template lambdas (C++20)

`auto` parameters have one limitation: you can't name the type. What if both arguments must be the *same* type, or you need the element type of a vector? C++20 lets you write a template parameter list directly:

```cpp
#include <iostream>
#include <vector>

int main()
{
    // Both arguments must have the same type T.
    auto max_of = []<typename T>(T a, T b) { return a > b ? a : b; };

    // Name the element type of any vector.
    auto print_all = []<typename T>(const std::vector<T>& v) {
        for (const T& x : v)
            std::cout << x << ' ';
        std::cout << '\n';
    };

    std::cout << max_of(3, 7) << '\n';     // 7
    // max_of(3, 7.5);                     // error: T can't be both int and double

    print_all(std::vector<int>{1, 2, 3});
    print_all(std::vector<char>{'a', 'b'});
}
```

### Constrained lambdas with concepts (C++20)

Combine generic lambdas with concepts to say exactly what you accept:

```cpp
#include <concepts>
#include <iostream>

int main()
{
    auto twice = [](std::integral auto x) { return x * 2; };

    std::cout << twice(21) << '\n';   // 42
    // twice(1.5);                    // error: double is not integral
}
```

### Lambdas and templates together

Combined with function templates, lambdas let you write algorithms that are generic over *behavior*, not just types:

```cpp
#include <iostream>

template <typename Func, typename T>
T apply_n(Func f, T value, int times)
{
    for (int i = 0; i < times; ++i)
        value = f(value);
    return value;
}

int main()
{
    auto square = [](int x) { return x * x; };
    std::cout << apply_n(square, 2, 3) << '\n';   // ((2^2)^2)^2 = 256
}
```

This is the same idea the whole standard library is built on: the algorithm handles the *how*, and the lambda supplies the *what*.

## 10. Lambdas through the standards: C++11 to C++23

Lambdas arrived in C++11, and nearly every standard since has improved them.

| Standard | Lambda feature | What it gives you |
|---|---|---|
| C++11 | Lambdas, `[=]`, `[&]`, `mutable` | The basics |
| C++14 | Generic lambdas (`auto` params) | Template `operator()` for free |
| C++14 | Init captures `[x = expr]` | Move-only captures, computed captures |
| C++14 | Return type deduction with multiple `return`s | Fewer explicit `-> T` |
| C++17 | `constexpr` lambdas (implicit when possible) | Use lambdas at compile time |
| C++17 | `[*this]` | Capture a copy of the enclosing object |
| C++20 | Template parameter lists `[]<typename T>` | Name and constrain types |
| C++20 | Implicit `this` via `[=]` deprecated; `[=, this]` allowed | Fewer accidental dangling `this` |
| C++20 | Pack expansion in init captures `[...xs = std::move(xs)]` | Perfect forwarding into lambdas |
| C++20 | Stateless lambdas are default-constructible and assignable | Use `decltype(lambda)` as a type |
| C++20 | Lambdas in unevaluated contexts | `decltype([]{})` inside templates |
| C++20 | `consteval` lambdas | Force compile-time evaluation |
| C++23 | Deducing `this` (explicit object parameter) | Recursive lambdas, no tricks |
| C++23 | `static` lambdas | No `this` overhead for captureless lambdas |
| C++23 | `()` optional even with specifiers (`[] mutable {}`) | Less noise |
| C++23 | Attributes on lambdas (`[] [[nodiscard]] () {...}`) | Same expressiveness as functions |

A few of these deserve an example.

### `constexpr` lambdas (C++17)

```cpp
#include <array>

int main()
{
    constexpr auto square = [](int x) { return x * x; };

    static_assert(square(5) == 25);          // evaluated at compile time
    std::array<int, square(3)> buffer{};     // size 9, known at compile time
    return static_cast<int>(buffer.size()) - 9;
}
```

### Stateless lambdas as types (C++20)

Because captureless lambdas are default-constructible in C++20, you can use their type as a comparator or deleter without passing an instance around:

```cpp
#include <cstdio>
#include <iostream>
#include <memory>
#include <set>
#include <string>

int main()
{
    // A set ordered by string length.
    auto by_length = [](const std::string& a, const std::string& b) {
        return a.size() < b.size();
    };
    std::set<std::string, decltype(by_length)> words{"banana", "fig", "apple"};

    for (const auto& w : words)
        std::cout << w << ' ';   // fig apple banana
    std::cout << '\n';

    // A zero-overhead RAII wrapper for FILE*, with a lambda as the deleter.
    using unique_file = std::unique_ptr<std::FILE, decltype([](std::FILE* f) { std::fclose(f); })>;
    unique_file log{std::fopen("lambda.log", "w")};
    if (log)
        std::fputs("closed automatically\n", log.get());
}
```

That second example is the RAII `unique_ptr`-with-custom-deleter pattern, but the deleter is now a one-liner and adds no size to the pointer.

### Recursive lambdas with deducing `this` (C++23)

A lambda can't refer to itself by name, because the variable it's being assigned to isn't complete yet. The old workarounds (a `std::function`, or passing the lambda to itself) were clumsy. C++23's explicit object parameter solves it cleanly:

```cpp
// C++23
#include <iostream>

int main()
{
    auto fib = [](this auto self, int n) -> int {
        return n < 2 ? n : self(n - 1) + self(n - 2);
    };

    std::cout << fib(10) << '\n';  // 55
}
```

`self` is the lambda object itself, so the lambda can call itself directly.

### `static` lambdas (C++23)

A captureless lambda doesn't need a `this` pointer. Marking it `static` makes `operator()` a static member function, which can save a register in hot code passed to algorithms:

```cpp
// C++23
#include <algorithm>
#include <vector>

int main()
{
    std::vector<int> v{3, 1, 2};
    std::ranges::sort(v, [](int a, int b) static { return a < b; });
}
```

> 💡 **Compiler support:** everything up to C++20 in this post compiles with GCC 11+, Clang 16+ and Visual Studio 2022. Deducing `this` needs GCC 14, Clang 18 or MSVC 19.32 (Visual Studio 2022 17.2). Compile with `-std=c++23` (GCC/Clang) or `/std:c++latest` (MSVC).

## 11. Handy patterns

### Immediately invoked lambda for `const` initialization

When a variable needs complex logic to initialize, people often leave it non-`const` and assign to it in branches. An immediately invoked lambda keeps it `const`:

```cpp
#include <iostream>
#include <string>

int main(int argc, char**)
{
    const std::string mode = [&] {
        if (argc > 2)
            return std::string("batch");
        if (argc > 1)
            return std::string("single");
        return std::string("interactive");
    }();   // <- called right away

    std::cout << "mode: " << mode << '\n';
}
```

### The overload pattern for `std::visit`

Combine several lambdas into one overloaded function object, then visit a `std::variant`:

```cpp
#include <iostream>
#include <string>
#include <variant>

template <typename... Ts>
struct overloaded : Ts...
{
    using Ts::operator()...;
};

int main()
{
    std::variant<int, double, std::string> value = std::string("hello");

    std::visit(overloaded{
                   [](int i) { std::cout << "int: " << i << '\n'; },
                   [](double d) { std::cout << "double: " << d << '\n'; },
                   [](const std::string& s) { std::cout << "string: " << s << '\n'; },
               },
               value);
}
```

`overloaded` inherits from every lambda's closure type and pulls in all their `operator()`s, so overload resolution picks the right one. (In C++17 you also need a deduction guide; since C++20, aggregate deduction makes it unnecessary.)

### A scope guard in five lines

In the RAII post we wrote a transaction guard. A lambda makes a generic one trivial:

```cpp
#include <iostream>
#include <utility>

template <typename F>
class scope_exit
{
public:
    explicit scope_exit(F f) : f_(std::move(f)) {}
    ~scope_exit() { f_(); }

    scope_exit(const scope_exit&) = delete;
    scope_exit& operator=(const scope_exit&) = delete;

private:
    F f_;
};

int main()
{
    std::cout << "open resource\n";
    scope_exit cleanup([] { std::cout << "cleanup runs on every exit path\n"; });
    std::cout << "work...\n";
}
```

The destructor calls whatever lambda you gave it, so any "undo this when we leave" logic becomes one line at the point where you acquire the thing.

## 12. Common mistakes

| Mistake | Why it hurts | Do this instead |
|---|---|---|
| Capturing locals by reference in a lambda that escapes | Dangling reference, undefined behavior | Capture by value or move ownership in (`[p = std::move(p)]`) |
| `[this]` in async callbacks | Object may be gone when the callback runs | `[*this]`, or `[self = shared_from_this()]` |
| Using `[=]` and assuming members are copied | Before C++20 it captured `this`, not the members | Write `[=, this]` or `[*this]` explicitly |
| `[=]` with raw pointers or `string_view` | Copies the pointer, not the data | Capture an owning type (`std::string`, `shared_ptr`) |
| Expecting by-value captures to update | Captures are copied at creation time | Capture by reference (if it's safe) or re-create the lambda |
| Relying on `mutable` state after passing to an algorithm | Algorithms may copy the lambda | Keep the state outside and capture it by reference |
| `std::function` in hot loops | Indirect call, possible allocation, no inlining | Template or `auto` parameter |
| Storing a move-only lambda in `std::function` | Doesn't compile | `std::move_only_function` (C++23) |
| Huge multi-screen lambdas | Hard to read, test and debug | Extract a named function |
| `[&]` or `[=]` by habit everywhere | Hides what the lambda depends on | List captures explicitly for anything non-trivial |
| Taking large objects by value in comparators | A copy on every comparison | `const T&` parameters |

## 13. Cheat sheet

- **A lambda is a class:** captures are members, the body is `operator()`, and it's `const` unless you say `mutable`.
- **Captures happen at creation time.** By value copies *now*; by reference sees changes but must not outlive the variable.
- **Escaping lambdas** (returned, stored, sent to threads) should capture **by value or by ownership**. Non-escaping lambdas (algorithms) can use `[&]`.
- **Move-only resources:** `[p = std::move(ptr)]`, stored in `std::move_only_function`.
- **Inside classes:** prefer `[this]` only for short-lived lambdas; `[*this]` or `shared_from_this()` for async.
- **Accepting lambdas:** template / `auto` (fast) → `std::function` (storable) → `std::move_only_function` (storable, move-only) → function pointer (C APIs, captureless only).
- **Generic:** `auto` params (C++14), `[]<typename T>` (C++20), constrain with concepts.
- **Modern extras:** `constexpr` lambdas (C++17), lambdas as types with `decltype` (C++20), recursion with `this auto self` (C++23).
- **Keep them small.** If a lambda needs a comment explaining what it does, it probably wants a name.

## Conclusion

Lambdas look like syntax sugar, and in a sense they are: the compiler is writing the same function object classes we used to write by hand. But that sugar changed how C++ is written. Algorithms became pleasant to use, callbacks stopped needing boilerplate classes, and generic code got dramatically shorter.

Combined with templates and concepts, lambdas are the foundation of modern generic programming in C++. They're everywhere: in standard algorithms and ranges, in asynchronous code and thread pools, in event handling, and in high-performance systems where the optimizer inlines them away completely.

The one habit that separates safe lambda code from buggy lambda code is a single question, asked every time you write a capture list: ***"Will this lambda outlive what it captures?"*** Answer it honestly, and lambdas become one of the most pleasant tools the language has.

### Further reading

- [Lambda expressions on cppreference](https://en.cppreference.com/w/cpp/language/lambda)
- [P0806: Deprecate implicit capture of `this` via `[=]`](https://wg21.link/P0806)
- [C++23's Deducing this (Microsoft C++ Team Blog)](https://devblogs.microsoft.com/cppblog/cpp23-deducing-this/)
- [Fun with "deducing this" lambdas (Arthur O'Dwyer)](https://quuxplusone.github.io/blog/2024/01/23/capturing-lambda-deducing-this)
- [C++23 language features (C++ Stories)](https://www.cppstories.com/2024/cpp23_lang/)
- [C++ Insights: see what the compiler generates](https://cppinsights.io)
