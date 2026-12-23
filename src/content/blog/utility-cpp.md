---
title: "C++ Utility Types for Beginners: pair, tuple, optional, variant, any and expected"
description: "A plain-language guide to the small standard library types that make everyday C++ safer and clearer: std::pair, std::tuple, std::optional, std::variant, std::any and C++23's std::expected, with compilable examples and a simple guide for choosing between them."
publishedAt: 2026-11-27
draft: false
tags: [cpp, modern-cpp, standard-library, optional, variant, expected]
---

# C++ Utility Types for Beginners: pair, tuple, optional, variant, any and expected

> **TL;DR:** The standard library has a small family of "box" types that each answer one everyday question. *Two values together?* `std::pair`. *Several values together?* `std::tuple` (or better, a `struct`). *A value that might be missing?* `std::optional`. *One value out of a fixed list of types?* `std::variant`. *A value of any type at all?* `std::any`. *A result or an error?* `std::expected` (C++23). Pick the most specific box that fits, and your code says what it means.

Here is a function you might write in your first week of C++:

```cpp
#include <iostream>
#include <string>
#include <vector>

// Returns the index of the name, or -1 if it isn't there.
int find_name(const std::vector<std::string>& names, const std::string& wanted)
{
    for (int i = 0; i < static_cast<int>(names.size()); ++i)
        if (names[i] == wanted)
            return i;
    return -1;
}

int main()
{
    std::vector<std::string> names{"Ada", "Linus", "Grace"};
    int index = find_name(names, "Bjarne");
    std::cout << names[index] << '\n';   // oops: names[-1]
}
```

The `-1` is a **sentinel value**: a "special" number that secretly means *nothing found*. The problem is that nothing forces the caller to check for it. Forget once, and you read memory that doesn't belong to you.

Modern C++ gives you small, ready-made types that make this kind of meaning **visible in the type itself**. With `std::optional<int>`, the return type literally says "an int, or nothing". This post walks through six of these types, one at a time, and finishes with a simple guide for picking the right one.

## Contents

