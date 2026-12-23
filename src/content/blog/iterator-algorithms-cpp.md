---
title: "C++ Iterators and Algorithms for Beginners: Stop Writing the Same Loop Twice"
description: "A plain-language guide to iterators, begin/end and the <algorithm> header in modern C++: half-open ranges, iterator categories and invalidation, sort, find, count, transform, copy, remove_if and the erase-remove idiom, plus a first look at C++20 ranges, with compilable examples."
publishedAt: 2026-09-21
draft: false
tags: [cpp, modern-cpp, iterators, algorithms, stl, ranges]
---

# C++ Iterators and Algorithms for Beginners: Stop Writing the Same Loop Twice

> **TL;DR:** An **iterator** is a "smart finger" that points at one element of a container and can move to the next one. Every container hands you two of them: `begin()` (the first element) and `end()` (one step *past* the last). The functions in `<algorithm>` (`sort`, `find`, `count`, `transform`, `copy`, `remove_if` and many more) work on any such pair, so **one algorithm works with every container**. Learn the common ones and your loops start describing *what* you want instead of *how* to do it.

Here are three loops you might write in your first month of C++:

```cpp
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> values{1, 2, 2, 3, 2};

    // 1. Is there a 3 in it?
    bool found = false;
    for (int v : values)
        if (v == 3) { found = true; break; }

    // 2. How many 2s are there?
    int count = 0;
    for (int v : values)
        if (v == 2) ++count;

    // 3. Make a copy with every value times 10.
    std::vector<int> scaled;
    for (int v : values)
        scaled.push_back(v * 10);

    std::cout << found << ' ' << count << ' ' << scaled.size() << '\n';
}
```

Each loop is fine. But to know what any of them does, you have to *read* it, line by line. Now the same three jobs using the standard library:

```cpp
#include <algorithm>
#include <iostream>
#include <iterator>
#include <vector>

int main()
{
    std::vector<int> values{1, 2, 2, 3, 2};

    bool found = std::find(values.begin(), values.end(), 3) != values.end();
    auto count = std::count(values.begin(), values.end(), 2);

    std::vector<int> scaled;
    std::transform(values.begin(), values.end(), std::back_inserter(scaled),
                   [](int v) { return v * 10; });

    std::cout << found << ' ' << count << ' ' << scaled.size() << '\n';
}
```

The names **say** what happens: *find*, *count*, *transform*. That's the whole promise of algorithms. To use them, though, you first need to understand the little objects they're built on: **iterators**.

## Contents

