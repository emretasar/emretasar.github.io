---
title: "Concurrency in Modern C++ for Beginners: Threads, Mutexes, Atomics and Safe Cancellation"
description: "A plain-language guide to multithreading with the C++ standard library: std::thread and std::jthread, data races vs. race conditions, std::mutex and std::scoped_lock, condition variables, std::atomic, stop tokens, the memory model and the classic pitfalls like deadlocks and detached threads, with compilable examples."
publishedAt: 2026-10-23
draft: false
tags: [cpp, modern-cpp, concurrency, multithreading, mutex, atomic, cpp20]
---

# Concurrency in Modern C++ for Beginners: Threads, Mutexes, Atomics and Safe Cancellation

> **TL;DR:** A **thread** is a second (or third, or tenth) path of execution running at the same time as the rest of your program. Threads are easy to start and hard to get right, because they **share memory**. If two threads touch the same data and at least one of them writes, you must **synchronize**: with a **`std::mutex`** (locked through `std::scoped_lock`), with a **`std::atomic`** for simple values, or with a **`std::condition_variable`** to wait for something to happen. Prefer **`std::jthread`** (C++20): it joins automatically and supports clean, cooperative **cancellation** with `std::stop_token`. And the best shared data is the data you don't share at all.

Here's a program that looks completely harmless:

```cpp
#include <iostream>
#include <thread>

int counter = 0;

void add_many()
{
    for (int i = 0; i < 100'000; ++i)
        ++counter;
}

int main()
{
    std::thread t1(add_many);
    std::thread t2(add_many);
    t1.join();
    t2.join();

    std::cout << counter << '\n';   // expected 200000
}
```

Two threads, each adding 100,000. The answer should be 200,000. Run it a few times and you might see `200000`, then `131502`, then `187113`. Different every time. No crash, no warning, just wrong.

Welcome to concurrency. This post explains **why** that happens and **how** modern C++ lets you fix it: what threads are, the two kinds of "race" bugs, and the standard tools (mutexes, atomics, condition variables, `std::jthread` and stop tokens) that keep multithreaded code correct.

## Contents

