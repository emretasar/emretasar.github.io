---
title: "C++ Standard Containers for Beginners: array, vector, deque, list, map, set and How to Choose"
description: "A plain-language guide to the C++ standard containers: what array, vector, deque, list, forward_list, map, set, their unordered and multi versions are, what all containers have in common, how they store data, what their operations cost, and a simple decision guide for picking the right one, with compilable examples."
publishedAt: 2026-08-23
draft: false
tags: [cpp, modern-cpp, containers, stl, data-structures]
---

# C++ Standard Containers for Beginners: array, vector, deque, list, map, set and How to Choose

> **TL;DR:** A container is a ready-made, well-tested object that stores and organizes a collection of other objects, and owns them. Start with **`std::vector`** for any list of things (or **`std::array`** if the size never changes). Need lookup by key? Use **`std::unordered_map`** (fast, no order) or **`std::map`** (sorted). Need "no duplicates"? Use **`std::unordered_set`** or **`std::set`**. Need repeated keys? Use the **`multi`** versions. Reach for `std::deque` when you add at both ends, and for `std::list` / `std::forward_list` only in rare cases. The right container is the one whose rules match your problem, and in practice that's `vector` far more often than you'd think.

When you start programming, the first way to store many values is usually a plain array:

```cpp
int scores[100];   // room for exactly 100 scores
int count = 0;     // and you must track how many are really used
```

Then the questions pile up. What if there are 101 scores? Who remembers to update `count`? How do you insert a value in the middle? How do you find a value quickly? Soon you're writing your own resizing logic, your own search, your own linked list, and debugging all of them.

C++ already solved this for you. The **standard containers** are ready-made data structures, used and tested by millions of programmers, that manage their own memory and their own rules. Your job is no longer to *build* a data structure. It's to **choose** the right one.

This post first looks at what all containers have in common, then walks through the containers you'll use most, explains how each one stores its data (because that's what decides its strengths), and ends with a simple guide for picking between them.

## Contents