- [C++ Utility Types for Beginners: pair, tuple, optional, variant, any and expected](#c-utility-types-for-beginners-pair-tuple-optional-variant-any-and-expected)
  - [Contents](#contents)
  - [1. The six types at a glance](#1-the-six-types-at-a-glance)
  - [2. std::pair: two values together](#2-stdpair-two-values-together)
    - [Structured bindings: give the parts real names (C++17)](#structured-bindings-give-the-parts-real-names-c17)
    - [Where you'll meet pairs](#where-youll-meet-pairs)
  - [3. std::tuple: many values together](#3-stdtuple-many-values-together)
    - [Returning several values from a function](#returning-several-values-from-a-function)
    - [Don't let tuples grow too big](#dont-let-tuples-grow-too-big)
  - [4. std::optional: a value that might be missing](#4-stdoptional-a-value-that-might-be-missing)
    - [Getting the value out](#getting-the-value-out)
    - [Why not just return a pointer?](#why-not-just-return-a-pointer)
  - [5. std::variant: one of several types](#5-stdvariant-one-of-several-types)
    - [Asking safely](#asking-safely)
    - [std::visit: handle every case](#stdvisit-handle-every-case)
    - [Why not a plain `union`?](#why-not-a-plain-union)
  - [6. std::any: a value of any type](#6-stdany-a-value-of-any-type)
  - [7. std::expected: a value or an error (C++23)](#7-stdexpected-a-value-or-an-error-c23)
    - [expected vs. exceptions](#expected-vs-exceptions)
  - [8. How to choose](#8-how-to-choose)
  - [9. Common mistakes](#9-common-mistakes)
  - [10. Cheat sheet](#10-cheat-sheet)
  - [Conclusion](#conclusion)
    - [Further reading](#further-reading)

## 1. The six types at a glance

| Type | Header | Holds | Since |
|---|---|---|---|
| `std::pair<A, B>` | `<utility>` | exactly two values | C++98 |
| `std::tuple<A, B, C...>` | `<tuple>` | any fixed number of values | C++11 |
| `std::optional<T>` | `<optional>` | a `T`, or nothing | C++17 |
| `std::variant<A, B, C...>` | `<variant>` | exactly one of the listed types | C++17 |
| `std::any` | `<any>` | one value of any type | C++17 |
| `std::expected<T, E>` | `<expected>` | a `T` (success) or an `E` (error) | C++23 |

You can split them into two groups:

- **"And" types**: `pair` and `tuple` hold *all* their values at the same time (an int **and** a string).
- **"Or" types**: `optional`, `variant`, `any` and `expected` hold *one* thing out of several possibilities (an int **or** nothing, an int **or** a string, a value **or** an error).

Keep that split in mind; it makes choosing much easier.

## 2. std::pair: two values together

`std::pair` is the simplest of all: a tiny struct with two public members called `first` and `second`.

```cpp
#include <iostream>
#include <utility>

int main()
{
    std::pair<int, double> p{10, 3.14};
    std::cout << p.first << ' ' << p.second << '\n';   // 10 3.14

    auto q = std::make_pair(42, 2.5);   // types deduced: pair<int, double>
    std::pair r{1, 'x'};                // C++17: also deduced, pair<int, char>

    std::cout << q.first << ' ' << r.second << '\n';   // 42 x
}
```

### Structured bindings: give the parts real names (C++17)

`first` and `second` don't tell you much. **Structured bindings** let you unpack a pair into named variables in one line:

```cpp
#include <iostream>
#include <utility>

int main()
{
    std::pair<int, int> point{3, 4};

    auto [x, y] = point;   // x = 3, y = 4
    std::cout << "x=" << x << " y=" << y << '\n';
}
```

### Where you'll meet pairs

- **Maps.** Every element of a `std::map` is a `pair<const Key, Value>`. Structured bindings make looping over a map pleasant:

```cpp
#include <iostream>
#include <map>
#include <string>

int main()
{
    std::map<std::string, int> ages{{"Ada", 36}, {"Linus", 28}};

    for (const auto& [name, age] : ages)
        std::cout << name << " is " << age << '\n';
}
```

- **Returning two values** from a function, for example `std::minmax` returns the smallest and largest value as a pair.
- **Intermediate results** inside algorithms, like "position and value".

## 3. std::tuple: many values together

A `std::tuple` is a pair that isn't limited to two. It can hold any fixed number of values, each with its own type.

```cpp
#include <iostream>
#include <string>
#include <tuple>

int main()
{
    std::tuple<int, double, std::string> t{1, 3.14, "C++"};

    // Access by position (counting from 0)...
    std::cout << std::get<0>(t) << '\n';   // 1
    std::cout << std::get<2>(t) << '\n';   // C++

    // ...or by type, when that type appears only once.
    std::cout << std::get<double>(t) << '\n';   // 3.14

    // Or unpack everything with structured bindings.
    auto [id, score, name] = t;
    std::cout << id << ' ' << score << ' ' << name << '\n';
}
```

Note that `std::get<0>` uses a number known at **compile time**. You can't write `std::get<i>(t)` with a normal loop variable `i`, because each element can be a different type.

### Returning several values from a function

```cpp
#include <iostream>
#include <string>
#include <tuple>

std::tuple<int, int, std::string> parse_date()
{
    return {2026, 12, "December"};   // braces build the tuple
}

int main()
{
    auto [year, month, month_name] = parse_date();
    std::cout << month_name << ' ' << year << '\n';
}
```

### Don't let tuples grow too big

Tuples are handy, but `std::get<3>(t)` says nothing about *what* the fourth value is. Once you have more than two or three values, or the values travel far through your code, a plain `struct` is clearer:

```cpp
#include <iostream>
#include <string>

struct Date
{
    int year;
    int month;
    std::string month_name;
};

Date parse_date()
{
    return {2026, 12, "December"};
}

int main()
{
    Date d = parse_date();
    std::cout << d.month_name << ' ' << d.year << '\n';   // names, not numbers

    auto [y, m, name] = parse_date();   // structured bindings work on structs too
    std::cout << y << '-' << m << '\n';
}
```

> 💡 Rule of thumb: use `tuple` for short-lived, local grouping (and in generic template code). Use a `struct` when the group has a meaning worth naming.

## 4. std::optional: a value that might be missing

`std::optional<T>` holds either a `T` or **nothing** (written `std::nullopt`). It's the honest replacement for sentinel values like `-1`, empty strings or `nullptr`.

Let's fix the function from the introduction:

```cpp
#include <iostream>
#include <optional>
#include <string>
#include <vector>

std::optional<std::size_t> find_name(const std::vector<std::string>& names,
                                     const std::string& wanted)
{
    for (std::size_t i = 0; i < names.size(); ++i)
        if (names[i] == wanted)
            return i;          // "here is a value"
    return std::nullopt;       // "there is no value"
}

int main()
{
    std::vector<std::string> names{"Ada", "Linus", "Grace"};

    if (auto index = find_name(names, "Grace"))   // true if it holds a value
        std::cout << "found at " << *index << '\n';   // * gets the value out
    else
        std::cout << "not found\n";
}
```

The return type now **tells** the caller that the answer might be missing. The `if (auto index = ...)` style makes checking natural.

### Getting the value out

| Way | What happens if it's empty |
|---|---|
| `*opt` or `opt->member` | **Undefined behavior.** Only use after checking. |
| `opt.value()` | Throws `std::bad_optional_access`. |
| `opt.value_or(fallback)` | Returns `fallback`. |
| `opt.has_value()` / `if (opt)` | Just tells you whether there is a value. |

`value_or` is great for defaults:

```cpp
#include <iostream>
#include <optional>
#include <string>

std::optional<std::string> nickname_of(const std::string& name)
{
    if (name == "Robert")
        return "Bob";
    return std::nullopt;
}

int main()
{
    std::cout << nickname_of("Robert").value_or("(none)") << '\n';   // Bob
    std::cout << nickname_of("Ada").value_or("(none)") << '\n';      // (none)
}
```

### Why not just return a pointer?

A pointer *can* mean "maybe nothing", but it also raises other questions: who owns it, how long is it valid, should I `delete` it? `std::optional` stores the value **inside itself**, with no heap allocation. It's a value, with no ownership puzzles.

> 💡 C++23 added "chaining" helpers: `opt.transform(f)`, `opt.and_then(f)` and `opt.or_else(f)`. They let you apply steps to an optional without writing an `if` for each one. Worth a look once the basics feel comfortable.

## 5. std::variant: one of several types

Sometimes a value can be one of a few **different types**. A setting in a config file might be a number, a decimal or a piece of text. `std::variant` holds exactly one of the types you list, and always remembers which one.

```cpp
#include <iostream>
#include <string>
#include <variant>

int main()
{
    std::variant<int, double, std::string> setting;   // starts as int (0)

    setting = 10;
    std::cout << std::get<int>(setting) << '\n';      // 10

    setting = 3.14;
    std::cout << std::get<double>(setting) << '\n';   // 3.14

    setting = std::string("dark mode");
    std::cout << setting.index() << '\n';             // 2: the third type is active
}
```

### Asking safely

If you ask for the wrong type, `std::get` throws `std::bad_variant_access`. To check first, use `std::holds_alternative` or `std::get_if`:

```cpp
#include <iostream>
#include <string>
#include <variant>

int main()
{
    std::variant<int, std::string> v = 42;

    if (std::holds_alternative<int>(v))
        std::cout << "it's an int\n";

    if (auto* text = std::get_if<std::string>(&v))   // pointer, or nullptr
        std::cout << "text: " << *text << '\n';
    else
        std::cout << "not a string\n";
}
```

### std::visit: handle every case

The nicest way to work with a variant is `std::visit`. You give it a function that can accept *every* type in the variant, and it calls the right version for whatever is stored right now.

With a generic lambda (`auto` parameter), one function handles all types:

```cpp
#include <iostream>
#include <string>
#include <variant>

int main()
{
    std::variant<int, double, std::string> v = std::string("hello");

    std::visit([](const auto& value) { std::cout << value << '\n'; }, v);
}
```

When each type needs different handling, combine several lambdas with the small `overloaded` helper. This is the closest thing C++ has to "pattern matching":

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
    std::variant<int, double, std::string> v = 3.5;

    std::visit(overloaded{
                   [](int i) { std::cout << "an int: " << i << '\n'; },
                   [](double d) { std::cout << "a double: " << d << '\n'; },
                   [](const std::string& s) { std::cout << "a string: " << s << '\n'; },
               },
               v);
}
```

A big plus: if you add a new type to the variant and forget to handle it, the code **stops compiling**. The compiler reminds you of every place that needs updating.

### Why not a plain `union`?

C has `union`, which can also store one of several types. But a `union` doesn't remember which type is inside. Read the wrong one and you get undefined behavior. A `union` also can't safely hold types like `std::string` that need constructors and destructors. `std::variant` fixes both problems: it tracks the active type and properly creates and destroys whatever it holds.

## 6. std::any: a value of any type

`std::any` is the most flexible box: it can hold a value of **any** copyable type, and the type can change at any time.

```cpp
#include <any>
#include <iostream>
#include <string>

int main()
{
    std::any a = 10;
    std::cout << std::any_cast<int>(a) << '\n';           // 10

    a = std::string("C++");
    std::cout << std::any_cast<std::string>(a) << '\n';   // C++

    if (a.type() == typeid(std::string))
        std::cout << "currently holds a string\n";

    try
    {
        std::cout << std::any_cast<int>(a) << '\n';       // wrong type!
    }
    catch (const std::bad_any_cast& e)
    {
        std::cout << "bad cast: " << e.what() << '\n';
    }
}
```

That flexibility has a price:

- **You must know the exact type to get the value back.** `any_cast<long>` on an `int` fails.
- **It costs more.** Big values are stored on the heap, and every access is checked at run time.
- **The compiler can't help you.** With `variant`, a missing case is a compile error. With `any`, it's a run-time surprise.

`std::any` uses a technique called **type erasure**: it "forgets" the static type and keeps a little bit of run-time information instead. Use it only when you truly can't know the types at compile time, for example a plugin system or a property bag where users store their own types. If you can list the possible types, use `std::variant` instead.

## 7. std::expected: a value or an error (C++23)

`std::optional` tells you *that* something failed, but not *why*. `std::expected<T, E>` holds either a successful value of type `T` **or** an error of type `E`.

```cpp
// C++23
#include <expected>
#include <iostream>
#include <string>

std::expected<int, std::string> parse_age(const std::string& text)
{
    if (text.empty())
        return std::unexpected("input is empty");

    int value = 0;
    for (char c : text)
    {
        if (c < '0' || c > '9')
            return std::unexpected("not a number: " + text);
        value = value * 10 + (c - '0');
    }
    return value;   // success
}

int main()
{
    for (std::string input : {"42", "", "4x2"})
    {
        auto result = parse_age(input);
        if (result)
            std::cout << "age = " << *result << '\n';
        else
            std::cout << "error: " << result.error() << '\n';
    }
}
```

Output:

```text
age = 42
error: input is empty
error: not a number: 4x2
```

The pattern is the same as `optional`: check with `if (result)`, read with `*result`, and use `result.error()` for the failure. `std::unexpected(...)` is how you say "this is an error, not a value".

### expected vs. exceptions

C++ already has exceptions, so why another error tool?

| Exceptions | `std::expected` |
|---|---|
| The error is invisible in the function signature | The return type says "this can fail" |
| Great for rare, truly exceptional problems | Great for failures that happen as part of normal flow |
| The caller can forget to handle it (it flies up) | The caller has to unwrap the result to get the value |
| Some projects (games, embedded) turn them off | Works everywhere |

A good rule: if failure is a **normal, expected outcome** (bad user input, a missing file, a parse error), `std::expected` fits nicely. If failure means something is **seriously wrong** (out of memory, a broken invariant), exceptions are still a good choice.

> 💡 **Compiler support:** `std::expected` needs GCC 12+, Clang 16+ or Visual Studio 2022 17.3+, compiled with `-std=c++23` (GCC/Clang) or `/std:c++latest` (MSVC). Like `optional`, it also has `and_then`, `transform` and `or_else` for chaining steps.

## 8. How to choose

Ask yourself one question at a time:

1. **Do I need several values at once?**
   - Two, short-lived: `std::pair`.
   - A few, short-lived: `std::tuple`.
   - Anything with meaning or a long life: a **`struct` with named members**.
2. **Might the value be missing, and "why" doesn't matter?** `std::optional<T>`.
3. **Might the operation fail, and the caller needs to know why?** `std::expected<T, E>`.
4. **Is it one of a known list of types?** `std::variant<A, B, C>`.
5. **Could it truly be any type, unknown until run time?** `std::any` (rarely the right answer).

The general principle is: **prefer the most specific type that fits.** A specific type gives the compiler more information, and the compiler can then catch more of your mistakes.

| Instead of... | Prefer... |
|---|---|
| returning `-1`, `""` or `nullptr` for "not found" | `std::optional` |
| `std::any` with a known set of types | `std::variant` |
| a C `union` | `std::variant` |
| a bool return value plus an "out" parameter for the error | `std::expected` |
| a big tuple passed around | a `struct` |

## 9. Common mistakes

| Mistake | Why it hurts | Do this instead |
|---|---|---|
| Using `*opt` without checking | Undefined behavior if it's empty | `if (opt)`, `value_or()`, or `value()` |
| Sentinel values (`-1`, `""`) for "nothing" | Caller can forget to check, bugs go silent | Return `std::optional<T>` |
| `std::get<T>(variant)` on the wrong type | Throws `std::bad_variant_access` | `std::visit`, `std::get_if` or `holds_alternative` |
| Reaching for `std::any` by default | Slower, and the compiler can't check anything | `std::variant` with the known types |
| Big tuples with `std::get<4>(t)` | Nobody remembers what slot 4 means | A `struct` with named fields |
| `std::optional<T&>` | Not allowed before C++26 | `T*` (non-owning) or `std::optional<std::reference_wrapper<T>>` |
| Using `optional` when the caller needs a reason | "It failed" with no explanation | `std::expected<T, E>` |
| `std::any_cast<long>` on a stored `int` | Must match the exact type | Cast to exactly the stored type |

## 10. Cheat sheet

- **"And" types** hold everything at once: `pair` (2 values), `tuple` (N values). Prefer a named `struct` for anything that matters.
- **"Or" types** hold one thing: `optional` (value or nothing), `variant` (one of a list), `any` (anything), `expected` (value or error).
- **Structured bindings** (`auto [a, b] = ...;`) unpack pairs, tuples and structs into named variables.
- **`optional`**: check with `if (opt)`, read with `*opt`, default with `value_or()`.
- **`variant`**: handle all cases with `std::visit`, combine lambdas with `overloaded`.
- **`any`**: only when types are truly unknown at compile time; read with `std::any_cast<T>`.
- **`expected`**: return `std::unexpected(err)` on failure; read `*r` or `r.error()`.
- **Pick the most specific type** that fits. More specific = more help from the compiler.

## Conclusion

None of these types is complicated on its own. Each one is just a small box with a clear rule about what's inside. Their real value is that they **put meaning into the type**. When a function returns `std::optional<User>`, you know without reading any comment that the user might not exist. When it returns `std::expected<Config, ParseError>`, you know it can fail and that you'll learn why.

That's the quiet theme of modern C++: instead of relying on conventions that people must remember ("-1 means not found"), describe the situation in the type system and let the compiler check it for you.

**Try it yourself:** find a function in your code that returns `-1`, `nullptr` or an empty string to mean "nothing". Change it to return `std::optional`, and see how the compiler guides you to every caller that needs updating.

---

*If you found this useful, share it with someone who's still returning `-1` for "not found". Previously in this series: [RAII in C++](/blog/raii-cpp) and [C++ Lambdas](/blog/lambdas-cpp).*

### Further reading

- [std::optional on cppreference](https://en.cppreference.com/w/cpp/utility/optional)
- [std::variant on cppreference](https://en.cppreference.com/w/cpp/utility/variant)
- [std::expected on cppreference](https://en.cppreference.com/w/cpp/utility/expected)
- [std::any on cppreference](https://en.cppreference.com/w/cpp/utility/any)
- [Structured bindings on cppreference](https://en.cppreference.com/w/cpp/language/structured_binding)