1. [What is a thread?](#1-what-is-a-thread)
2. [Starting threads with std::thread](#2-starting-threads-with-stdthread)
3. [join, detach and why std::jthread is better](#3-join-detach-and-why-stdjthread-is-better)
4. [Why concurrency is hard](#4-why-concurrency-is-hard)
5. [Data races: the counter mystery explained](#5-data-races-the-counter-mystery-explained)
6. [std::mutex and locks](#6-stdmutex-and-locks)
7. [std::atomic: lock-free simple values](#7-stdatomic-lock-free-simple-values)
8. [Race conditions: correct pieces, wrong order](#8-race-conditions-correct-pieces-wrong-order)
9. [std::condition_variable: waiting for something to happen](#9-stdcondition_variable-waiting-for-something-to-happen)
10. [Cancellation with std::stop_token](#10-cancellation-with-stdstop_token)
11. [The memory model in five minutes](#11-the-memory-model-in-five-minutes)
12. [Deadlocks and other pitfalls](#12-deadlocks-and-other-pitfalls)
13. [Choosing the right tool](#13-choosing-the-right-tool)
14. [Common mistakes](#14-common-mistakes)
15. [Cheat sheet](#15-cheat-sheet)

## 1. What is a thread?

When you run a normal program, the computer follows your code one statement at a time, from top to bottom: one path of execution. That path is a **thread**. Every program has at least one: the **main thread**, which runs `main()`.

A program can start **more threads**. Each one follows its own path through the code, with its own local variables (its own *stack*), but all of them live in the **same program** and **share the same memory**: globals, heap objects, anything they can reach through pointers or references.

Why would you want that?

- **Use several CPU cores.** Modern processors have 4, 8, 16 cores or more. A single thread uses only one. Split heavy work (image processing, simulations, compression) across threads and it can finish several times faster.
- **Stay responsive.** A desktop app can do slow work (loading a big file, talking to a server) on a background thread while the main thread keeps the window responsive.
- **Do things in the background.** Logging, autosaving, monitoring, periodic tasks.

The catch is in that word **share**. Shared memory is what makes threads useful, and also what makes them dangerous.

> 💡 How many threads can actually run at the same time? `std::thread::hardware_concurrency()` gives you a hint (usually the number of logical CPU cores). It may return 0 if the system can't tell.

## 2. Starting threads with std::thread

`std::thread` (from `<thread>`) starts a new thread as soon as you create it. You give it something to run: a function, a lambda, or any callable object.

```cpp
#include <iostream>
#include <thread>

void task()
{
    std::cout << "hello from a thread\n";
}

int main()
{
    std::thread t(task);   // the new thread starts running task() right away
    t.join();              // wait for it to finish
    std::cout << "back in main\n";
}
```

A lambda works just as well, and is often more convenient:

```cpp
#include <iostream>
#include <thread>

int main()
{
    std::thread t([] { std::cout << "hello from a lambda thread\n"; });
    t.join();
}
```

### Passing arguments

Extra arguments to the `std::thread` constructor are passed on to the function:

```cpp
#include <iostream>
#include <string>
#include <thread>

void greet(const std::string& name, int times)
{
    for (int i = 0; i < times; ++i)
        std::cout << "hello, " << name << '\n';
}

int main()
{
    std::thread t(greet, std::string("Ada"), 2);
    t.join();
}
```

> ⚠️ `std::thread` **copies** its arguments into the new thread, even if the function takes a reference. If you really want the thread to work on your original variable, wrap it in `std::ref(x)`, and make sure the variable stays alive until the thread is done.

```cpp
#include <functional>
#include <iostream>
#include <thread>

void double_it(int& value) { value *= 2; }

int main()
{
    int number = 21;
    std::thread t(double_it, std::ref(number));   // pass a real reference
    t.join();                                     // number is safe to read after join
    std::cout << number << '\n';                  // 42
}
```

### A few more facts

- **A `std::thread` is move-only.** You can't copy it (what would a copy of a running thread even mean?), but you can move it, for example into a `std::vector<std::thread>`.
- **Each thread has an ID**: `std::this_thread::get_id()` inside the thread, or `t.get_id()` from outside. Handy for logging.

## 3. join, detach and why std::jthread is better

After starting a thread, you must decide its fate **before the `std::thread` object is destroyed**:

- **`join()`**: wait until the thread finishes. The normal choice.
- **`detach()`**: let it run on its own, unattached. You lose all control over it.

If you do neither, the `std::thread` destructor calls **`std::terminate()`** and your program crashes on the spot.

```cpp
#include <thread>

int main()
{
    std::thread t([] { /* work */ });
    // forgot t.join()!
}   // t is destroyed while still joinable: std::terminate() is called
```

That's easy to get wrong, especially when an exception skips your `join()`:

```cpp
#include <stdexcept>
#include <thread>

void risky()
{
    std::thread t([] { /* work */ });
    throw std::runtime_error("oops");   // join() below is never reached...
    t.join();
}   // ...so this crashes the program
```

### detach is (almost always) a trap

Detaching sounds convenient, but a detached thread can easily outlive the data it uses:

```cpp
#include <thread>

void dangerous()
{
    int x = 10;
    std::thread([&x] { /* uses x later... */ (void)x; }).detach();
}   // x is destroyed here, but the detached thread may still be using it!

int main() { dangerous(); }
```

That's undefined behavior. A detached thread also gets killed abruptly when `main` returns, so it may never finish its work or clean up. Avoid `detach()` unless you're very sure of what you're doing.

### std::jthread: the thread that cleans up after itself (C++20)

C++20 added **`std::jthread`** ("joining thread"). It's a `std::thread` that follows RAII: **its destructor automatically joins**. You literally can't forget.

```cpp
#include <iostream>
#include <thread>

int main()
{
    {
        std::jthread t([] { std::cout << "scoped thread\n"; });
    }   // automatically joined here
    std::cout << "the thread is done\n";
}
```

Even with exceptions, it's safe:

```cpp
#include <stdexcept>
#include <thread>

void safe()
{
    std::jthread t([] { /* work */ });
    throw std::runtime_error("oops");   // t's destructor still joins: no crash
}

int main()
{
    try { safe(); } catch (const std::exception&) {}
}
```

`std::jthread` has one more superpower, built-in **cancellation**, which we'll meet in section 10. From here on, the examples use `std::jthread` whenever possible.

> **Rule:** prefer `std::jthread` (C++20) over `std::thread`. Threads then belong to a scope, like any other RAII object, and that scope owns and waits for them. This idea is called **structured threading**.

## 4. Why concurrency is hard

In single-threaded code you can reason step by step: A runs, then B, then C. Always in that order.

With several threads, the operating system decides **who runs when**, and it can pause a thread at almost any moment to let another one run. The steps of two threads can **interleave** in a huge number of ways, and the order can change on every run.

That leads to bugs that:

- appear only once in a thousand runs,
- disappear when you add a `std::cout` to investigate (because printing changes the timing),
- behave differently in Debug and Release builds,
- show up only on a faster machine, a machine with more cores, or under heavy load,
- pass every test and then fail in production.

The common bug types have names:

| Bug | What happens |
|---|---|
| **Data race** | Two threads access the same memory without synchronization, at least one writing. Undefined behavior. |
| **Race condition** | The result depends on which thread gets there first. |
| **Deadlock** | Threads wait for each other forever. |
| **Starvation** | One thread never gets its turn. |
| **Lifetime bug** | A thread uses an object that has already been destroyed. |

Almost all of them come from one root cause: **shared mutable state**, meaning data that several threads can *change*. If threads only *read* shared data, life is easy. As soon as one of them writes, you need synchronization.

> 💡 Threads aren't always the answer. A task queue, a single-threaded event loop, or simply passing data from one thread to another instead of sharing it often gives a much simpler (and safer) design. The safest shared data is the data nobody shares.

## 5. Data races: the counter mystery explained

Back to the counter from the introduction. Why did `++counter` lose updates?

Because `++counter` looks like one step, but the CPU actually does **three**:

1. **read** `counter` from memory into a register,
2. **add** 1 in the register,
3. **write** the result back to memory.

If two threads do this at the same time, their steps can interleave like this:

```text
counter = 5

Thread A: read 5
                        Thread B: read 5
Thread A: add 1 -> 6
                        Thread B: add 1 -> 6
Thread A: write 6
                        Thread B: write 6

counter = 6   (two increments, but it only went up by one!)
```

One update is **lost**. Repeat that thousands of times and you get the random totals we saw.

This situation is called a **data race**:

> A **data race** happens when two or more threads access the same memory location at the same time, **at least one of them writes**, and **nothing synchronizes** the accesses.

And here's the scary part: in C++, a data race is **undefined behavior**. It's not just "you might get a wrong number". The compiler is allowed to assume data races never happen, and optimize accordingly. The result can be wrong values, infinite loops, or anything else.

How do you avoid data races? Three options:

1. **Don't share.** Give each thread its own data, and combine results at the end.
2. **Protect the shared data with a mutex**, so only one thread at a time can touch it.
3. **Use `std::atomic`** for simple shared values like counters and flags.

The next two sections cover options 2 and 3. But keep option 1 in mind: it's often the best.

## 6. std::mutex and locks

A **mutex** ("**mut**ual **ex**clusion") is like the key to a single-person room. A thread must **lock** the mutex before touching the shared data, and **unlock** it when done. While one thread holds the lock, any other thread that tries to lock it simply **waits** its turn.

The code between lock and unlock is called a **critical section**: only one thread can be inside at a time.

### Never lock and unlock by hand

`std::mutex` has `lock()` and `unlock()` member functions, but calling them yourself has the same problem as `new`/`delete`: an early `return` or an exception skips the `unlock()`, the mutex stays locked forever, and every other thread waits forever.

Instead, use an **RAII lock object** that locks in its constructor and unlocks in its destructor. The modern default is **`std::scoped_lock`** (C++17):

```cpp
#include <iostream>
#include <mutex>
#include <thread>

int counter = 0;
std::mutex counter_mutex;

void add_many()
{
    for (int i = 0; i < 100'000; ++i)
    {
        std::scoped_lock lock(counter_mutex);   // locks here
        ++counter;
    }                                           // unlocks here, automatically
}

int main()
{
    {
        std::jthread t1(add_many);
        std::jthread t2(add_many);
    }   // both threads joined here

    std::cout << counter << '\n';   // always 200000
}
```

Now the read-add-write of `++counter` can never be interleaved, because only one thread at a time can hold the lock. The answer is always 200,000.

### The lock types

| Lock | Use it for |
|---|---|
| `std::lock_guard` (C++11) | Simple: lock one mutex for a scope. |
| `std::scoped_lock` (C++17) | Same, **and** can lock several mutexes at once without deadlock. The modern default. |
| `std::unique_lock` (C++11) | Flexible: can unlock early, relock, be moved. Required by `std::condition_variable`. |

### Locking several mutexes safely

Sometimes an operation needs two pieces of shared data, each with its own mutex. Locking them one after the other is dangerous (section 12 explains why). `std::scoped_lock` locks them **all at once**, using a deadlock-avoidance algorithm:

```cpp
#include <iostream>
#include <mutex>
#include <thread>

struct Account
{
    std::mutex m;
    int balance = 100;
};

void transfer(Account& from, Account& to, int amount)
{
    std::scoped_lock lock(from.m, to.m);   // both locked together, safely
    from.balance -= amount;
    to.balance += amount;
}

int main()
{
    Account a, b;
    {
        std::jthread t1([&] { for (int i = 0; i < 1000; ++i) transfer(a, b, 1); });
        std::jthread t2([&] { for (int i = 0; i < 1000; ++i) transfer(b, a, 1); });
    }
    std::cout << a.balance + b.balance << '\n';   // always 200: no money appears or vanishes
}
```

### Keep critical sections short

While a thread holds a lock, every other thread that needs it is stuck waiting. So do as little as possible inside the lock: copy what you need, release the lock, then do the slow work (printing, computing, file I/O) outside.

### try_lock: don't wait if it's busy

`m.try_lock()` tries to lock and returns `false` immediately if another thread holds it, instead of waiting. It's useful for "do it now if possible, otherwise skip". If it succeeds, hand the lock to an RAII object right away with `std::adopt_lock`:

```cpp
#include <iostream>
#include <mutex>

std::mutex m;

int main()
{
    if (m.try_lock())
    {
        std::lock_guard<std::mutex> guard(m, std::adopt_lock);   // takes over the already-locked mutex
        std::cout << "got the lock\n";
    }   // unlocked here
    else
    {
        std::cout << "busy, try later\n";
    }
}
```

### Protect invariants, not just variables

A mutex should protect the **rules** of your data, not just individual variables. If a bank transfer subtracts from one account and adds to another, **both** steps must happen inside the same lock. Otherwise another thread might see the money in neither account (or in both).

> 💡 Printing from several threads is a classic case. `std::cout` won't corrupt memory, but lines from different threads can get mixed up character by character. Protect it with a mutex, or use C++20's `std::osyncstream` from `<syncstream>`, which writes each message as one piece.

## 7. std::atomic: lock-free simple values

For a single simple value, such as a counter or an on/off flag, a mutex is a bit heavy. **`std::atomic<T>`** (from `<atomic>`) makes operations on one variable **indivisible**: no other thread can ever see it "half updated", and read-modify-write operations like `++` happen as one unbreakable step.

```cpp
#include <atomic>
#include <iostream>
#include <thread>

std::atomic<int> counter{0};

void add_many()
{
    for (int i = 0; i < 100'000; ++i)
        ++counter;   // atomic increment: no lost updates
}

int main()
{
    {
        std::jthread t1(add_many);
        std::jthread t2(add_many);
    }
    std::cout << counter.load() << '\n';   // always 200000
}
```

Same correct answer, no mutex. On most hardware, atomic operations on `int`, `bool` and pointers use special CPU instructions and are much cheaper than locking.

### The main operations

| Operation | Meaning |
|---|---|
| `a.load()` / `a.store(v)` | read / write the value |
| `++a`, `a++`, `a += n`, `a.fetch_add(n)` | add atomically (`fetch_add` returns the *old* value) |
| `a.exchange(v)` | set a new value, return the old one |
| `a.compare_exchange_strong(expected, desired)` | "if it's still `expected`, change it to `desired`" |

`compare_exchange` is the building block for more advanced lock-free code. The idea: "only update the value if nobody changed it since I looked".

```cpp
#include <atomic>
#include <iostream>

int main()
{
    std::atomic<int> value{10};

    int expected = 10;
    bool changed = value.compare_exchange_strong(expected, 20);   // 10 -> 20
    std::cout << std::boolalpha << changed << ' ' << value << '\n';   // true 20

    expected = 10;   // stale guess: the value is 20 now
    changed = value.compare_exchange_strong(expected, 30);
    std::cout << changed << ' ' << value << ' ' << expected << '\n';   // false 20 20
}
```

When it fails, `expected` is updated to the real current value, so you can try again.

### An atomic stop flag

A common use is a flag that tells a background thread to stop:

```cpp
#include <atomic>
#include <chrono>
#include <iostream>
#include <thread>

std::atomic<bool> running{true};

void worker()
{
    int rounds = 0;
    while (running.load())   // safe to read while main writes it
    {
        ++rounds;
        std::this_thread::sleep_for(std::chrono::milliseconds(10));
    }
    std::cout << "worker stopped after about " << rounds << " rounds\n";
}

int main()
{
    std::jthread t(worker);
    std::this_thread::sleep_for(std::chrono::milliseconds(100));
    running.store(false);   // ask the worker to stop
}
```

(With `std::jthread`, there's an even better built-in way to do this: section 10.)

### When atomics are not enough

Atomics protect **one variable**. They do **not** make a sequence of operations safe:

```cpp
#include <atomic>

std::atomic<int> stock{1};

bool buy_badly()
{
    if (stock.load() > 0)   // two threads can both see 1 here...
    {
        stock--;            // ...and both buy: stock becomes -1
        return true;
    }
    return false;
}

int main() { return buy_badly() ? 0 : 1; }
```

Each operation is atomic, but the *combination* "check, then act" is not. Here you'd use `compare_exchange` in a loop, or simply a mutex around the whole check-and-update.

> **Rule of thumb:** atomics for single independent values (counters, flags, simple statistics). A mutex as soon as two or more values must change together, or a check must be followed by an action.

## 8. Race conditions: correct pieces, wrong order

A **race condition** is a broader idea than a data race: it's any bug where **the result depends on timing**, on which thread happens to get somewhere first.

The two are related but different:

- Every **data race** is a serious bug (undefined behavior).
- A program can be completely free of data races, with every access properly locked, and **still have a race condition**.

Here's an example. Every access is protected by a mutex, so there's no data race:

```cpp
#include <iostream>
#include <mutex>
#include <thread>

int data = 0;
bool ready = false;
std::mutex m;

void producer()
{
    std::scoped_lock lock(m);
    data = 42;
    ready = true;
}

void consumer()
{
    std::scoped_lock lock(m);
    if (ready)
        std::cout << "got " << data << '\n';
    else
        std::cout << "nothing yet...\n";   // happens if the consumer runs first!
}

int main()
{
    std::jthread c(consumer);
    std::jthread p(producer);
}
```

Sometimes it prints `got 42`, sometimes `nothing yet...`. Neither thread does anything "illegal". The problem is that the consumer **needs to wait** until the data is ready, and nothing makes it wait.

### Check-then-act

The most common shape of a race condition is **check-then-act**:

```text
if (resource is free)      // 1. check
    use the resource;      // 2. act
```

If another thread can change things between steps 1 and 2, both threads may see "free" and both may use the resource. The fix is to make check and act **one unit**: do both inside the same lock (or use an atomic `compare_exchange`).

### Don't use sleep to fix timing

A tempting "fix" is to add a `sleep_for` so the producer "probably" finishes first. **Never do this.** It doesn't remove the race; it just makes it rarer, which makes it harder to find. On a slow or busy machine, the timing changes and the bug comes back. To wait for something, use a real waiting tool: a condition variable.

## 9. std::condition_variable: waiting for something to happen

A **condition variable** (from `<condition_variable>`) lets a thread **sleep until another thread tells it that something changed**. It's the proper tool for "wait until the data is ready", "wait until the queue isn't empty", "wait until there's work to do".

It always works together with a mutex and some shared state:

- The **waiting** thread locks the mutex and calls `cv.wait(lock, condition)`. If the condition is false, it releases the mutex and goes to sleep (using no CPU at all).
- The **notifying** thread locks the mutex, changes the shared state, unlocks, and calls `cv.notify_one()` (wake one waiter) or `cv.notify_all()` (wake all of them).
- The woken thread automatically re-locks the mutex, checks the condition again, and continues once it's true.

Let's fix the producer/consumer from the previous section:

```cpp
#include <condition_variable>
#include <iostream>
#include <mutex>
#include <thread>

int data = 0;
bool ready = false;
std::mutex m;
std::condition_variable cv;

void producer()
{
    {
        std::scoped_lock lock(m);
        data = 42;
        ready = true;
    }                  // unlock before notifying
    cv.notify_one();   // "hey, something changed"
}

void consumer()
{
    std::unique_lock lock(m);
    cv.wait(lock, [] { return ready; });   // sleep until ready is true
    std::cout << "got " << data << '\n';   // always 42
}

int main()
{
    std::jthread c(consumer);
    std::jthread p(producer);
}
```

Now the output is always `got 42`, whichever thread starts first. If the producer runs first, `ready` is already `true` and `wait` returns immediately. If the consumer runs first, it sleeps until notified.

### Why std::unique_lock?

`wait()` needs to **unlock** the mutex while sleeping (so the producer can get in) and **relock** it when waking up. `std::scoped_lock` can't do that; `std::unique_lock` can. That's why condition variables always use `std::unique_lock`.

### Always wait with a condition

Always use the version of `wait` that takes a condition (the lambda). Two reasons:

- **Spurious wakeups.** A waiting thread is allowed to wake up even if nobody notified it. The condition check sends it back to sleep if nothing really changed.
- **Lost notifications.** If the producer notifies *before* the consumer starts waiting, a plain `wait()` would sleep forever. With a condition, the consumer sees that `ready` is already `true` and doesn't wait at all.

### A simple work queue

Here's the classic pattern: one thread produces jobs, another consumes them.

```cpp
#include <condition_variable>
#include <iostream>
#include <mutex>
#include <queue>
#include <thread>

std::queue<int> jobs;
std::mutex m;
std::condition_variable cv;
bool finished = false;

void producer()
{
    for (int i = 1; i <= 5; ++i)
    {
        {
            std::scoped_lock lock(m);
            jobs.push(i);
        }
        cv.notify_one();
    }
    {
        std::scoped_lock lock(m);
        finished = true;
    }
    cv.notify_one();
}

void consumer()
{
    while (true)
    {
        std::unique_lock lock(m);
        cv.wait(lock, [] { return !jobs.empty() || finished; });

        if (jobs.empty())   // finished and nothing left to do
            break;

        int job = jobs.front();
        jobs.pop();
        lock.unlock();      // don't hold the lock while working

        std::cout << "processing job " << job << '\n';
    }
}

int main()
{
    std::jthread c(consumer);
    std::jthread p(producer);
}
```

### Waiting with a timeout

Sometimes you don't want to wait forever. `wait_for` gives up after a duration and returns `false` if the condition still isn't true:

```cpp
#include <chrono>
#include <condition_variable>
#include <iostream>
#include <mutex>

std::mutex m;
std::condition_variable cv;
bool ready = false;

int main()
{
    using namespace std::chrono_literals;

    std::unique_lock lock(m);
    if (cv.wait_for(lock, 200ms, [] { return ready; }))
        std::cout << "ready!\n";
    else
        std::cout << "timed out\n";   // nobody set ready within 200 ms
}
```

### notify_one or notify_all?

- **`notify_one()`** when any one waiting thread can handle the change (one new job in the queue).
- **`notify_all()`** when every waiting thread needs to react (shutting down, a "start" signal for everyone).

### Why not just loop until ready?

You may be tempted to write a **busy wait**:

```cpp
while (!ready) { }   // spin, spin, spin...
```

This burns 100% of a CPU core doing nothing. And if `ready` is a plain `bool`, it's also a data race: the compiler may even read it once and loop forever. A condition variable puts the thread to sleep until there's actually a reason to wake up.

> 💡 C++20 also added `wait()` and `notify_one()` directly on `std::atomic`, for simple "wait until this value changes" cases without a mutex.

## 10. Cancellation with std::stop_token

How do you stop a thread that's running a loop? You **can't** (and shouldn't) kill a thread from outside: it might be holding a lock, halfway through writing a file, or owning memory. Forcibly killing it would leave everything in a broken state.

Instead, C++ uses **cooperative cancellation**: you **ask** the thread to stop, and the thread checks regularly whether it has been asked, then finishes cleanly (and runs all its destructors, so RAII cleanup works).

C++20 standardized this with three types from `<stop_token>`:

| Type | Role |
|---|---|
| `std::stop_source` | **sends** the stop request |
| `std::stop_token` | **receives** it: `stop_requested()` tells you if a stop was asked for |
| `std::stop_callback` | runs a function when a stop is requested |

### std::jthread has it built in

If the function you give a `std::jthread` takes a `std::stop_token` as its **first parameter**, the `jthread` passes one in automatically:

```cpp
#include <chrono>
#include <iostream>
#include <thread>

void worker(std::stop_token st)
{
    while (!st.stop_requested())   // check regularly
    {
        std::cout << "working...\n";
        std::this_thread::sleep_for(std::chrono::milliseconds(100));
    }
    std::cout << "stopping gracefully\n";
}

int main()
{
    std::jthread t(worker);
    std::this_thread::sleep_for(std::chrono::milliseconds(350));
    t.request_stop();   // ask politely
}                       // then join (which also happens automatically)
```

Even better: **the `jthread` destructor calls `request_stop()` before joining**. So when a `jthread` goes out of scope, a cooperative worker is told to stop and then waited for. That's structured threading: the thread can't outlive its scope, and it gets a clean chance to finish.

Compare that with the atomic flag from section 7: same idea, but standardized, built into the thread, and impossible to forget.

### Waking up a sleeping thread

What if the thread is **waiting** on a condition variable when the stop request arrives? It would sleep until someone notifies it. `std::condition_variable_any` accepts a stop token, and wakes up immediately when a stop is requested:

```cpp
#include <chrono>
#include <condition_variable>
#include <iostream>
#include <mutex>
#include <queue>
#include <thread>

std::mutex m;
std::condition_variable_any cv;
std::queue<int> jobs;

void worker(std::stop_token st)
{
    while (true)
    {
        std::unique_lock lock(m);
        // Wakes up when there's a job OR when a stop is requested.
        if (!cv.wait(lock, st, [] { return !jobs.empty(); }))
            break;   // returned false: stop was requested and no job is waiting

        int job = jobs.front();
        jobs.pop();
        lock.unlock();
        std::cout << "job " << job << '\n';
    }
    std::cout << "worker shut down\n";
}

int main()
{
    std::jthread t(worker);
    {
        std::scoped_lock lock(m);
        jobs.push(1);
        jobs.push(2);
    }
    cv.notify_one();
    std::this_thread::sleep_for(std::chrono::milliseconds(50));
}   // jthread destructor: request_stop() wakes the waiting worker, then join()
```

The rule: **every blocking wait in a cancellable thread should be interruptible**. Otherwise a stop request can't reach a thread that's asleep, and your program hangs on shutdown.

## 11. The memory model in five minutes

You don't need the full details of the **C++ memory model** to write correct threaded code, but one idea is essential.

### Without synchronization, threads may not see each other's writes

Modern CPUs and compilers reorder and cache memory operations to go faster. Within one thread, you never notice. But **another thread** might see writes late, or in a different order than you wrote them, unless something forces an ordering.

That "something" is **synchronization**. These all create ordering between threads:

- locking and unlocking a mutex,
- waiting on and notifying a condition variable,
- atomic operations,
- starting a thread and joining it.

The official term is **happens-before**: if A *happens-before* B, then everything A did is visible to B. Synchronization is how you create happens-before relationships.

> **The key rule:** if threads share data and at least one writes, there must be synchronization between them. Otherwise there's no guarantee of what the other thread sees.

### Memory orders, briefly

Atomic operations take an optional **memory order** that says how strongly they order *other* memory operations around them:

| Memory order | Meaning | Use |
|---|---|---|
| `memory_order_seq_cst` | the default; strongest and easiest to reason about | **use this** unless you have a measured reason not to |
| `acquire` / `release` | pairs up: a `release` store "publishes" earlier writes; an `acquire` load that sees it can then see them | handing data from one thread to another |
| `memory_order_relaxed` | only the atomic itself is safe; no ordering of anything else | simple statistics counters |

Here's the classic "message passing" pattern with acquire/release:

```cpp
#include <atomic>
#include <cassert>
#include <thread>

int data = 0;                       // a normal, non-atomic variable
std::atomic<bool> ready{false};

void producer()
{
    data = 42;                                       // 1. write the data
    ready.store(true, std::memory_order_release);    // 2. publish it
}

void consumer()
{
    while (!ready.load(std::memory_order_acquire))   // 3. wait until published
        std::this_thread::yield();
    assert(data == 42);                              // 4. guaranteed to see 42
}

int main()
{
    std::jthread c(consumer);
    std::jthread p(producer);
}
```

The `release` store and the `acquire` load that reads `true` create a happens-before link, so the write to `data` is guaranteed to be visible in step 4.

For beginners, the best advice is simple: **use mutexes and the default atomic operations**. They're sequentially consistent, which means everything behaves as if all threads took turns in one single order. Weaker orderings are an expert optimization.

## 12. Deadlocks and other pitfalls

### Deadlock: waiting for each other forever

A **deadlock** happens when two threads each hold something the other one needs:

```cpp
#include <mutex>

std::mutex m1, m2;

void f()
{
    std::lock_guard lock1(m1);   // f holds m1...
    std::lock_guard lock2(m2);   // ...and waits for m2
}

void g()
{
    std::lock_guard lock1(m2);   // g holds m2...
    std::lock_guard lock2(m1);   // ...and waits for m1
}

int main() { f(); g(); }   // run one after the other here, so this demo doesn't hang
```

Run `f` and `g` on two threads at the same time, and it can happen that `f` locks `m1` and `g` locks `m2` at the same moment. Now each waits for the other, forever. The program just freezes.

Two fixes:

1. **Always lock mutexes in the same order** everywhere in your program (for example, always `m1` before `m2`).
2. **Lock them together** with `std::scoped_lock lock(m1, m2);`, which avoids deadlock automatically, whatever order you list them in.

Also: never call unknown code (callbacks, virtual functions) while holding a lock. You can't know what locks it might take.

### Other pitfalls

- **Forgetting to join** a `std::thread`: `std::terminate()`. Use `std::jthread`.
- **Detached threads using dead objects**: undefined behavior. Don't detach; or make sure the thread owns everything it uses (capture by value, move ownership in).
- **Lambdas capturing locals by reference** in a thread that outlives them: same problem. Ask: *"will this thread outlive what it captured?"*
- **Busy waiting**: wastes CPU and is often a data race. Use condition variables or atomic `wait`.
- **Ignoring cancellation**: a thread that never checks its stop token keeps running and blocks shutdown.
- **Blocking without a way to be woken**: a stop request can't reach a thread stuck in a plain `wait()` or a blocking call. Use interruptible waits.
- **Too many threads**: creating thousands of threads costs memory and makes the system spend its time switching between them. For many small tasks, use a fixed set of worker threads (a **thread pool**) that take jobs from a queue.

## 13. Choosing the right tool

| I need to... | Use |
|---|---|
| Run something in parallel and wait for it | `std::jthread` (or `std::thread` + `join()`) |
| Stop a background thread cleanly | `std::jthread` + `std::stop_token` |
| Protect several related values | `std::mutex` + `std::scoped_lock` |
| Lock two or more mutexes at once | `std::scoped_lock lock(m1, m2);` |
| Wait until something happens | `std::condition_variable` (+ `std::unique_lock`) |
| Wait, but also be cancellable | `std::condition_variable_any` with a `std::stop_token` |
| Share a single counter or flag | `std::atomic<T>` |
| Avoid all these problems | don't share: give each thread its own data, combine at the end |

### Quick comparisons

- **`std::thread` vs. `std::jthread`**: `jthread` joins automatically and supports stop tokens. Prefer it whenever you have C++20.
- **`std::mutex` vs. `std::atomic`**: atomic for one simple value; mutex when several values must stay consistent together.
- **`std::lock_guard` vs. `std::scoped_lock`**: same for one mutex; only `scoped_lock` can safely lock several. `scoped_lock` is the modern default.
- **Condition variable vs. busy waiting**: condition variables sleep until there's a reason to wake up; busy waiting burns CPU.

> 💡 The standard library also has higher-level tools you'll want to explore next: `std::async` and `std::future` for "run this and give me the result later", and C++20's `std::latch`, `std::barrier` and `std::counting_semaphore`.

## 14. Common mistakes

| Mistake | Why it hurts | Do this instead |
|---|---|---|
| Two threads writing a plain variable | Data race: undefined behavior | `std::mutex` or `std::atomic` |
| Manual `lock()` / `unlock()` | An exception or early return leaves it locked | `std::scoped_lock` (RAII) |
| Forgetting `join()` | `std::terminate()` | `std::jthread` |
| `detach()` | The thread may use destroyed objects | Keep threads joinable, prefer `std::jthread` |
| Capturing locals by reference in a thread | Dangling references | Capture by value or move ownership in |
| `sleep_for` to "fix" timing | Hides the race; it comes back under load | Condition variables or other real synchronization |
| `wait()` without a condition | Spurious wakeups, lost notifications | `cv.wait(lock, [] { return ready; });` |
| Busy-wait loops | Wastes CPU, often a data race | Condition variable or `atomic::wait` |
| Assuming atomics make a sequence safe | Check-then-act is still a race | Mutex around the whole operation, or `compare_exchange` |
| Locking mutexes in different orders | Deadlock | One consistent order, or `std::scoped_lock(m1, m2)` |
| Long work while holding a lock | Other threads wait, everything slows down | Keep critical sections short |
| A worker that never checks for stop | Hangs on shutdown | Check `stop_requested()`; interruptible waits |
| One thread per tiny task | Overhead dominates | A thread pool with a job queue |
| Weak memory orders "for speed" | Subtle visibility bugs | Default (`seq_cst`) unless measured and understood |

## 15. Cheat sheet

- **Thread** = an independent path of execution that **shares memory** with the others.
- **`std::thread`** must be `join()`ed (or detached) before destruction. **`std::jthread`** (C++20) joins automatically: prefer it.
- **Data race** = shared memory, at least one writer, no synchronization → undefined behavior.
- **Race condition** = the result depends on timing. Can happen even without a data race (check-then-act).
- **`std::mutex`** + **`std::scoped_lock`**: one thread at a time in the critical section. Keep it short.
- **`std::atomic<T>`**: indivisible operations on one value. Not enough for multi-step logic.
- **`std::condition_variable`**: sleep until notified. Always `wait(lock, condition)` with a `std::unique_lock`.
- **Cancellation** is cooperative: `std::stop_token`, `request_stop()`, `stop_requested()`. `jthread` requests stop on destruction.
- **Memory model**: without synchronization, other threads may not see your writes. Mutexes, condition variables and atomics create happens-before.
- **Deadlock**: lock in a consistent order, or lock together with `std::scoped_lock`.
- **The best synchronization is no sharing.**

## Conclusion

Threads are one of the most powerful tools in C++, and one of the easiest to misuse. Starting a thread takes one line. Making sure it doesn't corrupt shared data, deadlock, outlive its data or refuse to shut down takes discipline.

The good news is that modern C++ gives you tools that encode that discipline for you. `std::jthread` ties a thread's lifetime to a scope. `std::scoped_lock` makes it impossible to forget an unlock, and avoids deadlocks when locking several mutexes. Condition variables replace guesswork with real waiting. Stop tokens give every thread a clean way to finish. And atomics make simple shared values safe without locks.

But tools only help if the design is simple. Share as little as possible. Synchronize explicitly where you must. Keep thread interactions small and visible. In short: write concurrent code that is **simple, structured and explicitly synchronized**, rather than clever.

**Try it yourself:** run the broken counter from the introduction ten times and write down the results. Then fix it three ways: with a `std::mutex`, with a `std::atomic<int>`, and by giving each thread its *own* local counter that you add together after joining. Time all three with `std::chrono::steady_clock`. The fastest one may surprise you.

---

*If you found this useful, share it with someone who's still calling `detach()`. Earlier in this series: [RAII in C++](/blog/raii-cpp) (the idea behind `std::scoped_lock` and `std::jthread`), [C++ Lambdas](/blog/lambdas-cpp) (and why capturing by reference in a thread is dangerous) and [Time and Random Numbers](/blog/time-random-cpp).*

### Further reading

- [Concurrency support library on cppreference](https://en.cppreference.com/w/cpp/thread)
- [std::jthread on cppreference](https://en.cppreference.com/w/cpp/thread/jthread)
- [std::condition_variable on cppreference](https://en.cppreference.com/w/cpp/thread/condition_variable)
- [Memory model on cppreference](https://en.cppreference.com/w/cpp/language/memory_model)
- [C++ Core Guidelines: Concurrency and parallelism](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#S-concurrency)
- *C++ Concurrency in Action*, 2nd edition, by Anthony Williams (the standard book on the topic)