- [C++ Standard Containers for Beginners: array, vector, deque, list, map, set and How to Choose](#c-standard-containers-for-beginners-array-vector-deque-list-map-set-and-how-to-choose)
  - [Contents](#contents)
  - [1. What a container really gives you](#1-what-a-container-really-gives-you)
  - [2. What all containers have in common](#2-what-all-containers-have-in-common)
    - [They are templates](#they-are-templates)
    - [They describe themselves with member types](#they-describe-themselves-with-member-types)
    - [They own their elements](#they-own-their-elements)
    - [They behave like normal values](#they-behave-like-normal-values)
    - [They share a family of member functions](#they-share-a-family-of-member-functions)
  - [3. A quick word on cost (Big-O, the friendly version)](#3-a-quick-word-on-cost-big-o-the-friendly-version)
  - [4. std::array: a fixed-size array](#4-stdarray-a-fixed-size-array)
  - [5. std::vector: your default choice](#5-stdvector-your-default-choice)
    - [Why vector is usually the best choice](#why-vector-is-usually-the-best-choice)
    - [Size vs. capacity](#size-vs-capacity)
    - [Where vector is weaker](#where-vector-is-weaker)
    - [A practical example](#a-practical-example)
  - [6. std::deque: fast at both ends](#6-stddeque-fast-at-both-ends)
    - [A classic use: a "last N values" window](#a-classic-use-a-last-n-values-window)
  - [7. std::list: the linked list](#7-stdlist-the-linked-list)
    - [Erasing while iterating](#erasing-while-iterating)
    - [Why lists are rarer than you'd expect](#why-lists-are-rarer-than-youd-expect)
  - [8. std::forward\_list: the lightweight linked list](#8-stdforward_list-the-lightweight-linked-list)
  - [9. Associative containers: looking things up by key](#9-associative-containers-looking-things-up-by-key)
    - [Ordered vs. unordered](#ordered-vs-unordered)
  - [10. std::map: sorted key-value pairs](#10-stdmap-sorted-key-value-pairs)
    - [Finding things safely](#finding-things-safely)
    - [The `[]` trap: `operator[]` vs. `at()`](#the--trap-operator-vs-at)
    - [Where `[]` is perfect: counting](#where--is-perfect-counting)
  - [11. std::unordered\_map: fast key-value lookup](#11-stdunordered_map-fast-key-value-lookup)
    - [map or unordered\_map?](#map-or-unordered_map)
  - [12. std::set and std::unordered\_set: unique values](#12-stdset-and-stdunordered_set-unique-values)
    - [std::set: unique and sorted](#stdset-unique-and-sorted)
    - [std::unordered\_set: unique and fast](#stdunordered_set-unique-and-fast)
    - [Searching a vector vs. asking a set](#searching-a-vector-vs-asking-a-set)
  - [13. The multi containers: when keys can repeat](#13-the-multi-containers-when-keys-can-repeat)
  - [14. How to choose](#14-how-to-choose)
    - [Costs at a glance](#costs-at-a-glance)
  - [15. Common mistakes](#15-common-mistakes)
  - [16. Cheat sheet](#16-cheat-sheet)
  - [Conclusion](#conclusion)
    - [Further reading](#further-reading)

## 1. What a container really gives you

A container is simply an object whose main job is to **store and organize a collection of other objects**. But it's more than "a place to put values". Each one comes with a set of rules:

- **How elements are arranged** in memory (side by side, in linked nodes, in a tree, in buckets).
- **How you reach them** (by position, by key, or only by walking through).
- **What adding and removing costs**, and where it's cheap.
- **Whether order or uniqueness is guaranteed.**

The standard containers come in two big groups, and the second one splits in two again:

- **Sequence containers** are organized by **position**: first element, second element, and so on.
- **Associative containers** are organized by **key**: you find an element by what it *is* (a name, an ID), not where it is.

| Family | Containers | Idea |
|---|---|---|
| **Sequence** | `array`, `vector`, `deque`, `list`, `forward_list` | Elements in the order *you* put them |
| **Ordered associative** | `set`, `map`, `multiset`, `multimap` | Elements kept **sorted** by key, in a tree |
| **Unordered associative** | `unordered_set`, `unordered_map`, `unordered_multiset`, `unordered_multimap` | Elements spread over **hash buckets**, no order |

![STL container categories](https://emretasar.github.io/images/blog/StlContainers.png)

And here's why they're worth learning:

**They say what you mean.** `std::vector<int>` says "a growing list of numbers". `std::map<std::string, int>` says "look up a number by name, keep the names sorted". `std::unordered_set<std::string>` says "a collection of unique names". The container type becomes documentation.

**They remove whole classes of bugs.** No manual `new`/`delete`, no off-by-one resizing, no broken pointers in a hand-written list, no `count` variable that drifts out of sync. (Containers are RAII types: they free their memory automatically.)

**They work with the algorithms.** Every container plugs into the standard algorithms:

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> values{5, 1, 4, 2, 3};

    std::sort(values.begin(), values.end());   // one line, no sorting code to write

    for (int value : values)
        std::cout << value << ' ';   // 1 2 3 4 5
    std::cout << '\n';
}
```

Containers, **iterators** and **algorithms** are designed as a team: containers *store* the data, iterators *walk through* it, and algorithms *work on* it through the iterators. Every container gives you a range `[begin(), end())`, and an algorithm like `std::sort` or `std::find` only needs that range. That's why you never have to rewrite `find` for each container. (The [Iterators and Algorithms](/blog/iterator-algorithms-cpp) article covers this in depth.)

## 2. What all containers have in common

Different containers store data very differently, but they share a lot of design. Once you know one, the others feel familiar.

### They are templates

Every container is a **class template**: you choose the element type in angle brackets. `std::vector<int>`, `std::list<std::string>` and `std::set<double>` all come from templates (see the [Templates](/blog/templates-cpp) article).

### They describe themselves with member types

Each container defines a few names for the types it uses. You'll see them in documentation and in generic code:

| Member type | Meaning | For `std::vector<int>` |
|---|---|---|
| `value_type` | the element type | `int` |
| `size_type` | the type used for sizes and counts | usually `std::size_t` |
| `iterator` | an iterator that can change elements | `std::vector<int>::iterator` |
| `const_iterator` | a read-only iterator | `std::vector<int>::const_iterator` |

```cpp
#include <type_traits>
#include <vector>

static_assert(std::is_same_v<std::vector<int>::value_type, int>);

int main()
{
    std::vector<int> numbers{1, 2, 3};
    std::vector<int>::size_type count = numbers.size();   // usually just written as auto
    return count == 3 ? 0 : 1;
}
```

### They own their elements

This one is important: **a container owns its elements**. When you add a value, the container stores its **own copy** (or a moved-in object). Changing the original variable later doesn't affect what's inside the container:

```cpp
#include <iostream>
#include <string>
#include <utility>
#include <vector>

int main()
{
    std::vector<std::string> names;

    std::string name = "Ada";
    names.push_back(name);              // stores a COPY of name
    name = "Changed";                   // the copy inside the vector is not affected

    std::cout << names[0] << '\n';      // Ada

    std::string big = "a long string we no longer need";
    names.push_back(std::move(big));    // MOVES it in: no copy of the characters
    std::cout << names[1] << '\n';      // a long string we no longer need
}
```

And when the container is destroyed, it destroys all its elements. No manual cleanup needed: containers are RAII types.

### They behave like normal values

You can do with a container almost everything you can do with an `int`: create it, **copy** it (a deep copy of all elements), **move** it (cheap: the memory is handed over), **assign** it, **swap** two of them, **compare** them with `==` and `<`, and destroy it.

```cpp
#include <iostream>
#include <utility>
#include <vector>

int main()
{
    std::vector<int> a{1, 2, 3};
    std::vector<int> b = a;               // copy: b has its own 1, 2, 3
    b.push_back(4);

    std::cout << std::boolalpha << (a == b) << '\n';   // false: compares element by element

    std::vector<int> c = std::move(b);    // move: c takes b's memory, no element is copied
    a.swap(c);                            // swap contents: very cheap, just pointers change

    std::cout << a.size() << ' ' << c.size() << '\n';   // 4 3
}
```

### They share a family of member functions

Most containers offer the same basic functions, with the same names and meaning:

| Function | Meaning |
|---|---|
| `begin()`, `end()` | iterators to the first element and one past the last |
| `size()` | number of elements |
| `empty()` | is it empty? (clearer than `size() == 0`) |
| `clear()` | remove all elements |
| `insert(...)`, `erase(...)` | add / remove elements (on most containers) |

Because every container has `begin()` and `end()`, the range-based `for` loop works with all of them:

```cpp
#include <iostream>
#include <list>
#include <set>
#include <vector>

int main()
{
    std::vector<int> v{3, 1, 2};
    std::list<int> l{3, 1, 2};
    std::set<int> s{3, 1, 2};

    for (int x : v) std::cout << x << ' ';   // 3 1 2
    for (int x : l) std::cout << x << ' ';   // 3 1 2
    for (int x : s) std::cout << x << ' ';   // 1 2 3 (a set keeps itself sorted)
    std::cout << '\n';
}
```

But be careful: this shared interface is **a design convention, not an identical API**. Each container only offers what it can do efficiently:

- `vector` has `numbers[3]`; `list` doesn't (it can't jump to a position quickly).
- `forward_list` doesn't even have `size()`.
- `std::array` has a fixed size, so it has no `push_back`, `insert` or `clear`.

When a function is missing, it's usually a hint that the operation would be slow for that container.

## 3. A quick word on cost (Big-O, the friendly version)

To compare containers you need a rough sense of **how an operation's cost grows when the container gets bigger**. Programmers write this with "Big-O" notation. You don't need the math, just the intuition:

| Name | Written | What it means | Feels like |
|---|---|---|---|
| **Constant** | O(1) | Same cost no matter how many elements | Opening a book at a page number you know |
| **Logarithmic** | O(log n) | Grows *very* slowly: doubling the data adds just one step | Finding a word in a dictionary by halving |
| **Linear** | O(n) | Twice the data, twice the work | Reading every page to find a word |

To give a feeling for the difference: with one million elements, a linear search may look at a million elements, a logarithmic search at about 20, and a constant-time lookup at roughly one.

Hash containers (`unordered_map`, `unordered_set`) are described as **average constant time**: usually one step, but it depends on how well the keys are spread out.

> ⚠️ Big-O is important, but it's not the whole story. Real speed also depends on how the data sits in memory. We'll see in a moment why this makes `std::vector` faster than "it should be" in many situations.

## 4. std::array: a fixed-size array

`std::array<T, N>` is a plain C array dressed up as a proper container. Its elements sit side by side in memory, and its **size `N` is part of the type, fixed at compile time**. It can never grow or shrink while the program runs.

```cpp
#include <algorithm>
#include <array>
#include <iostream>

int main()
{
    std::array<int, 5> scores{90, 85, 88, 92, 79};   // exactly 5 ints, no more, no less

    std::cout << "size: " << scores.size() << '\n';   // 5: an array knows its size
    std::cout << "first: " << scores[0] << ", last: " << scores.back() << '\n';

    std::sort(scores.begin(), scores.end());          // works with every algorithm
    for (int s : scores)
        std::cout << s << ' ';                        // 79 85 88 90 92
    std::cout << '\n';

    // scores.push_back(100);   // error: an array's size can't change
}
```

Why use it instead of a plain `int scores[5]`?

- **It knows its size**: `scores.size()`, no separate constant to keep in sync.
- **It has the container interface**: `begin()`, `end()`, `front()`, `back()`, `at()`, so it works with algorithms and range-for like any other container.
- **It behaves like a value**: you can copy, assign and compare whole arrays, and pass them to functions without them "decaying" into a pointer.
- **No heap allocation**: the elements live right inside the object (on the stack for a local variable), so it costs exactly as much as a C array.

**Use `std::array` when** the number of elements is fixed and known at compile time: the 12 months, the 3 coordinates of a point, a small lookup table. If the size can change, use `std::vector`.

## 5. std::vector: your default choice

`std::vector` is a **resizable array**. Its elements sit **side by side in one block of memory** (this is called *contiguous* storage), just like a plain array, but it grows automatically when you add more.

```cpp
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> values{10, 20, 30};

    values.push_back(40);   // add at the end
    values.push_back(50);

    std::cout << "size: " << values.size() << '\n';     // 5
    std::cout << "first: " << values.front() << '\n';   // 10
    std::cout << "last: " << values.back() << '\n';     // 50
    std::cout << "third: " << values[2] << '\n';        // 30, instant access by position

    values.pop_back();      // remove the last one

    for (int value : values)
        std::cout << value << ' ';   // 10 20 30 40
    std::cout << '\n';
}
```

### Why vector is usually the best choice

- **Instant access by position.** `values[i]` jumps straight to element `i`. Constant time.
- **Adding at the end is cheap** (on average). That's the most common operation of all.
- **It's cache-friendly.** This one needs a little explanation.

Your CPU doesn't read memory one value at a time. It pulls in a whole chunk (a *cache line*) at once, and keeps recently used chunks in a very fast memory called the **cache**. When elements sit side by side, reading one element brings its neighbors along for free. Walking through a vector is like reading a book page after page. Walking through scattered memory is like having to fetch every page from a different shelf in the library.

That's why, in real programs, a vector often beats containers that look better on paper.

### Size vs. capacity

A vector usually reserves a bit more memory than it currently uses, so that the next few `push_back` calls don't need to allocate. Two numbers describe this:

- **`size()`**: how many elements are in it.
- **`capacity()`**: how many it can hold before it must grow.

When `size` reaches `capacity`, the vector allocates a bigger block (typically 1.5x or 2x), **moves or copies all elements** over, and frees the old block. (It moves them when the element type has a move constructor that can't throw, marked `noexcept`, and copies them otherwise. That's one reason the RAII article recommends marking move constructors `noexcept`.) That's why adding is cheap *on average*, even though some individual additions are expensive.

If you know roughly how many elements you'll add, call `reserve()` first and skip all the in-between growing:

```cpp
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> values;
    values.reserve(100);   // one allocation, room for 100

    std::cout << "size: " << values.size() << '\n';          // 0: nothing added yet
    std::cout << "capacity: " << values.capacity() << '\n';  // at least 100

    std::vector<int> data(5, 100);   // five elements, all 100
    data.resize(8, 200);             // grow to 8, the new ones are 200

    for (int x : data)
        std::cout << x << ' ';       // 100 100 100 100 100 200 200 200
    std::cout << '\n';
}
```

Don't mix up `reserve` and `resize`: `reserve` only prepares memory (size stays the same), while `resize` actually adds or removes elements.

### Where vector is weaker

Inserting or erasing **in the middle** (or at the front) is linear: every element after that position has to shift over by one. For small vectors this is still fast; for huge vectors with constant middle insertions, other containers may fit better.

### A practical example

```cpp
#include <iostream>
#include <numeric>
#include <vector>

int main()
{
    std::vector<int> scores{90, 85, 88, 92, 79};

    int total = std::accumulate(scores.begin(), scores.end(), 0);
    double average = static_cast<double>(total) / scores.size();

    std::cout << "average = " << average << '\n';   // 86.8
}
```

> 💡 `values[i]` doesn't check whether `i` is valid; a bad index is undefined behavior. `values.at(i)` checks and throws `std::out_of_range`. Use `at()` while learning or when an index comes from outside.

## 6. std::deque: fast at both ends

`std::deque` (pronounced "deck", short for **double-ended queue**) is like a vector that is also fast at the **front**. Instead of one big block, it stores elements in several fixed-size chunks, with a small index that keeps track of them. Adding at either end just fills (or adds) a chunk at that end, so nothing has to shift.

```cpp
#include <deque>
#include <iostream>
#include <string>

int main()
{
    std::deque<std::string> tasks;

    tasks.push_back("compile");
    tasks.push_back("link");
    tasks.push_front("configure");   // cheap at the front too

    std::cout << "front: " << tasks.front() << '\n';   // configure
    std::cout << "back: " << tasks.back() << '\n';     // link
    std::cout << "second: " << tasks[1] << '\n';       // compile: random access still works

    tasks.pop_front();
    tasks.pop_back();

    for (const auto& task : tasks)
        std::cout << task << '\n';   // compile
}
```

### A classic use: a "last N values" window

```cpp
#include <deque>
#include <iostream>

int main()
{
    std::deque<int> recent;   // keep only the 5 most recent values

    for (int i = 1; i <= 10; ++i)
    {
        recent.push_back(i);
        if (recent.size() > 5)
            recent.pop_front();   // drop the oldest
    }

    for (int value : recent)
        std::cout << value << ' ';   // 6 7 8 9 10
    std::cout << '\n';
}
```

With a vector, `erase(begin())` would shift every remaining element each time. With a deque, removing from the front is cheap.

**Use `deque` when** you add or remove at both ends and still want access by position. Note that its memory isn't one single block, so you can't pass it to a C function that expects a plain array, and it's slightly slower than a vector for everything else.

## 7. std::list: the linked list

`std::list` is a **doubly linked list**. Each element lives in its own little block of memory (a *node*), which also stores a pointer to the previous and next nodes. Elements are connected like a chain, not stored side by side.

```cpp
#include <iostream>
#include <iterator>
#include <list>

int main()
{
    std::list<int> values{1, 2, 4, 5};

    auto it = values.begin();
    std::advance(it, 2);   // walk two steps: it now points at 4
    values.insert(it, 3);  // insert before it: just re-link two pointers

    values.push_front(0);

    for (int value : values)
        std::cout << value << ' ';   // 0 1 2 3 4 5
    std::cout << '\n';
}
```

What a list is good at:

- **Inserting or erasing anywhere is constant time**, *once you're at the right position*: no other element moves.
- **Elements never move in memory**, so pointers and iterators to other elements stay valid while you insert and erase.

What it's bad at:

- **No random access.** There's no `values[3]`. To reach the fourth element you must walk from the start. That walk is linear.
- **Extra memory.** Every element carries two pointers, plus a separate allocation.
- **Cache-unfriendly.** Nodes are scattered around memory, so walking through a list is slow compared to a vector.

### Erasing while iterating

A common pattern with any container is "remove every element that matches". `erase` returns an iterator to the next element, which you must use to continue:

```cpp
#include <iostream>
#include <list>

int main()
{
    std::list<int> values{1, 2, 3, 4, 5, 6};

    for (auto it = values.begin(); it != values.end(); )
    {
        if (*it % 2 == 0)
            it = values.erase(it);   // erase returns the next valid position
        else
            ++it;
    }

    for (int value : values)
        std::cout << value << ' ';   // 1 3 5
    std::cout << '\n';
}
```

> 💡 Since C++20 there's a one-liner for this on every standard container: `std::erase_if(values, [](int v) { return v % 2 == 0; });`

### Why lists are rarer than you'd expect

Textbooks often say "use a linked list when you insert in the middle a lot". In practice, a vector frequently wins anyway: to insert in the middle of a list you first have to **find** the position, which means walking node by node through scattered memory. A vector shifting a few thousand neighboring values is often faster than that walk.

**Use `list` when** you truly need elements that never move, or you constantly insert and remove at positions you already hold an iterator to. Otherwise, start with `vector` and measure.

## 8. std::forward_list: the lightweight linked list

`std::forward_list` is a **singly linked list**: each node points only to the **next** node, not back to the previous one. You can only walk forward.

```cpp
#include <forward_list>
#include <iostream>

int main()
{
    std::forward_list<int> values{2, 3, 4};

    values.push_front(1);   // adding at the front is cheap
    // values.push_back(5); // doesn't exist: there's no quick way to reach the end

    auto it = values.begin();        // points at 1
    values.insert_after(it, 10);     // insert AFTER a position: 1 10 2 3 4

    values.remove_if([](int v) { return v % 2 == 0; });   // removes 10, 2, 4

    for (int v : values)
        std::cout << v << ' ';       // 1 3
    std::cout << '\n';

    // values.size();   // doesn't exist either!
}
```

Because each node stores only one pointer instead of two, a `forward_list` uses **less memory** than a `std::list`. The price is a few unusual limitations:

- **Forward only.** No `--it`, no `back()`, no `push_back()`.
- **No `size()`.** Keeping a count would cost extra memory and time, so it simply doesn't. (`std::distance(values.begin(), values.end())` counts by walking, which is O(n).)
- **"After" operations.** You can't insert *before* a node without knowing the node before it, so the functions are `insert_after` and `erase_after`.

**Use `forward_list` when** you specifically need a singly linked structure and every byte per element counts. In everyday code you'll rarely need it.

Here's how the five sequence containers store their elements:

![Sequential containers](https://emretasar.github.io/images/blog/StlSequentialContainers.png)

## 9. Associative containers: looking things up by key

Sequence containers answer *"what's at position 3?"*. **Associative containers** answer a different question: *"what belongs to this key?"* or *"is this value in here?"*. (In other languages they're often called dictionaries, maps or hash tables.)

The standard library has eight of them, built from three simple choices:

| Choice | Option A | Option B |
|---|---|---|
| What do I store? | just keys: **`set`** | key → value pairs: **`map`** |
| Can keys repeat? | unique keys | repeated keys allowed: **`multi`** |
| Kept in order? | sorted (a tree) | not sorted (a hash table): **`unordered_`** |

Combine the choices and you get the names: `set`, `map`, `multiset`, `multimap`, `unordered_set`, `unordered_map`, `unordered_multiset`, `unordered_multimap`.

A quick way to pick between `set` and `map`:

- **`set`**: *"Does this value exist?"* For example: is this username taken? Has this word been seen?
- **`map`**: *"Given this key, what value belongs to it?"* For example: user ID → user, word → count, filename → file information.

### Ordered vs. unordered

| | Ordered (`set`, `map`, `multiset`, `multimap`) | Unordered (`unordered_*`) |
|---|---|---|
| Built as | a balanced binary search tree (usually a red-black tree) | a hash table |
| Keys when you loop | **sorted** (insert 30, 10, 20 → you get 10, 20, 30) | no meaningful order |
| Find, insert, erase | O(log n) | O(1) on average |

Use the **ordered** version when sorted order matters (printing in order, "all keys between A and M"). Use the **unordered** version when order doesn't matter and you want the fastest average lookup.

The next sections look at the four you'll use most, then the `multi` versions.

## 10. std::map: sorted key-value pairs

`std::map<Key, Value>` stores **pairs**: a key, and the value that goes with it. Keys are **unique** and kept **sorted**. Think of a phone book: you look up a name (the key) to get the number (the value), and the names are in alphabetical order.

```cpp
#include <iostream>
#include <map>
#include <string>

int main()
{
    std::map<std::string, int> ages;

    ages["Sara"] = 19;
    ages["Ayman"] = 50;
    ages["Omar"] = 22;

    for (const auto& [name, age] : ages)   // always visited in sorted key order
        std::cout << name << " -> " << age << '\n';
}
```

Output:

```text
Ayman -> 50
Omar -> 22
Sara -> 19
```

Under the hood, a map is a **balanced binary search tree** (usually a *red-black tree*). Every lookup goes down the tree, halving the search space at each step, so finding, adding and removing are all **logarithmic**. And because it's a tree, walking through it always gives you the keys in sorted order.

### Finding things safely

```cpp
#include <iostream>
#include <map>
#include <string>

int main()
{
    std::map<std::string, int> inventory{
        {"keyboard", 12},
        {"mouse", 20},
        {"monitor", 5}};

    // find: returns end() if the key isn't there
    if (auto it = inventory.find("mouse"); it != inventory.end())
        std::cout << "mouse count = " << it->second << '\n';   // first = key, second = value

    // contains (C++20): just yes or no
    if (!inventory.contains("laptop"))
        inventory.insert({"laptop", 7});

    std::cout << "items: " << inventory.size() << '\n';   // 4
}
```

### The `[]` trap: `operator[]` vs. `at()`

This is the most common map surprise for beginners:

```cpp
#include <iostream>
#include <map>
#include <string>

int main()
{
    std::map<std::string, int> scores{{"Ali", 90}, {"Nora", 95}};

    std::cout << scores["Ali"] << '\n';     // 90
    std::cout << scores["Bob"] << '\n';     // 0 ... and "Bob" was just ADDED to the map!
    std::cout << scores.size() << '\n';     // 3

    try
    {
        std::cout << scores.at("Zoe") << '\n';   // at() never adds: it throws instead
    }
    catch (const std::out_of_range&)
    {
        std::cout << "Zoe is not in the map\n";
    }
}
```

| Operation | Key exists | Key missing |
|---|---|---|
| `m[key]` | returns the value | **inserts** a default value (like `0`), then returns it |
| `m.at(key)` | returns the value | throws `std::out_of_range` |
| `m.find(key)` | iterator to the pair | returns `m.end()` |
| `m.contains(key)` (C++20) | `true` | `false` |

So: use `[]` when you *want* to create missing entries, and `find`, `contains` or `at` when you only want to look.

### Where `[]` is perfect: counting

That "insert a zero if missing" behavior makes counting beautifully short:

```cpp
#include <iostream>
#include <map>
#include <string>
#include <vector>

int main()
{
    std::vector<std::string> words{"cpp", "rust", "cpp", "go", "cpp", "go"};
    std::map<std::string, int> counts;

    for (const auto& word : words)
        ++counts[word];   // missing words start at 0, then become 1

    for (const auto& [word, count] : counts)
        std::cout << word << " : " << count << '\n';
}
```

Output (sorted, because it's a `map`):

```text
cpp : 3
go : 2
rust : 1
```

## 11. std::unordered_map: fast key-value lookup

`std::unordered_map` does the same job as `map` (unique keys, each with a value) but stores them in a **hash table** instead of a tree.

Here's the idea. A **hash function** turns each key into a number. That number picks one of many **buckets** (think of a row of numbered drawers). To find a key, compute its hash, open that drawer, and look inside. No matter how many keys there are, you usually open just one drawer. That's why lookups are **average constant time**.

The price: the keys end up in whatever drawers their hashes pick, so **there's no meaningful order**.

```cpp
#include <iostream>
#include <string>
#include <unordered_map>

int main()
{
    std::unordered_map<std::string, int> ports{
        {"http", 80},
        {"https", 443},
        {"ssh", 22}};

    if (auto it = ports.find("https"); it != ports.end())
        std::cout << "https uses port " << it->second << '\n';

    ports["ftp"] = 21;   // same [] behavior as map

    for (const auto& [name, port] : ports)
        std::cout << name << " -> " << port << '\n';   // order is unpredictable
}
```

The interface is almost identical to `map`: `[]`, `at`, `find`, `contains`, `insert`, `erase` all work the same way. The counting example from the previous section works unchanged with `unordered_map`; only the output order changes.

### map or unordered_map?

| | `std::map` | `std::unordered_map` |
|---|---|---|
| Structure | balanced tree | hash table |
| Lookup, insert, erase | O(log n) | O(1) on average |
| Order when looping | **sorted by key** | no meaningful order |
| Key requirement | must be comparable with `<` | must be hashable and comparable with `==` |
| Can find "all keys between A and M" | ✅ yes | ❌ no |

**Rule of thumb:** if you need sorted output or range queries, use `map`. If you just need fast lookup, use `unordered_map`.

> 💡 Built-in types and `std::string` already have hash functions. To use your own struct as an `unordered_map` key, you have to provide a hash for it. That's one reason `map` is sometimes simpler for custom key types.

## 12. std::set and std::unordered_set: unique values

Sometimes you don't need a value attached to each key. You just want a **collection of unique things**, and to ask "is X in there?". That's a set.

### std::set: unique and sorted

`std::set` is like a `map` with only keys. It removes duplicates automatically and keeps everything sorted (it's also a tree).

```cpp
#include <iostream>
#include <set>
#include <string>
#include <vector>

int main()
{
    std::set<int> values{5, 2, 8, 2, 1, 5};   // duplicates are dropped

    for (int value : values)
        std::cout << value << ' ';   // 1 2 5 8
    std::cout << '\n';

    // Quick trick: remove duplicates from a vector and sort it in one go.
    std::vector<int> raw{4, 2, 7, 2, 9, 4, 1};
    std::set<int> unique_sorted(raw.begin(), raw.end());
    std::cout << unique_sorted.size() << " unique values\n";   // 5

    std::set<std::string> keywords{"class", "template", "namespace"};
    keywords.insert("class");   // already there: nothing happens

    if (keywords.contains("template"))   // C++20; before that: find(...) != end()
        std::cout << "found template\n";
}
```

### std::unordered_set: unique and fast

`std::unordered_set` is the hash-table version: average constant-time "is it there?" checks, but no order.

A handy detail: `insert` returns a pair, and its `.second` tells you whether the element was **actually new**. That makes "do something only the first time I see this" very easy:

```cpp
#include <iostream>
#include <string>
#include <unordered_set>
#include <vector>

int main()
{
    std::vector<std::string> input{"cpp", "rust", "cpp", "go", "zig", "go"};
    std::unordered_set<std::string> seen;

    for (const auto& item : input)
    {
        if (seen.insert(item).second)   // true only if item was not already there
            std::cout << "new item: " << item << '\n';
    }
}
```

Output:

```text
new item: cpp
new item: rust
new item: go
new item: zig
```

### Searching a vector vs. asking a set

Both of these answer "is 40 in the collection?", but in very different ways:

```cpp
#include <algorithm>
#include <iostream>
#include <unordered_set>
#include <vector>

int main()
{
    std::vector<int> list{10, 20, 30, 40, 50};
    if (std::find(list.begin(), list.end(), 40) != list.end())   // checks one by one: O(n)
        std::cout << "found in vector\n";

    std::unordered_set<int> set{10, 20, 30, 40, 50};
    if (set.contains(40))                                        // jumps to one bucket: O(1) average
        std::cout << "found in set\n";
}
```

For five elements, the difference is meaningless (the vector may even be faster). For a million elements checked thousands of times, the set wins by a huge margin.

## 13. The multi containers: when keys can repeat

`set` and `map` allow each key only **once**. Sometimes that's wrong: one person can have several phone numbers, one word can appear on many pages, several students can share a grade. The **`multi`** versions allow **equivalent keys to appear more than once**:

- **`std::multiset`**: sorted, duplicates allowed.
- **`std::multimap`**: sorted key → value pairs, a key can have several values.
- **`std::unordered_multiset`** and **`std::unordered_multimap`**: the same ideas, using a hash table.

```cpp
#include <iostream>
#include <map>
#include <set>
#include <string>

int main()
{
    std::multiset<int> grades{90, 75, 90, 60, 75, 90};
    std::cout << "count of 90: " << grades.count(90) << '\n';   // 3
    for (int g : grades)
        std::cout << g << ' ';                                  // 60 75 75 90 90 90
    std::cout << '\n';

    std::multimap<std::string, std::string> phones;
    phones.insert({"Ada", "555-1234"});
    phones.insert({"Ada", "555-9876"});   // same key again: allowed in a multimap
    phones.insert({"Linus", "555-0000"});

    // equal_range gives you all the entries with one key, as a [first, last) range
    auto [first, last] = phones.equal_range("Ada");
    for (auto it = first; it != last; ++it)
        std::cout << it->first << ": " << it->second << '\n';
}
```

Two differences from the normal versions to remember:

- **No `operator[]` and no `at()` on `multimap`.** With several values per key, "the value for this key" isn't one thing. Use `find`, `count` or `equal_range` instead.
- **`insert` always succeeds**, because duplicates are allowed. (On a `set` or `map`, inserting an existing key does nothing.)

**Use a `multi` container when** one key can naturally have several entries. If you need to group many values under one key and work with them as a group, a `std::map<Key, std::vector<Value>>` is often clearer still.

## 14. How to choose

Don't start from container names. Start from **how you think about your data**: is it a row of items, or something you look up by a key? Then ask these questions in order:

**1. Do I look things up by a key (a name, an ID)?**

- Yes, and each key has a value: **`unordered_map`** (or **`map`** if you need sorted order).
- Yes, but I only care whether the key exists: **`unordered_set`** (or **`set`** if you need sorted order).
- And a key can appear more than once: the **`multi`** version of the above.

**2. Otherwise, it's a sequence. Does the size ever change?**

- Never, and it's known at compile time: **`std::array`**.

**3. Where do I add and remove?**

- Mostly at the end (or I'm not sure): **`vector`**.
- At both the front and the back: **`deque`**.
- Constantly in the middle, at positions I already hold, and elements must never move: **`list`** (or **`forward_list`** if one-way links are enough). Both are rare.

| I need... | Use |
|---|---|
| A fixed number of elements | `std::array` |
| A list of things (the default) | `std::vector` |
| A queue, adding at the back and removing at the front | `std::deque` |
| Elements that never move while I insert/erase around them | `std::list` |
| A minimal singly linked list | `std::forward_list` |
| Key → value, sorted by key | `std::map` |
| Key → value, fastest lookup | `std::unordered_map` |
| Unique values, sorted | `std::set` |
| Unique values, fastest "is it there?" | `std::unordered_set` |
| Repeated keys allowed | `std::multiset`, `std::multimap` (or their `unordered_` versions) |

The same decision as a flowchart:

![STL container flowchart](https://emretasar.github.io/images/blog/StlContainersFlowchart.png)

There's **no universally best container**. Each one trades off memory layout, access pattern, insertion and removal cost, ordering and lookup speed differently. The skill is matching those trade-offs to your problem.

### Costs at a glance

| Container | Access by position | Find a value | Add/remove at end | Add/remove at front | Add/remove in middle |
|---|---|---|---|---|---|
| `array` | O(1) | O(n) | n/a (fixed size) | n/a | n/a |
| `vector` | O(1) | O(n) | O(1)* | O(n) | O(n) |
| `deque` | O(1) | O(n) | O(1) | O(1) | O(n) |
| `list` | O(n) (no `[]`) | O(n) | O(1) | O(1) | O(1)** |
| `forward_list` | O(n) (no `[]`) | O(n) | n/a (no `push_back`) | O(1) | O(1)** (after a position) |
| `map` / `set` / `multi*` | n/a | O(log n) | n/a | n/a | O(log n) |
| `unordered_*` | n/a | O(1) average | n/a | n/a | O(1) average |

\* on average: occasionally the vector has to grow and move everything.
\** once you have an iterator to the position; getting there is O(n).

> **When in doubt, use `std::vector`.** Change it only when you have a clear reason: a fixed size, a real need for order or uniqueness, a key-based lookup, or a measurement that shows it's too slow.

## 15. Common mistakes

| Mistake | Why it hurts | Do this instead |
|---|---|---|
| Using raw arrays and `new[]` for collections | Manual size tracking, leaks, no growth | `std::vector` (or `std::array` for fixed sizes) |
| Expecting the original variable and the stored element to stay linked | Containers store their own copy | Change the element inside the container, or store indexes/pointers deliberately |
| Copying big objects into a container you no longer need | Wasted copies | `push_back(std::move(x))` or `emplace_back(...)` |
| `map[key]` just to *check* a key | Silently inserts a default value | `find`, `contains` (C++20) or `at` |
| Using `map` when a key can repeat | The second insert is silently ignored | `multimap` (or `map<Key, std::vector<Value>>`) |
| Picking `std::list` "because I insert a lot" | Usually slower than `vector` due to scattered memory | Start with `vector` and measure |
| Expecting `unordered_map` to keep order | Its order is effectively random | `std::map` if order matters |
| Many `push_back`s without `reserve` when the size is known | Repeated re-allocations and moves | `reserve(n)` first |
| Mixing up `reserve` and `resize` | `reserve` adds no elements; indexing them is undefined behavior | `resize` to create elements, `reserve` to prepare memory |
| `v[i]` with an index that might be invalid | Undefined behavior, no error message | `v.at(i)` or check the index first |
| Erasing in a loop and then using the old iterator | That iterator is now invalid | `it = c.erase(it);` or `std::erase_if` (C++20) |
| Keeping pointers into a vector while adding elements | Growth moves the elements; the pointers dangle | Store indexes, or `reserve` first, or use a node-based container |
| `std::find` on a big vector in a hot loop | Linear search every time | A set or map for repeated lookups |
| Assuming every container has the same functions | e.g. `forward_list` has no `size()`, `array` has no `push_back` | Check what the container offers; a missing function hints at a slow operation |

## 16. Cheat sheet

- **Container** = an object that stores, organizes and **owns** a collection of objects. It's a template, has `value_type`/`size_type`/`iterator`, and can be copied, moved, swapped and compared.
- **Sequence** containers = by position. **Associative** containers = by key.
- **`array`**: fixed size, known at compile time, no heap allocation.
- **`vector`**: resizable array, elements side by side. Fast `[]`, fast `push_back`, cache-friendly. **The default.**
- **`deque`**: like a vector, but also fast at the front. Good for queues and sliding windows.
- **`list`**: doubly linked nodes. Insert/erase anywhere without moving others, but no `[]` and slow to walk. Rare.
- **`forward_list`**: singly linked, forward only, no `size()`, lightest list. Rarer still.
- **`map`**: key → value, sorted, tree-based, O(log n). **`unordered_map`**: no order, hash-based, O(1) average.
- **`set` / `unordered_set`**: unique values only; sorted (tree) or fast (hash).
- **`multi*`**: repeated keys allowed; use `count`, `find`, `equal_range` (no `[]` on `multimap`).
- `m[key]` **inserts** if missing; use `find`, `contains`, `at` to just look.
- `reserve()` when you know the size. `at()` when an index might be bad. `std::move` to avoid copies.
- Big-O tells you how cost **grows**; memory layout decides the rest. That's why `vector` so often wins.

## Conclusion

Choosing a container is one of the first real design decisions in any program. It isn't just about syntax. Each container is a different way of organizing memory, and that decides what's cheap, what's expensive, and what's even possible.

The good news is that a few simple habits cover almost everything. Start with `std::vector`. Use a map when you look things up by key, and a set when you need uniqueness. Pick the ordered version when you need sorting, and the unordered version when you just need speed. Use `std::array` when the size is fixed, and the `multi` versions when keys can repeat. Reach for `deque`, `list` and `forward_list` only when their special strengths match your problem.

Once you think in terms of *"which container's rules match my problem?"* instead of *"how do I build this myself?"*, you're thinking like a professional C++ developer.

**Try it yourself:** take a program that searches a `std::vector` with `std::find` inside a loop. Put the same values into a `std::unordered_set`, replace the search with `contains`, and time both versions with `std::chrono::steady_clock` for 100,000 elements.

---

*If you found this useful, share it with someone who's still managing arrays with a separate `count` variable. Next in this series: [Iterators and Algorithms](/blog/iterator-algorithms-cpp), the glue that connects containers to the rest of the standard library.*

### Further reading

- [Containers library on cppreference](https://en.cppreference.com/w/cpp/container)
- [std::vector on cppreference](https://en.cppreference.com/w/cpp/container/vector)
- [std::unordered_map on cppreference](https://en.cppreference.com/w/cpp/container/unordered_map)
- [C++ Core Guidelines: prefer using STL vector by default](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#slcon2-prefer-using-stl-vector-by-default-unless-you-have-a-reason-to-use-a-different-container)
- [Bjarne Stroustrup: Why you should avoid linked lists (talk excerpt)](https://www.youtube.com/watch?v=YQs6IC-vgmo)