- [C++ Iterators and Algorithms for Beginners: Stop Writing the Same Loop Twice](#c-iterators-and-algorithms-for-beginners-stop-writing-the-same-loop-twice)
  - [Contents](#contents)
  - [1. The big idea: separate data from operations](#1-the-big-idea-separate-data-from-operations)
  - [2. What is an iterator?](#2-what-is-an-iterator)
    - [The classic iterator loop](#the-classic-iterator-loop)
    - [Read-only iterators](#read-only-iterators)
  - [3. begin() and end(): the half-open range](#3-begin-and-end-the-half-open-range)
    - [Why "one past the end"?](#why-one-past-the-end)
    - [The golden rule: never dereference end()](#the-golden-rule-never-dereference-end)
    - [std::begin and std::end: works on plain arrays too](#stdbegin-and-stdend-works-on-plain-arrays-too)
  - [4. Not all iterators are equal](#4-not-all-iterators-are-equal)
  - [5. Iterator invalidation: when your finger points at nothing](#5-iterator-invalidation-when-your-finger-points-at-nothing)
  - [6. The essential algorithms](#6-the-essential-algorithms)
    - [sort: put elements in order](#sort-put-elements-in-order)
    - [find: where is this value?](#find-where-is-this-value)
    - [count: how many?](#count-how-many)
    - [transform: change every element](#transform-change-every-element)
    - [copy: copy a range somewhere else](#copy-copy-a-range-somewhere-else)
    - [Output iterators that grow: std::back\_inserter](#output-iterators-that-grow-stdback_inserter)
  - [7. remove\_if and the erase-remove idiom](#7-remove_if-and-the-erase-remove-idiom)
    - [The C++20 shortcut: std::erase\_if](#the-c20-shortcut-stderase_if)
  - [8. Putting it together](#8-putting-it-together)
    - [Writing your own range-based functions](#writing-your-own-range-based-functions)
  - [9. A first look at C++20 ranges](#9-a-first-look-at-c20-ranges)
  - [10. Algorithm or loop?](#10-algorithm-or-loop)
  - [11. Common mistakes](#11-common-mistakes)
  - [12. Cheat sheet](#12-cheat-sheet)
  - [Conclusion](#conclusion)
    - [Further reading](#further-reading)

## 1. The big idea: separate data from operations

Imagine the standard library had **no** iterators. Every container would need its own `sort`, its own `find`, its own `count`... With 7 containers and 100 operations, that's 700 functions to write, test and learn.

The standard library avoids this with a simple split:

- **Containers** store data. Each one knows how to hand out iterators to walk through its elements.
- **Algorithms** perform operations. Each one works on "a range of elements given by two iterators", without knowing or caring which container they came from.
- **Iterators** are the glue between the two.

```text
   containers                iterators               algorithms
 ┌─────────────┐                                  ┌─────────────┐
 │ vector      │──┐                           ┌──>│ sort        │
 │ deque       │──┤                           ├──>│ find        │
 │ list        │──┼──> begin(), end()  ───────┼──>│ count       │
 │ array       │──┤                           ├──>│ transform   │
 │ plain array │──┘                           └──>│ ...         │
 └─────────────┘                                  └─────────────┘
```

Now 7 containers plus 100 algorithms is just 107 things, and every algorithm automatically works with every container (and with your own types, if they provide iterators). This design is one of the great successes of C++.

It also changes how you think. Instead of *"I have a vector, so I need vector search code"*, you think *"I have a range of elements, and I want to find something in it."*

## 2. What is an iterator?

An iterator is an object that **points at one element** of a sequence and knows how to **move to the next** one. If you've met pointers, an iterator is a generalized pointer: it uses the same operators, but works for every kind of container.

| Operation | Meaning |
|---|---|
| `*it` | the element the iterator points at |
| `it->member` | a member of that element |
| `++it` | move to the next element |
| `it == other`, `it != other` | do they point at the same position? |

```cpp
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> values{10, 20, 30, 40};

    std::vector<int>::iterator it = values.begin();   // points at the first element
    std::cout << *it << '\n';   // 10

    ++it;                       // move one step forward
    std::cout << *it << '\n';   // 20

    *it = 25;                   // change the element through the iterator
    std::cout << values[1] << '\n';   // 25
}
```

The full type name `std::vector<int>::iterator` is a mouthful, so in practice you'll almost always write `auto it = values.begin();`.

### The classic iterator loop

```cpp
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> values{1, 2, 3, 4, 5};

    for (auto it = values.begin(); it != values.end(); ++it)
        std::cout << *it << ' ';
    std::cout << '\n';
}
```

Start at `begin()`, keep going while you haven't reached `end()`, step with `++it`, read with `*it`. Every container supports exactly this loop.

> 💡 The range-based `for (int v : values)` loop you already know is just a shorter way to write this same iterator loop. The compiler turns it into `begin()`, `end()`, `!=`, `++` and `*` behind the scenes.

### Read-only iterators

If you only want to read, ask for a **const iterator** with `cbegin()` and `cend()`. The compiler then stops you from changing elements by accident:

```cpp
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> values{10, 20, 30};

    for (auto it = values.cbegin(); it != values.cend(); ++it)
    {
        std::cout << *it << ' ';
        // *it = 0;   // error: read-only through a const iterator
    }
    std::cout << '\n';
}
```

## 3. begin() and end(): the half-open range

This is the most important detail in this whole post:

- **`begin()`** points at the **first** element.
- **`end()`** points **one position past the last** element. It's not an element at all; it's a "you've gone too far" marker.

```text
 values:   [ 100 | 200 | 300 ]   (nothing here)
             ^                      ^
          begin()                 end()
```

Programmers write this as **`[first, last)`**: the square bracket means "includes first", the round bracket means "stops *before* last". It's called a **half-open range**.

### Why "one past the end"?

It seems strange at first, but it makes everything simpler:

- **Empty ranges are natural.** If a container is empty, `begin() == end()`, and a loop like `for (it = begin; it != end; ++it)` simply runs zero times. No special case needed.
- **The length is easy.** For a vector, `end() - begin()` is exactly the number of elements.
- **"Not found" has an obvious answer.** Algorithms that search return `end()` when they find nothing.
- **Ranges join neatly.** `[a, b)` followed by `[b, c)` covers `[a, c)` with no gap and no overlap.

### The golden rule: never dereference end()

Because `end()` doesn't point at an element, `*values.end()` is **undefined behavior**. It might print garbage, crash, or seem to work and break later. `end()` is only for **comparing**.

```cpp
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> values{100, 200, 300};

    auto last_element = values.end() - 1;   // step back one: the real last element
    std::cout << *last_element << '\n';     // 300

    // std::cout << *values.end();          // NEVER: there's no element there
}
```

(For the last element, `values.back()` is even simpler. And on an empty vector, both `end() - 1` and `back()` are invalid, so check `empty()` first.)

### std::begin and std::end: works on plain arrays too

Besides the member functions, there are free functions `std::begin(x)` and `std::end(x)` (from `<iterator>`). Their advantage: they also work on **built-in C arrays**, which have no member functions at all.

```cpp
#include <array>
#include <iostream>
#include <iterator>

int main()
{
    int raw[]{5, 10, 15, 20};                  // a plain C array
    std::array<int, 4> modern{1, 2, 3, 4};     // a std::array

    for (auto it = std::begin(raw); it != std::end(raw); ++it)
        std::cout << *it << ' ';
    std::cout << '\n';

    for (auto it = std::cbegin(modern); it != std::cend(modern); ++it)
        std::cout << *it << ' ';
    std::cout << '\n';
}
```

That's useful when writing generic code: `std::begin(x)` works whatever `x` is.

## 4. Not all iterators are equal

Different containers store data differently, so their iterators can do different things. A `vector` keeps elements side by side, so its iterator can jump anywhere instantly. A `list` keeps elements in linked nodes, so its iterator can only step one node at a time.

The standard groups iterators into **categories**, from weakest to strongest:

| Category | Can do | Example |
|---|---|---|
| **Input** | read, move forward once (single pass) | reading from `std::cin` |
| **Forward** | read/write, move forward, pass over the data again | `std::forward_list`, `unordered_map` |
| **Bidirectional** | ...and move backward (`--it`) | `std::list`, `std::map`, `std::set` |
| **Random access** | ...and jump anywhere (`it + 5`, `it[3]`, `it2 - it1`) | `std::deque` |
| **Contiguous** (C++20) | ...and elements are side by side in memory | `std::vector`, `std::array`, `std::string` |

Each algorithm asks for a minimum category:

- `std::find` only needs to walk forward, so it works with **almost everything**.
- `std::sort` needs to jump around, so it needs **random access**. It works on `vector`, `deque` and `array`, but **not on `list`**.

```cpp
#include <algorithm>
#include <iostream>
#include <list>

int main()
{
    std::list<int> values{5, 2, 8, 1};

    // std::sort(values.begin(), values.end());   // compile error: list iterators can't jump
    values.sort();                                 // list has its own member function instead

    for (int v : values)
        std::cout << v << ' ';   // 1 2 5 8
    std::cout << '\n';
}
```

When an algorithm refuses to compile with some container, the iterator category is usually why. Containers that can't support a general algorithm well often provide a member function instead (`list::sort`, `map::find`, `set::contains`).

> 💡 Associative containers like `std::map` and `std::set` also have their own `find()`. Prefer it over `std::find`: the member uses the tree (O(log n)), while `std::find` would walk every element (O(n)).

## 5. Iterator invalidation: when your finger points at nothing

An iterator is only valid as long as the element it points at stays where it is. Some container operations **move or destroy elements**, and then old iterators become **invalid**. Using an invalid iterator is undefined behavior.

The classic trap is a `vector` that grows:

```cpp
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> values{1, 2, 3};
    auto it = values.begin();

    values.push_back(4);   // may need more room: allocate new memory, move everything

    // std::cout << *it;   // DANGER: 'it' may point at the old, freed memory

    it = values.begin();   // fix: get a fresh iterator after modifying
    std::cout << *it << '\n';
}
```

Remember from the containers article: when a vector runs out of capacity, it allocates a bigger block and moves its elements there. Every iterator, pointer and reference into the old block now points at freed memory.

A rough guide:

| Container | What invalidates iterators |
|---|---|
| `vector` | growing past capacity (all); inserting/erasing (everything after that position) |
| `deque` | inserting anywhere (all); erasing in the middle (all) |
| `list`, `map`, `set` | only erasing *that* element; everything else stays valid |
| `unordered_map`/`set` | rehashing when it grows (all iterators, but not references) |

**Safe habits:** don't keep iterators around while you add or remove elements, and when you erase inside a loop, use the iterator that `erase` returns (`it = c.erase(it);`).

## 6. The essential algorithms

Algorithms live in `<algorithm>` (a few numeric ones, like `accumulate`, live in `<numeric>`). Almost all of them have the same shape:

```text
algorithm_name(first, last, ...extra arguments...);
```

They work on the half-open range `[first, last)`. Here are the six every beginner should know.

### sort: put elements in order

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> values{5, 2, 8, 1, 4};

    std::sort(values.begin(), values.end());   // ascending: 1 2 4 5 8
    for (int v : values)
        std::cout << v << ' ';
    std::cout << '\n';

    // Custom order: give a lambda that says "should a come before b?"
    std::sort(values.begin(), values.end(), [](int a, int b) { return a > b; });
    for (int v : values)
        std::cout << v << ' ';   // 8 5 4 2 1
    std::cout << '\n';
}
```

The comparison function (the lambda) answers one question: *"should `a` come before `b`?"* It must behave like `<` (strictly "less than"). Using `<=` or `>=` breaks `sort` in subtle ways.

`std::sort` is fast (O(n log n)) but doesn't keep equal elements in their original order. If that matters, for example sorting by age while keeping people with the same age in name order, use `std::stable_sort`.

### find: where is this value?

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> values{10, 20, 30, 40, 50};

    auto it = std::find(values.begin(), values.end(), 30);

    if (it != values.end())   // ALWAYS check against end() first
    {
        std::cout << "found " << *it
                  << " at position " << (it - values.begin()) << '\n';   // position 2
    }
    else
    {
        std::cout << "not found\n";
    }
}
```

`find` returns an iterator to the **first match**, or `end()` if there isn't one. Its sibling **`find_if`** takes a condition instead of a value:

```cpp
auto first_big = std::find_if(values.begin(), values.end(), [](int v) { return v > 25; });
```

### count: how many?

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> values{1, 2, 2, 3, 2, 4};

    auto twos = std::count(values.begin(), values.end(), 2);
    auto evens = std::count_if(values.begin(), values.end(), [](int v) { return v % 2 == 0; });

    std::cout << "2s: " << twos << ", evens: " << evens << '\n';   // 2s: 3, evens: 4
}
```

The `_if` pattern appears all over the library: `find` / `find_if`, `count` / `count_if`, `remove` / `remove_if`, `copy` / `copy_if`. The plain version compares against a value; the `_if` version asks a function (a **predicate**, something that returns `true` or `false`).

### transform: change every element

`transform` calls a function on each element and writes the results to an output position:

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> values{1, 2, 3, 4};

    // Into a separate vector (which must already have room!)
    std::vector<int> doubled(values.size());
    std::transform(values.begin(), values.end(), doubled.begin(),
                   [](int x) { return x * 2; });

    // Or "in place": write back over the same elements
    std::transform(values.begin(), values.end(), values.begin(),
                   [](int x) { return x * x; });

    for (int v : doubled) std::cout << v << ' ';   // 2 4 6 8
    std::cout << '\n';
    for (int v : values) std::cout << v << ' ';    // 1 4 9 16
    std::cout << '\n';
}
```

### copy: copy a range somewhere else

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> source{10, 20, 30, 40};
    std::vector<int> destination(source.size());   // room for 4 elements

    std::copy(source.begin(), source.end(), destination.begin());

    for (int v : destination)
        std::cout << v << ' ';   // 10 20 30 40
    std::cout << '\n';
}
```

### Output iterators that grow: std::back_inserter

Did you notice that `transform` and `copy` needed the destination to **already have enough elements**? Algorithms never resize containers; they just write through an iterator. Writing past the end of a too-small vector is undefined behavior.

The fix is **`std::back_inserter`** (from `<iterator>`). It creates a special output iterator: every time the algorithm "writes" to it, it calls `push_back` instead. The destination can start empty and grows as needed.

```cpp
#include <algorithm>
#include <iostream>
#include <iterator>
#include <vector>

int main()
{
    std::vector<int> source{1, 2, 3, 4, 5, 6};

    std::vector<int> all;
    std::copy(source.begin(), source.end(), std::back_inserter(all));

    std::vector<int> evens;   // copy_if: copy only the elements that match
    std::copy_if(source.begin(), source.end(), std::back_inserter(evens),
                 [](int v) { return v % 2 == 0; });

    std::cout << all.size() << " copied, " << evens.size() << " evens\n";   // 6 copied, 3 evens
}
```

> 💡 There's also an output iterator that prints: `std::ostream_iterator<int>(std::cout, " ")`. Copying into it writes each element to the console, followed by a space. You'll see it in section 8.

## 7. remove_if and the erase-remove idiom

This is the algorithm that confuses almost every beginner, so it gets its own section.

You'd expect `std::remove_if` to remove elements. **It doesn't.** It can't: algorithms only see iterators, and an iterator has no way to make its container smaller. Instead, `remove_if`:

1. moves all the elements you want to **keep** to the front, in order,
2. returns an iterator to the **new logical end**,
3. leaves whatever is after that point in an unspecified (but valid) state.

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> values{1, 2, 3, 4, 5, 6};

    auto new_end = std::remove_if(values.begin(), values.end(),
                                  [](int x) { return x % 2 == 0; });

    std::cout << "kept: ";
    for (auto it = values.begin(); it != new_end; ++it)
        std::cout << *it << ' ';                         // 1 3 5
    std::cout << "\nsize is still: " << values.size() << '\n';   // 6!
}
```

```text
 before:   [ 1 | 2 | 3 | 4 | 5 | 6 ]
 after:    [ 1 | 3 | 5 | ? | ? | ? ]
                         ^
                      new_end      (the vector's size hasn't changed)
```

To really shrink the container, you call the container's own `erase` on the leftover part, from `new_end` to `end()`. Doing both in one statement is the famous **erase-remove idiom**:

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> values{1, 2, 3, 4, 5, 6};

    values.erase(
        std::remove_if(values.begin(), values.end(), [](int x) { return x % 2 == 0; }),
        values.end());

    for (int v : values)
        std::cout << v << ' ';   // 1 3 5
    std::cout << "\nsize: " << values.size() << '\n';   // 3
}
```

Read it inside out: `remove_if` packs the keepers at the front and says where they end; `erase` cuts off everything after that.

### The C++20 shortcut: std::erase_if

Because the idiom is so common (and so easy to get wrong, for example by forgetting the second `values.end()`), C++20 added a one-liner that does both steps for every standard container:

```cpp
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> values{1, 2, 3, 4, 5, 6};

    auto removed = std::erase_if(values, [](int x) { return x < 4; });   // C++20

    std::cout << removed << " removed, left: ";
    for (int v : values)
        std::cout << v << ' ';   // 4 5 6
    std::cout << '\n';
}
```

If your compiler supports C++20, prefer `std::erase_if`. But you'll still see erase-remove in lots of existing code, so it's worth understanding.

## 8. Putting it together

Here's a small "data pipeline" that sorts, filters, transforms and prints, without a single hand-written loop:

```cpp
#include <algorithm>
#include <iostream>
#include <iterator>
#include <vector>

int main()
{
    std::vector<int> data{9, 3, 7, 1, 8, 2, 6, 4, 5};

    // 1. sort
    std::sort(data.begin(), data.end());

    // 2. remove the even values
    data.erase(std::remove_if(data.begin(), data.end(), [](int x) { return x % 2 == 0; }),
               data.end());

    // 3. square what's left
    std::vector<int> squared;
    std::transform(data.begin(), data.end(), std::back_inserter(squared),
                   [](int x) { return x * x; });

    // 4. print, using an output iterator that writes to std::cout
    std::cout << "result: ";
    std::copy(squared.begin(), squared.end(), std::ostream_iterator<int>(std::cout, " "));
    std::cout << '\n';   // result: 1 9 25 49 81
}
```

Each step is one named operation. The program reads almost like a description of the task: *sort, remove evens, square, print*.

### Writing your own range-based functions

Once you think in iterator pairs, you can write functions that work with **any** container, just like the standard algorithms do:

```cpp
#include <algorithm>
#include <deque>
#include <iostream>
#include <vector>

template <typename Iterator>
void print_sorted(Iterator first, Iterator last)
{
    std::sort(first, last);
    for (auto it = first; it != last; ++it)
        std::cout << *it << ' ';
    std::cout << '\n';
}

int main()
{
    std::vector<int> v{3, 1, 2};
    std::deque<double> d{2.5, 0.5, 1.5};
    int raw[]{9, 7, 8};

    print_sorted(v.begin(), v.end());              // 1 2 3
    print_sorted(d.begin(), d.end());              // 0.5 1.5 2.5
    print_sorted(std::begin(raw), std::end(raw));  // 7 8 9
}
```

One function, three different containers. That's the power of separating data from operations.

## 9. A first look at C++20 ranges

Writing `values.begin(), values.end()` over and over gets tiring, and it's easy to accidentally mix iterators from two different containers. C++20 added **ranges**: versions of the algorithms in the `std::ranges` namespace that accept the whole container directly.

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> values{5, 2, 8, 1, 4};

    std::ranges::sort(values);                          // no begin/end needed
    auto it = std::ranges::find(values, 8);
    auto n  = std::ranges::count_if(values, [](int v) { return v > 3; });

    std::cout << (it != values.end()) << ' ' << n << '\n';   // 1 3
}
```

Ranges also bring **views**, which let you chain steps with `|` like a pipeline, without creating temporary vectors:

```cpp
#include <iostream>
#include <ranges>
#include <vector>

int main()
{
    std::vector<int> data{9, 3, 7, 1, 8, 2, 6, 4, 5};

    auto odd_squares = data
                     | std::views::filter([](int x) { return x % 2 != 0; })
                     | std::views::transform([](int x) { return x * x; });

    for (int v : odd_squares)
        std::cout << v << ' ';   // 81 9 49 1 25
    std::cout << '\n';
}
```

Everything in this post still applies: ranges are built on the same iterators and the same algorithms, just with a friendlier surface. Learn the classic forms first, because you'll meet them everywhere, then enjoy the shortcuts.

## 10. Algorithm or loop?

Algorithms aren't about writing fewer lines. They're about **making intent visible**. A loop must be read carefully to understand what it does; an algorithm's name tells you immediately.

**Prefer an algorithm when:**

- a standard algorithm matches the task (search, count, sort, copy, transform, filter, min/max, sum...)
- the algorithm version is clearer than the loop
- you'd otherwise be re-writing something that's already well tested

**Write a plain loop when:**

- the logic is genuinely custom and doesn't match any algorithm
- you'd have to twist an algorithm into something unreadable to make it fit
- several steps depend on each other and are clearer written out

A good habit: whenever you're about to write a loop, ask *"is there an algorithm called something like what I'm doing?"* A few worth knowing beyond the six above: `std::any_of`, `std::all_of`, `std::none_of`, `std::min_element`, `std::max_element`, `std::accumulate` (in `<numeric>`), `std::reverse`, `std::unique`, `std::fill`, `std::binary_search`.

## 11. Common mistakes

| Mistake | Why it hurts | Do this instead |
|---|---|---|
| Dereferencing `end()` | It's not an element: undefined behavior | Only compare with `end()` |
| Using `find`'s result without checking | If not found, you're dereferencing `end()` | `if (it != c.end())` first |
| `remove_if` without `erase` | Nothing is actually removed; size is unchanged | Erase-remove idiom or `std::erase_if` (C++20) |
| Forgetting the second `c.end()` in erase-remove | Only one element is erased | `c.erase(std::remove_if(...), c.end());` |
| `copy`/`transform` into an empty vector | Writes past the end: undefined behavior | `std::back_inserter(dest)` or size the destination first |
| Using an iterator after the container changed | It may be invalid (especially after a vector grows) | Get fresh iterators after modifying; use `it = c.erase(it)` |
| `std::sort` on a `std::list` | Doesn't compile: needs random-access iterators | `list.sort()` |
| `std::find` on a `map` or `set` | Linear search, ignoring the fast tree | The member `m.find(key)` |
| Comparator using `<=` | Breaks `sort`'s rules; can crash | Strict "less than" (`<` or `>`) |
| Mixing iterators from two containers | `std::sort(a.begin(), b.end())` is undefined behavior | Same container for both ends, or `std::ranges` |

## 12. Cheat sheet

- **Iterator** = a generalized pointer: `*it` reads, `++it` moves, `==`/`!=` compares.
- **`begin()`** = first element. **`end()`** = one *past* the last. Range is **`[begin, end)`**. Never `*end()`.
- `cbegin()`/`cend()` for read-only. `std::begin(x)`/`std::end(x)` also work on C arrays.
- **Categories:** input → forward → bidirectional → random access → contiguous. `sort` needs random access.
- **Invalidation:** growing a vector can invalidate all its iterators. Refresh them after modifying.
- **The essential six:** `sort`, `find`, `count`, `transform`, `copy`, `remove_if`. Plus their `_if` versions.
- **Search results** must be checked against `end()`.
- **Output** into a growing container with `std::back_inserter`.
- **To really remove:** `c.erase(std::remove_if(c.begin(), c.end(), pred), c.end());` or `std::erase_if(c, pred)` (C++20).
- **C++20 ranges:** `std::ranges::sort(v)`, and pipelines with `| std::views::filter(...) | std::views::transform(...)`.

## Conclusion

Iterators and algorithms are where C++'s design really shows its elegance. By agreeing on one small idea (a pair of iterators describing a range), the standard library lets every algorithm work with every container, including containers that haven't been written yet.

For you as a learner, the payoff is practical. Every time you replace a hand-written loop with `std::find`, `std::count_if` or `std::transform`, your code gets shorter, more obviously correct, and easier for the next person to understand. That shift, from describing *how* to describing *what*, is one of the clearest signs of modern C++ style.

**Try it yourself:** open a program you've written and look for loops. For each one, ask "what is this loop *doing*?" If the answer is a single word (find, count, copy, sum, remove), there's almost certainly an algorithm with that name. Replace three loops and compare how the code reads.

---

*If you found this useful, share it with someone who's still writing counting loops by hand. Previously in this series: [C++ Standard Containers](/blog/containers-cpp) and [C++ Lambdas](/blog/lambdas-cpp), which you'll use constantly with algorithms.*

### Further reading

- [Algorithms library on cppreference](https://en.cppreference.com/w/cpp/algorithm)
- [Iterator library on cppreference](https://en.cppreference.com/w/cpp/iterator)
- [Ranges library (C++20) on cppreference](https://en.cppreference.com/w/cpp/ranges)
- [Iterator invalidation rules on cppreference (container table)](https://en.cppreference.com/w/cpp/container#Iterator_invalidation)
- [105 STL Algorithms in Less Than an Hour (Jonathan Boccara, talk)](https://www.youtube.com/watch?v=2olsGf6JIkU)
