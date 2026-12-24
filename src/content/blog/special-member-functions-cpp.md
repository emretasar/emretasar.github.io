---
title: "Special Member Functions in C++ for Beginners: What They Do, When to Write Them and the Rule of 0-3-5"
description: "A plain-language guide to the six special member functions in C++: what the default constructor, destructor, copy and move operations are for, when to write them yourself, how to write them correctly, and the Rule of Zero, Three and Five, with one Buffer class built step by step."
publishedAt: 2026-08-16
draft: false
tags: [cpp, modern-cpp, special-member-functions, copy-semantics, move-semantics, rule-of-five]
---

# Special Member Functions in C++ for Beginners: What They Do, When to Write Them and the Rule of 0-3-5

> **TL;DR:** C++ has six **special member functions**: the default constructor, the destructor, two copy operations and two move operations. They control how objects are created, duplicated, handed over and cleaned up. The compiler can write them for you, and for most classes its versions are exactly right, so **don't write them** (Rule of Zero). Write them yourself only when your class **directly owns a resource**, such as memory from `new`. Then think about all of them together (Rule of Five).

Here's a small class that owns an array:

```cpp
#include <cstddef>

class Buffer
{
public:
    explicit Buffer(std::size_t n) : data_(new int[n]{}), size_(n) {}
    ~Buffer() { delete[] data_; }

private:
    int* data_;
    std::size_t size_;
};

int main()
{
    Buffer a(3);
    Buffer b = a;   // looks harmless
}   // undefined behavior: the same array is deleted twice
```

The constructor allocates, the destructor cleans up. It looks finished, and it compiles. But when you run it, it usually crashes at the closing brace.

We never wrote any code for copying, so what ran in `Buffer b = a;`? **A function the compiler wrote for us.** It copied the pointer, not the array. Now `a` and `b` point to the same memory, and both destructors delete it.

That hidden function is the **copy constructor**, one of six special member functions. This post turns the broken `Buffer` into a correct one, step by step. For each function, it answers the same four questions:

- **What is it for?**
- **When does it run?**
- **When should you write it yourself?**
- **How do you write it?**

## Contents

- [Special Member Functions in C++ for Beginners: What They Do, When to Write Them and the Rule of 0-3-5](#special-member-functions-in-c-for-beginners-what-they-do-when-to-write-them-and-the-rule-of-0-3-5)
  - [Contents](#contents)
  - [1. The six special member functions](#1-the-six-special-member-functions)
    - [Construction or assignment?](#construction-or-assignment)
  - [2. What the compiler writes for you](#2-what-the-compiler-writes-for-you)
  - [3. Our example: the Buffer class](#3-our-example-the-buffer-class)
  - [4. The default constructor](#4-the-default-constructor)
    - [The member initializer list](#the-member-initializer-list)
    - [explicit: no surprise conversions](#explicit-no-surprise-conversions)
  - [5. The destructor](#5-the-destructor)
  - [6. The copy constructor](#6-the-copy-constructor)
  - [7. The copy assignment operator](#7-the-copy-assignment-operator)
    - [A shorter way: copy-and-swap](#a-shorter-way-copy-and-swap)
  - [8. The move constructor](#8-the-move-constructor)
  - [9. The move assignment operator](#9-the-move-assignment-operator)
    - [Trying out the finished class](#trying-out-the-finished-class)
  - [10. The Rule of Zero, Three and Five](#10-the-rule-of-zero-three-and-five)
    - [Buffer with the Rule of Zero](#buffer-with-the-rule-of-zero)
    - [Your choice of member decides](#your-choice-of-member-decides)
  - [11. = default and = delete](#11--default-and--delete)
    - [What the compiler stops generating](#what-the-compiler-stops-generating)
  - [12. Which ones should I write?](#12-which-ones-should-i-write)
  - [13. Common mistakes](#13-common-mistakes)
  - [14. Cheat sheet](#14-cheat-sheet)
  - [Conclusion](#conclusion)
    - [Further reading](#further-reading)

## 1. The six special member functions

They're called "special" because the compiler can write them for you, and because they often run without you calling them by name.

| Function | What it's for | Example |
|---|---|---|
| Default constructor | Create an object without arguments | `Buffer b;` |
| Destructor | Clean up when an object's life ends | the closing `}` |
| Copy constructor | **New** object becomes a duplicate | `Buffer b = a;` |
| Copy assignment | **Existing** object becomes a duplicate | `b = a;` |
| Move constructor | **New** object takes over the contents | `Buffer b = std::move(a);` |
| Move assignment | **Existing** object takes them over | `b = std::move(a);` |

### Construction or assignment?

Two of these pairs look very similar. To tell them apart, don't look for the `=` sign. Ask: **"is a new object being created on this line?"** If yes, it's a constructor. If the object already exists, it's an assignment.

This class prints a message from each function, so you can see which one runs:

```cpp
#include <iostream>
#include <utility>

struct Tracer
{
    Tracer() { std::cout << "default constructor\n"; }
    ~Tracer() { std::cout << "destructor\n"; }
    Tracer(const Tracer&) { std::cout << "copy constructor\n"; }
    Tracer& operator=(const Tracer&) { std::cout << "copy assignment\n"; return *this; }
    Tracer(Tracer&&) noexcept { std::cout << "move constructor\n"; }
    Tracer& operator=(Tracer&&) noexcept { std::cout << "move assignment\n"; return *this; }
};

int main()
{
    Tracer a;                  // default constructor
    Tracer b = a;              // copy constructor: b is new
    b = a;                     // copy assignment: b already exists
    Tracer c = std::move(a);   // move constructor: c is new
    c = std::move(b);          // move assignment: c already exists
}                              // destructor, three times
```

## 2. What the compiler writes for you

The compiler's versions aren't clever. They go through the members **one by one** and do the obvious thing:

| Generated function | For each member | If it's a raw pointer |
|---|---|---|
| Default constructor | Creates it | It gets **no value** (garbage) |
| Destructor | Destroys it | The memory is **not** deleted |
| Copy operations | Copies it | Only the **address** is copied |
| Move operations | Moves it | Only the **address** is copied |

For members that know how to look after themselves, "one by one" is perfect:

```cpp
#include <iostream>
#include <string>
#include <vector>

struct Person
{
    std::string name;
    std::vector<int> scores;
};   // no special member functions written, and everything works

int main()
{
    Person a{"Ada", {90, 95}};
    Person b = a;           // the string and the vector copy themselves
    b.scores[0] = 0;

    std::cout << a.scores[0] << ' ' << b.scores[0] << '\n';   // 90 0
}
```

The trouble starts when a member is a raw pointer or a handle that **your class** is responsible for releasing. Then we say the class **owns a resource**, and the compiler can't know that. To the compiler, an `int*` is just an address.

> **The one question to ask:** does my class directly own something that has to be released by hand? If not, the compiler's versions are fine. If yes, read on.

## 3. Our example: the Buffer class

`Buffer` is a fixed-size array of `int`s that owns its memory. In real code you'd simply use `std::vector<int>`, but `Buffer` is ideal for learning, because nothing is hidden.

Here's the header. It declares all six special member functions (one constructor plays two roles, as you'll see):

```cpp
// Buffer.h
#pragma once

#include <cstddef>

// A fixed-size array of ints that owns its memory.
class Buffer
{
public:
    explicit Buffer(std::size_t n = 0);           // also the default constructor
    ~Buffer();                                    // destructor

    Buffer(const Buffer& other);                  // copy constructor
    Buffer& operator=(const Buffer& other);       // copy assignment

    Buffer(Buffer&& other) noexcept;              // move constructor
    Buffer& operator=(Buffer&& other) noexcept;   // move assignment

    [[nodiscard]] std::size_t size() const noexcept { return size_; }
    [[nodiscard]] bool empty() const noexcept { return size_ == 0; }

    // No bounds check, like std::vector::operator[].
    int& operator[](std::size_t index) noexcept { return data_[index]; }
    const int& operator[](std::size_t index) const noexcept { return data_[index]; }

private:
    int* data_;          // the resource we own
    std::size_t size_;
};
```

The next six sections write the function bodies one at a time. Together, they are the complete `Buffer.cpp`.

## 4. The default constructor

**What is it for?** It creates an object **without any arguments**, in a sensible starting state.

**When does it run?** For `Buffer b;` and `Buffer b{};`, and whenever a container has to create elements on its own, as in `std::vector<Buffer> v(10);`.

**When should you write it yourself?**

- When your class has another constructor. In that case the compiler **stops** generating the default one, so `Buffer b;` won't compile until you bring it back.
- Only if an "empty" object makes sense. An empty buffer does. A `Person` without a name probably doesn't, and then it's better to have no default constructor at all.

**How do you write it?** Usually, you let the compiler do it with `= default` and give each member a default value:

```cpp
class Settings
{
public:
    Settings() = default;   // uses the default values below
    explicit Settings(int width) : width_{width} {}

    int area() const { return width_ * height_; }

private:
    int width_{800};
    int height_{600};
};

int main()
{
    Settings s;   // 800 x 600
    return s.area() == 480000 ? 0 : 1;
}
```

Those default values matter. Without them, `Settings s;` would leave `width_` and `height_` with garbage values, because the generated constructor doesn't initialize plain types like `int` and pointers.

`Buffer` does it differently: one constructor with a **default argument** does both jobs.

```cpp
// Buffer.cpp
#include "Buffer.h"

#include <algorithm>

// `explicit` and the default argument belong only in the header.
Buffer::Buffer(std::size_t n) : data_(n ? new int[n]{} : nullptr), size_(n) {}
```

- `Buffer b;` means `n` is `0`: nothing is allocated, and the pointer is `nullptr`.
- `Buffer b(3);` allocates three `int`s. The `{}` after `new int[n]` sets them all to `0`.

### The member initializer list

The part after the colon is the **member initializer list**. It creates each member directly with the right value. Assigning in the constructor body (`data_ = ...;`) would create the member first and overwrite it afterwards.

Some members **must** be set there, because they can't be assigned later:

- `const` members
- reference members
- members and base classes without a default constructor

Members are always initialized in the order they're **declared in the class**, not in the order you write them in the list. Keep both orders the same to avoid surprises.

### explicit: no surprise conversions

If a constructor can be called with a single argument, the compiler may use it to convert that argument silently. Without `explicit`, this would compile:

```cpp
void print(const Buffer& buffer);

print(5);   // without explicit: silently creates a Buffer with 5 elements
```

With `explicit`, you have to write `print(Buffer(5));`, so the reader can see what's going on. Make it a habit for constructors that can take one argument, but not for copy and move constructors.

## 5. The destructor

**What is it for?** It releases whatever the object still owns, at the end of the object's life.

**When does it run?** Automatically: when a local object goes out of scope, when you `delete` an object, when a container removes an element, and also when an exception is thrown and the scope is left early.

**When should you write it yourself?**

- When your class **directly owns a resource**: memory from `new`, a C file handle, a socket.
- When your class is a base class with virtual functions. Then write `virtual ~Base() = default;` (the reason is in the [OOP article](/blog/oop-cpp)).
- Otherwise, don't. Members like `std::string` and `std::vector` have their own destructors, and those run anyway.

**How do you write it?**

```cpp
Buffer::~Buffer()
{
    delete[] data_;
}
```

- Memory from `new[]` needs `delete[]`. Memory from `new` needs `delete`. Mixing them up is undefined behavior.
- There's no need to check for `nullptr`: deleting a null pointer does nothing.
- A destructor should never throw an exception.

Avoid writing an empty destructor (`~Widget() {}`) "just in case". It isn't harmless: it stops the compiler from generating the move operations, so moves quietly turn into slower copies.

> 💡 The pattern "acquire in the constructor, release in the destructor" is called **RAII**. It works for files, locks and connections too. See the [RAII article](/blog/raii-cpp).

At this point we have exactly the class from the introduction, and the double delete that comes with it. **The moment you write a destructor, you have to think about copying.**

## 6. The copy constructor

**What is it for?** It creates a **new** object that is an independent duplicate of an existing one.

**When does it run?** For `Buffer b = a;` and `Buffer b(a);`, when you pass an object to a function **by value**, and when you put a copy into a container, as in `v.push_back(a);`.

**When should you write it yourself?** When your class owns a resource through a raw pointer or handle, **and** duplicating that resource makes sense. If it doesn't make sense (what would a copy of a network connection be?), forbid it with `= delete` instead (section 11).

**How do you write it?** First, look at the difference between the copy we get and the copy we want:

```text
Shallow copy (the compiler's version)

  a.data_ ───┐
             ├──► [1, 2, 3]      one array, two owners
  b.data_ ───┘

Deep copy (what we want)

  a.data_ ──────► [1, 2, 3]
  b.data_ ──────► [1, 2, 3]      each object owns its own array
```

A deep copy means: allocate our own memory, then copy the **contents**.

```cpp
Buffer::Buffer(const Buffer& other)
    : data_(other.size_ ? new int[other.size_] : nullptr), size_(other.size_)
{
    std::copy(other.data_, other.data_ + size_, data_);
}
```

Why is the parameter a `const Buffer&`?

- **`const`**, because copying shouldn't change the original. It also lets us copy from `const` objects.
- **A reference**, because passing by value would need a copy, which would call the copy constructor, which would need a copy... The compiler rejects that.

## 7. The copy assignment operator

**What is it for?** It replaces the contents of an **existing** object with a duplicate of another one.

**When does it run?** For `b = a;`, when `b` already exists.

**When should you write it yourself?** Whenever you write the copy constructor. They belong together: it would be strange if `Buffer b = a;` worked and `b = a;` crashed.

**How do you write it?** There's one important difference from the copy constructor: the object on the left **already owns something**. We have to release it, or it leaks.

```cpp
Buffer& Buffer::operator=(const Buffer& other)
{
    if (this == &other) {
        return *this;
    }
    // Allocate and copy first, so *this is unchanged if new throws.
    int* new_data = other.size_ ? new int[other.size_] : nullptr;
    std::copy(other.data_, other.data_ + other.size_, new_data);
    delete[] data_;
    data_ = new_data;
    size_ = other.size_;
    return *this;
}
```

Step by step:

1. **Check for self-assignment** (`b = b`). There's nothing to do, so skip the work.
2. **Allocate and copy first.** If `new` fails and throws, we haven't touched our own data yet.
3. **Delete the old array.** From here on, nothing can fail.
4. **Take over the new array** and its size.
5. **Return `*this`**, so that chains like `a = b = c;` work.

The order of steps 2 and 3 is the part people get wrong. If you delete first and `new` throws afterwards, the object is left pointing to deleted memory, and its destructor will delete it again. Deleting first also breaks `b = b` if you forget the self-assignment check, because you'd be copying from memory you just deleted.

### A shorter way: copy-and-swap

You can also reuse the functions you already have. Make a copy, then swap contents with it (`std::swap` needs `#include <utility>`):

```cpp
Buffer& Buffer::operator=(const Buffer& other)
{
    Buffer copy(other);             // may throw, but *this is still untouched
    std::swap(data_, copy.data_);
    std::swap(size_, copy.size_);
    return *this;
}   // copy now holds our old array, and its destructor deletes it
```

The copy constructor does the allocating, the destructor does the deleting, and self-assignment is safe without a check. Both versions are correct. The first one shows every step, and this one is harder to get wrong.

## 8. The move constructor

**What is it for?** It creates a new object by **taking over** the contents of an object that's no longer needed, instead of duplicating them. Copying a buffer with a million elements means copying a million `int`s. Moving it means copying one pointer and one size.

**When does it run?** When the source is a temporary object, or when you say "I don't need this one anymore" with `std::move`:

- `Buffer b = std::move(a);`
- `v.push_back(Buffer(1000));`
- when a `std::vector` grows and moves its elements to a bigger block of memory

**When should you write it yourself?** When your class owns a resource and you've written the destructor or the copy operations. The compiler no longer generates moves in that case, so without your own version, "moving" quietly falls back to copying.

**How do you write it?** Take the pointer, then leave the other object empty:

```cpp
Buffer::Buffer(Buffer&& other) noexcept : data_(other.data_), size_(other.size_)
{
    other.data_ = nullptr;
    other.size_ = 0;
}
```

```text
Before:   a.data_ ──► [1, 2, 3]          b doesn't exist yet
After:    a.data_ ──► nullptr            b.data_ ──► [1, 2, 3]
```

- **`Buffer&&`** is an *rvalue reference*. It accepts objects that are about to go away. It isn't `const`, because we have to change `other`.
- **Resetting `other` is essential.** Its destructor will still run. If it kept the pointer, we'd be back to deleting the same array twice.
- **`noexcept`** promises that this function never throws. That's easy to keep, since nothing is allocated. It also matters for speed: when a `std::vector` grows, it moves your objects only if the move constructor is `noexcept`. Otherwise it copies them, to be safe.

> 💡 `std::move` doesn't move anything by itself. It's only a cast that says "you may take the contents of this object". The actual work happens in the move constructor or the move assignment operator.

After a move, the old object must still be **valid**: it can be destroyed, or get a new value. Our moved-from `Buffer` is simply empty. For other types, don't rely on what's left inside.

## 9. The move assignment operator

**What is it for?** It lets an **existing** object take over the contents of one that's no longer needed.

**When does it run?** For `b = std::move(a);`, and when you assign a temporary: `b = Buffer(1000);`.

**When should you write it yourself?** Whenever you write the move constructor.

**How do you write it?** Like the move constructor, but release your own array first:

```cpp
Buffer& Buffer::operator=(Buffer&& other) noexcept
{
    if (this == &other) {
        return *this;
    }
    delete[] data_;
    data_ = other.data_;
    size_ = other.size_;
    other.data_ = nullptr;
    other.size_ = 0;
    return *this;
}
```

- Deleting first is fine here, unlike in copy assignment. Nothing is allocated, so nothing can throw halfway.
- The self-check matters. Without it, `b = std::move(b);` would delete `b`'s own array and leave it empty.

### Trying out the finished class

```cpp
#include "Buffer.h"

#include <iostream>
#include <utility>

int main()
{
    Buffer a(3);
    a[0] = 1;

    Buffer b = a;                // copy constructor: b gets its own array
    b[0] = 99;
    std::cout << a[0] << ' ' << b[0] << '\n';           // 1 99

    Buffer c = std::move(b);     // move constructor: c takes over b's array
    std::cout << b.size() << ' ' << c.size() << '\n';   // 0 3

    a = c;                       // copy assignment: a's old array is released
    c = Buffer(10);              // move assignment: c takes over the temporary's array
    std::cout << a[0] << ' ' << c.size() << '\n';       // 99 10
}   // every array is deleted exactly once
```

## 10. The Rule of Zero, Three and Five

You've now seen why these functions come as a group. Three well-known rules sum it up.

**The Rule of Three:** if you need to write a **destructor**, **copy constructor** or **copy assignment operator**, you almost certainly need all three. The reason that made you write one of them (owning a resource) applies to the others too.

**The Rule of Five:** since C++11, add the **move constructor** and **move assignment operator** to the group. If you leave them out, your class is still correct, but moves become copies.

**The Rule of Zero:** the best option. If every member manages itself, write **none** of the five.

| Rule | Destructor | Copy operations (2) | Move operations (2) |
|---|:---:|:---:|:---:|
| Rule of Zero | – | – | – |
| Rule of Three | ✅ | ✅ | – |
| Rule of Five | ✅ | ✅ | ✅ |

The default constructor isn't part of these rules. Whether you need one depends on your class, not on ownership.

### Buffer with the Rule of Zero

Here's the same class, with a `std::vector` as the owner:

```cpp
#include <cstddef>
#include <iostream>
#include <utility>
#include <vector>

class Buffer
{
public:
    explicit Buffer(std::size_t n = 0) : data_(n) {}

    [[nodiscard]] std::size_t size() const noexcept { return data_.size(); }
    int& operator[](std::size_t index) noexcept { return data_[index]; }

private:
    std::vector<int> data_;   // copies, moves and cleans up by itself
};

int main()
{
    Buffer a(3);
    Buffer b = a;              // deep copy
    Buffer c = std::move(a);   // cheap move
    b[0] = 99;
    std::cout << b[0] << ' ' << c[0] << ' ' << c.size() << '\n';   // 99 0 3
}
```

The destructor, both copy operations and both move operations are all correct, and we wrote none of them. `std::vector` has already done that work.

### Your choice of member decides

How much you have to write depends on the member that owns the resource:

| Owning member | Destructor | Copying | Moving |
|---|---|---|---|
| Raw pointer (`int*`) | You write it | You write it | You write it |
| `std::unique_ptr` | Automatic | Disabled by default | Automatic |
| `std::shared_ptr` | Automatic | Automatic, but **shared** | Automatic |
| `std::vector` | Automatic | Automatic and deep | Automatic |

`std::string` and the other standard containers behave like `std::vector`.

Be careful with `std::shared_ptr`. It makes the compiler errors go away, but it also changes what a copy *means*: both objects now point to the same data, so changing it through one changes it for the other. Use it only when you really want sharing.

## 11. = default and = delete

Besides writing a function yourself, you have two more options:

- **`= default`** means "compiler, please write the normal version".
- **`= delete`** means "this operation is forbidden". Using it is a compile error.

Use `= delete` when a duplicate makes no sense. This class represents a unique connection: it can't be copied, but it can be handed over.

```cpp
#include <utility>

class Connection
{
public:
    explicit Connection(int id) : id_{id} {}
    ~Connection() { /* close the connection, if we still have one */ }

    Connection(const Connection&) = delete;              // two owners of one connection? No.
    Connection& operator=(const Connection&) = delete;

    Connection(Connection&& other) noexcept : id_{std::exchange(other.id_, -1)} {}
    Connection& operator=(Connection&& other) noexcept
    {
        std::swap(id_, other.id_);   // other's destructor closes our old connection
        return *this;
    }

    int id() const { return id_; }

private:
    int id_;   // -1 means "no connection"
};

int main()
{
    Connection a(7);
    // Connection b = a;          // error: copying is deleted
    Connection b = std::move(a);  // OK: b takes over
    return b.id() == 7 ? 0 : 1;
}
```

`std::exchange(x, value)` sets `x` to `value` and returns the old value: "take it and leave this behind" in one step.

### What the compiler stops generating

Declaring one of these functions changes what the compiler does with the others. Even `= default` and `= delete` count as declaring:

| If you declare... | Default ctor | Destructor | Copy | Move |
|---|:---:|:---:|:---:|:---:|
| nothing | ✅ | ✅ | ✅ | ✅ |
| any other constructor | ❌ | ✅ | ✅ | ✅ |
| a destructor | ✅ | yours | ⚠️ | ❌ |
| a copy constructor | ❌ | ✅ | ⚠️ the other one | ❌ |
| a copy assignment | ✅ | ✅ | ⚠️ the other one | ❌ |
| a move constructor | ❌ | ✅ | 🚫 | ❌ the other one |
| a move assignment | ✅ | ✅ | 🚫 | ❌ the other one |

- ✅ **Generated** by the compiler, as usual.
- ⚠️ **Generated, but deprecated.** It still works, but it's exactly how the bug from the introduction happens.
- ❌ **Not generated.** For the move operations, this means moves fall back to copying, if copying is possible.
- 🚫 **Deleted.** Trying to copy is a compile error.

You don't need to memorize this table. Follow one habit and it never matters: **write none of the five, or decide about all five.**

## 12. Which ones should I write?

Go through these questions in order:

1. **Does my class directly own a resource?** If not, stop here: write none of the five (Rule of Zero).
2. **Can an existing type own it for me?** Use `std::vector`, `std::string` or `std::unique_ptr` as the member, and you're back at the Rule of Zero.
3. **Do I still need to manage it by hand?** Then write the destructor, and decide about copying and moving:

| Your class | Destructor | Copy | Move |
|---|---|---|---|
| Members manage themselves | – | – | – |
| Owns a resource, copies make sense | write it | write both | write both |
| Owns a resource, must stay unique | write it | `= delete` | write both |
| Must stay in one place | write it | `= delete` | `= delete` |
| Base class with virtual functions | `virtual` | `= delete` | `= delete` |

In this post, `Person` is the first kind, `Buffer` the second and `Connection` the third. A lock guard is a good example of the fourth. For a base class, `virtual ~Base() = default;` is enough, and deleting the copy and move operations is the usual choice, because it prevents *slicing* (explained in the [OOP article](/blog/oop-cpp)).

The default constructor is a separate question: **does an "empty" object make sense?** If yes, provide one with `= default` or default arguments. If not, leave it out.

## 13. Common mistakes

| Mistake | Why it hurts | Do this instead |
|---|---|---|
| Writing a destructor but not thinking about copying | The default copy is shallow: double delete | Write or `= delete` the copy operations too |
| An empty destructor "just in case" | Moves silently become copies | Leave it out |
| `delete` for memory from `new[]` | Undefined behavior | `delete[]`, or better, `std::vector` |
| Deleting the old data before allocating the new | If `new` throws, the object points to deleted memory | Allocate first, or use copy-and-swap |
| Not resetting the source in a move | Both objects own the same memory | Set the pointer to `nullptr` and the size to `0` |
| Forgetting `noexcept` on the move constructor | `std::vector` copies instead of moving when it grows | Mark moves `noexcept` |
| `std::move` on a `const` object | It silently copies, because a `const` object can't be emptied | Don't make objects `const` if you plan to move them |
| `return std::move(local);` | It blocks an optimization that avoids the move completely | `return local;` |
| `const` or reference members in a class you want to assign | Both assignment operators are deleted | Use normal members and keep them `private` |

## 14. Cheat sheet

- **Default constructor**: creates an object without arguments. Disappears when you write another constructor. Bring it back with `= default`.
- **Destructor**: releases what the object owns. Write it only if the class owns a resource directly.
- **Copy constructor**: makes a **new** independent duplicate. Allocate, then copy the contents.
- **Copy assignment**: replaces an **existing** object. Allocate and copy first, then delete the old data.
- **Move constructor**: takes over the contents and leaves the source empty. Mark it `noexcept`.
- **Move assignment**: releases its own data, takes over, leaves the source empty. Mark it `noexcept`.
- New object on this line? **Constructor.** Existing object? **Assignment.**
- **Rule of Zero** first. If you can't, the **Rule of Five**: write, `= default` or `= delete` each one on purpose.
- No sensible duplicate? **`= delete`** the copy operations.

## Conclusion

Special member functions answer four questions about your class: how does an object **start**, how is it **duplicated**, how is it **handed over**, and how does it **end**? The compiler answers all four for you, member by member. That's exactly right for as long as every member can look after itself.

The moment your class owns a raw resource, the compiler's answers become wrong, and it's your job to give better ones. That's why the functions come as a group: a destructor that deletes memory only makes sense together with copy operations that duplicate it and move operations that hand it over.

So the real skill isn't writing these functions. It's **knowing when you don't have to**. Let `std::vector`, `std::string` and `std::unique_ptr` own your resources, and keep hand-written versions for the rare class whose only job is to own something.

**Try it yourself:** write a `Text` class that owns a `char*` array, with all five functions from the Rule of Five. Print a message from each one, and check that every allocation has exactly one matching `delete[]`. Then replace the pointer with a `std::string`, and see how much code you can throw away.

---

*If you found this useful, share it with someone who still writes empty destructors. Related: [RAII in C++](/blog/raii-cpp), which shows the same idea for files, locks and smart pointers, and [Object-Oriented Programming in Modern C++](/blog/oop-cpp), for designing the classes around them.*

### Further reading

- [The rule of three/five/zero on cppreference](https://en.cppreference.com/w/cpp/language/rule_of_three)
- [C++ Core Guidelines: C.20, if you can avoid defining default operations, do](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rc-zero)
- [C++ Core Guidelines: C.21, if you define or delete any copy, move or destructor function, define or delete them all](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#c21-if-you-define-or-delete-any-copy-move-or-destructor-function-define-or-delete-them-all)
- [Tutorial: When to Write Which Special Member (foonathan)](https://foonathan.net/2019/02/special-member-functions/)
- [How I Declare My class And Why (Howard Hinnant)](https://howardhinnant.github.io/classdecl.html)
