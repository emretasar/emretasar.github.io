---
title: "Concurrency in C++ for Beginners: Threads, Thread Pools, Event Loops and Coroutines Explained"
description: "A plain-language guide to C++ concurrency: processes, threads, scheduling, blocking vs. non-blocking I/O, sync vs. async, and the three tools that tie it all together (thread pools, event loops and coroutines) with compilable Asio examples."
publishedAt: 2026-12-18
tags: [cpp, modern-cpp, concurrency, asio, coroutines, multithreading]
draft: false
---

# Concurrency in C++ for Beginners: Threads, Thread Pools, Event Loops and Coroutines Explained

> **TL;DR:** Your program spends most of its time either *computing* or *waiting*. Threads let the OS run code on several CPU cores, but they are expensive to create and to switch between. A **thread pool** reuses a few threads for many CPU jobs. An **event loop** lets one thread juggle thousands of waits by using non-blocking I/O. **Coroutines** let you write that event-loop code as if it were simple, step-by-step code. In C++, the Asio library gives you all three.

If you have ever watched a conference talk on concurrency, you know the feeling. Within ten minutes the speaker has said *preemption*, *context switch*, *event loop*, *non-blocking*, *user space* and *coroutine*, and everyone in the room seems to nod along.

The problem is that these words are usually explained one at a time, while their real meaning comes from how they relate to each other. A thread pool only makes sense once you know what a context switch costs. An event loop only makes sense once you know what blocking means. A coroutine only makes sense once you've seen the callback code it replaces.

So this post builds the picture from the bottom up. First the foundation (who runs your code, and how the CPU is shared). Then the core problem (waiting). Then the three tools that solve it: **thread pools**, **event loops** and **coroutines**, with real code using the C++ **Asio** library.

## Contents

1. [Kernel space and user space](#1-kernel-space-and-user-space)
2. [Process and thread](#2-process-and-thread)
3. [How the OS shares the CPU: scheduling, preemption, context switching](#3-how-the-os-shares-the-cpu-scheduling-preemption-context-switching)
4. [I/O operations: the waiting problem](#4-io-operations-the-waiting-problem)
5. [Blocking vs. non-blocking](#5-blocking-vs-non-blocking)
6. [Sync vs. async](#6-sync-vs-async)
7. [Concurrency vs. parallelism](#7-concurrency-vs-parallelism)
8. [A quick word about Asio](#8-a-quick-word-about-asio)
9. [Tool 1: the thread pool](#9-tool-1-the-thread-pool)
10. [Tool 2: the event loop](#10-tool-2-the-event-loop)
11. [Tool 3: coroutines](#11-tool-3-coroutines)
12. [Putting it all together](#12-putting-it-all-together)
13. [Common mistakes](#13-common-mistakes)
14. [Cheat sheet](#14-cheat-sheet)

## 1. Kernel space and user space

Your computer runs two very different kinds of code.

- **Kernel space** is where the operating system's core (the *kernel*) runs. It has full control: it talks to the hardware, manages memory, and decides which program runs when.
- **User space** is where your programs run. Code here has limited rights. It can't touch the disk, the network card or another program's memory directly.

When your program needs something only the kernel can do (read a file, send data over the network, create a thread, sleep), it makes a **system call**. Think of it as walking up to a service counter: you hand over a request, the kernel does the work, and you get the result back.

Why does this matter for concurrency? Because **crossing that counter costs time.** Every system call means switching the CPU into a privileged mode and back. Anything that can be done purely in user space, without asking the kernel, tends to be much cheaper. Keep that in mind: it's the main reason coroutines are so cheap (section 11).

## 2. Process and thread

### Process

A **process** is a running program. When you double-click an app, the OS creates a process for it, and gives it:

- its **own memory space** (no other process can see it),
- its own open files, network connections and other resources,
- at least one thread to actually run the code.

Processes are **isolated**. If one crashes, the others are fine. That's why modern browsers run each tab as a separate process: one broken web page can't take down the whole browser. The price is that processes are heavy to create, and talking between them needs special mechanisms (pipes, sockets, shared memory).

### Thread

A **thread** is a single path of execution *inside* a process. It has its own stack and its own position in the code, but it **shares memory** with every other thread in the same process.

An analogy: a process is a kitchen. Threads are the cooks working in it. They all use the same fridge and the same counters (shared memory). That makes teamwork easy, but if two cooks grab the same knife at the same time, you've got a problem. In code that problem is called a **data race**, and you prevent it with `std::mutex`, `std::atomic`, or by designing tasks so they don't touch the same data.

In C++ you create a thread with `std::thread`, or better, `std::jthread` (C++20), which joins automatically in its destructor (RAII again):

```cpp
#include <iostream>
#include <thread>
#include <vector>

int main()
{
    std::vector<int> results(4, 0);          // shared memory: every thread sees it
    std::vector<std::jthread> workers;

    for (int i = 0; i < 4; ++i)
    {
        workers.emplace_back([&results, i] {
            results[i] = i * i;              // each thread writes its own slot: no data race
        });
    }

    workers.clear();                         // jthread joins in its destructor (RAII)

    for (int r : results)
        std::cout << r << ' ';
    std::cout << '\n';
}
```

Each thread writes to its *own* slot of the vector, so they never touch the same data and no mutex is needed.

| | Process | Thread |
|---|---|---|
| What it is | A running program | A path of execution inside a process |
| Memory | Own, isolated | Shared with other threads of the process |
| Cost to create | High | Medium |
| If it crashes | Others survive | The whole process goes down |
| Communication | Pipes, sockets (harder) | Shared variables (easy, but needs care) |
| Use when | You need isolation and safety | You need several tasks working on the same data |

## 3. How the OS shares the CPU: scheduling, preemption, context switching

Your laptop might have 8 CPU cores, but right now it's probably running thousands of threads. How?

### Scheduling

The OS **scheduler** is the part of the kernel that decides **which thread runs on which core, and for how long**. It keeps a list of threads that are ready to run, and hands out short slices of CPU time (typically a few milliseconds each). Threads that are waiting for something (a file, a timer, a network packet) are taken off the ready list until their event arrives, so they cost no CPU while they wait.

### Preemption

**Preemption** means the scheduler can **forcibly pause** a running thread, even if it's in the middle of something, to give the core to another thread. The thread has no say in it. It usually happens when the thread's time slice runs out, or when a more important thread becomes ready.

This is what keeps your system responsive: a thread stuck in an infinite loop can't freeze the whole machine, because the scheduler will take the CPU away from it.

The opposite is **cooperative** multitasking: a task runs until it *voluntarily* says "I'm done for now, someone else can go." It's simpler and cheaper, but one badly written task can hog everything. Keep this word in mind too: coroutines and event loops are cooperative.

### Context switching

When the CPU stops running one thread and starts running another, it performs a **context switch**: it saves the current thread's state (its registers, its position in the code, its stack pointer) and loads the next thread's state.

That sounds quick, and each switch is only a few microseconds. But it isn't free:

- it involves the kernel,
- the new thread's data probably isn't in the CPU cache yet, so it runs slowly for a while ("cold cache"),
- with thousands of threads, the CPU can spend a real chunk of its time just switching instead of doing useful work.

### How they fit together

- **Scheduling** decides *who* runs next.
- **Preemption** is *how* the current runner gets interrupted.
- **Context switching** is the *mechanical work* of swapping one for the other.

The cost of context switches is one of the big reasons the tools in sections 9–11 exist.

## 4. I/O operations: the waiting problem

**I/O** means *Input/Output*: anything that moves data between your program and the outside world. Reading a file, writing to disk, a network request, a database query, keyboard input.

The key fact about I/O: **it is unbelievably slow compared to the CPU.** Here are rough numbers, scaled so that one CPU instruction takes one second:

| Operation | Real time | If one CPU instruction took 1 second |
|---|---|---|
| CPU instruction | ~0.3 ns | 1 second |
| Read from RAM | ~100 ns | ~5 minutes |
| Read from SSD | ~100 µs | ~4 days |
| Network round trip in the same city | ~5 ms | ~6 months |
| Network round trip across the world | ~150 ms | ~15 years |

So programs split into two broad kinds of work:

- **CPU-bound** work: the program is busy calculating (image processing, compression, physics). Faster CPU or more cores = faster program.
- **I/O-bound** work: the program mostly waits (web servers, chat apps, database clients). The CPU is idle most of the time. What matters is *how you wait*.

Hold on to this distinction. It decides which tool you pick at the end.

## 5. Blocking vs. non-blocking

These two words describe **what a single function call does while the work isn't finished yet.**

- A **blocking** call doesn't return until the work is done. `std::this_thread::sleep_for(1s)` blocks for a second. A plain socket `read()` blocks until data arrives. While blocked, your thread sits there doing nothing (the OS parks it, which costs no CPU, but the thread can't do anything else either).
- A **non-blocking** call returns **immediately**. Either the work is done, or it tells you "not ready yet" and lets you come back later. Your thread is free to do other things in the meantime.

Here's the difference with Asio. The first half blocks; the second half starts a timer, returns at once, and lets something else (the event loop, `io.run()`) call us back when the time is up:

```cpp
#include <asio.hpp>
#include <chrono>
#include <iostream>
#include <thread>

using namespace std::chrono_literals;

int main()
{
    // Blocking: the thread does nothing for 1 second.
    std::this_thread::sleep_for(1s);
    std::cout << "blocking sleep finished\n";

    // Non-blocking: async_wait returns immediately and registers a handler.
    asio::io_context io;
    asio::steady_timer timer(io, 1s);

    timer.async_wait([](const asio::error_code& ec) {
        if (!ec)
            std::cout << "timer fired\n";
    });

    std::cout << "async_wait returned straight away\n";
    io.run();   // the event loop: waits for events and runs their handlers
}
```

Output:

```text
blocking sleep finished
async_wait returned straight away
timer fired
```

Notice that `"async_wait returned straight away"` prints *before* `"timer fired"`. The call didn't wait.

**When to use which?**

- **Blocking** is simple to write and read. It's perfectly fine for small programs, command-line tools, or a few tasks each with its own thread.
- **Non-blocking** wins when one thread has to handle *many* things that wait, like a server with 10,000 open connections. Blocking there would mean 10,000 threads, and you've seen what that does to context switching.

## 6. Sync vs. async

These sound like the same thing as blocking/non-blocking, and they are closely related, but they describe a different level.

- **Synchronous (sync):** you start a task and **wait for its result** before moving on. Code runs top to bottom, one step at a time. `int x = compute();` means nothing else happens in this flow until `compute()` returns.
- **Asynchronous (async):** you start a task and **carry on with other work**. The result arrives later, through a *callback*, a *future*, or `co_await`.

The simplest async tool in standard C++ is `std::async`:

```cpp
#include <chrono>
#include <future>
#include <iostream>
#include <thread>

int slow_compute()
{
    std::this_thread::sleep_for(std::chrono::seconds(1));
    return 42;
}

int main()
{
    // Synchronous: wait right here for the answer.
    int a = slow_compute();
    std::cout << "sync result: " << a << '\n';

    // Asynchronous: start the work, keep going, collect the result later.
    std::future<int> f = std::async(std::launch::async, slow_compute);
    std::cout << "doing other work while slow_compute runs...\n";
    std::cout << "async result: " << f.get() << '\n';   // get() blocks only if not ready yet
}
```

**The difference from blocking/non-blocking:**

- *Blocking/non-blocking* is about **one call**: does this function make my thread wait?
- *Sync/async* is about **the shape of your program**: do I wait for results in order, or do I get them later and react?

Async programs are usually *built from* non-blocking calls. And async does **not** automatically mean "a new thread". `std::async` above happens to use one, but an event loop can run thousands of async operations on a single thread, as you'll see.

**One-line summary:** sync means *"I'll wait for the answer"*, async means *"tell me when it's ready."*

## 7. Concurrency vs. parallelism

This is the most famous pair in the whole topic, and it's simpler than it sounds.

- **Concurrency** is about **dealing with** many tasks at once. Tasks are in progress at the same time, but they may take turns. It works even on a single CPU core.
- **Parallelism** is about **doing** many tasks at the exact same instant, on multiple cores.

The kitchen analogy:

- **Concurrency:** one chef cooking three dishes. Put the pasta water on, chop vegetables while it heats, stir the sauce while the pasta cooks. Three dishes progress together, but only one pair of hands is working at any moment.
- **Parallelism:** three chefs, each cooking one dish at the same time.

Parallelism is a *kind* of concurrency (three chefs are certainly dealing with three dishes at once), but concurrency doesn't need parallelism.

| | Concurrency | Parallelism |
|---|---|---|
| Idea | Structure: juggle many tasks | Execution: run many tasks simultaneously |
| Needs multiple cores? | No | Yes |
| Helps most with | I/O-bound work (lots of waiting) | CPU-bound work (lots of computing) |
| Typical tools | Event loop, coroutines, async I/O | Thread pool, `std::execution::par` |

Now we have all the vocabulary. Time for the tools.

## 8. A quick word about Asio

**Asio** is the most widely used C++ library for asynchronous I/O and concurrency. It comes in two flavours with the same API:

- **Standalone Asio**: `#include <asio.hpp>`, namespace `asio::`.
- **Boost.Asio**: `#include <boost/asio.hpp>`, namespace `boost::asio::`.

Asio's design has also heavily influenced the C++ standardization work on networking and executors, so the ideas you learn here will carry over.

All examples below use standalone Asio and C++20. They were compiled and run with GCC 13 and Asio 1.39:

```bash
g++ -std=c++20 -I/path/to/asio/include example.cpp -o example -pthread
```

Two Asio terms you'll see everywhere:

- **`io_context`**: Asio's event loop (section 10).
- **Handler** (or *completion handler*): the function Asio calls when an operation finishes. Usually a lambda.

## 9. Tool 1: the thread pool

### The problem it solves

Say you have 10,000 small CPU jobs. The naïve approach is one `std::thread` per job. That goes badly:

- **Creating and destroying a thread is expensive** (system calls, allocating a stack, kernel bookkeeping), often more expensive than a small job itself.
- **10,000 threads on 8 cores** means the scheduler constantly preempts and context-switches between them. Lots of switching, cold caches, little real progress.

### The idea

A **thread pool** is a fixed group of threads that are created **once** and **reused**, plus a **queue of tasks**. You drop tasks into the queue; whichever worker thread is free picks up the next one.

```text
   your code
      │  post(task)
      ▼
 ┌─────────────────────────┐
 │  task queue: T5 T6 T7 … │
 └─────────────────────────┘
      │       │       │
      ▼       ▼       ▼
  worker1  worker2  worker3   ← created once, reused forever
```

Think of a restaurant with four permanent cooks and a ticket rail. Orders (tasks) are pinned on the rail; a free cook takes the next ticket. You don't hire a new cook for every order.

For CPU-bound work, the right size is usually **about one thread per CPU core** (`std::thread::hardware_concurrency()`). More threads than cores just adds context switching; they can't all run at once anyway.

### With Asio: `asio::thread_pool`

```cpp
#include <asio.hpp>
#include <atomic>
#include <iostream>
#include <thread>

int main()
{
    // One thread per CPU core is a good default for CPU-bound work.
    asio::thread_pool pool(std::thread::hardware_concurrency());

    std::atomic<long long> total{0};

    for (int task = 0; task < 100; ++task)
    {
        asio::post(pool, [task, &total] {
            long long sum = 0;
            for (int i = 0; i < 1'000'000; ++i)    // some CPU work
                sum += (i % 7) * task;
            total += sum;                           // atomic: safe from many threads
        });
    }

    pool.join();   // wait until every queued task has finished
    std::cout << "total = " << total << '\n';
}
```

- `asio::post(pool, task)` puts the task in the queue and returns immediately.
- `pool.join()` waits until every task is done.
- Tasks run in parallel on different threads, so shared data must be protected. Here `std::atomic` makes `total += sum` safe.

### Strands: order without mutexes

Sometimes several tasks touch the same data, and you don't want to sprinkle mutexes everywhere. Asio's answer is a **strand**: a lane through the pool where **tasks never run at the same time** and run in the order they were posted. Different strands can still run in parallel with each other.

```cpp
#include <asio.hpp>
#include <iostream>
#include <thread>
#include <vector>

int main()
{
    asio::thread_pool pool(4);
    auto strand = asio::make_strand(pool);   // handlers on a strand never run at the same time

    std::vector<int> log;                    // not thread-safe on its own
    for (int i = 0; i < 1000; ++i)
        asio::post(strand, [&log, i] { log.push_back(i); });

    pool.join();
    std::cout << "entries: " << log.size() << '\n';   // always 1000, no mutex needed
}
```

`std::vector` isn't thread-safe, but because every `push_back` goes through the same strand, only one runs at a time. It's like assigning all orders for table 7 to a single cook.

### When to use a thread pool

- **Yes:** many independent CPU-bound tasks (image tiles, file hashing, simulation steps), or handing a heavy job off so another thread (like a UI thread or an event loop) stays responsive.
- **Careful:** if your tasks *block* on I/O, the pool's few threads sit idle while waiting, and new tasks pile up in the queue. For lots of I/O, you want the next tool.

## 10. Tool 2: the event loop

### The problem it solves

Imagine a chat server with 10,000 connected users. Most of them are silent most of the time. With blocking I/O you'd need one thread per user, each sleeping in `read()`. That's 10,000 threads that mostly do nothing, each with its own stack, and context switches whenever anyone types.

### The idea

An **event loop** flips it around: **one thread** waits for *any* of many things to become ready, handles whatever is ready, and goes back to waiting.

```text
loop forever:
    wait until at least one event is ready   (data arrived, timer expired, client connected…)
    for each ready event:
        run its handler                      (a short, non-blocking function)
```

This works because of **non-blocking I/O** plus special OS facilities that can watch thousands of sockets at once and report which ones are ready: `epoll` on Linux, `kqueue` on macOS, IOCP on Windows. The single "wait" step is one system call covering everything.

The restaurant analogy: one waiter serving twenty tables. The waiter doesn't stand at table 1 until they finish eating. They take an order, hand it to the kitchen, check which table is waving, serve it, and so on. One person, many tables, nobody ignored.

Event loops are everywhere: Node.js is built on one, every GUI framework has one (that's why a GUI freezes when you do heavy work on the main thread), and in C++ Asio's `io_context` is one.

### With Asio: `io_context`

Here one thread waits on three timers at once:

```cpp
#include <asio.hpp>
#include <chrono>
#include <iostream>

using namespace std::chrono_literals;

int main()
{
    asio::io_context io;   // one event loop

    asio::steady_timer t1(io, 3s);
    asio::steady_timer t2(io, 1s);
    asio::steady_timer t3(io, 2s);

    auto start = std::chrono::steady_clock::now();
    auto report = [start](const char* name) {
        return [start, name](const asio::error_code&) {
            auto ms = std::chrono::duration_cast<std::chrono::milliseconds>(
                std::chrono::steady_clock::now() - start);
            std::cout << name << " fired after " << ms.count() << " ms\n";
        };
    };

    t1.async_wait(report("t1 (3s)"));
    t2.async_wait(report("t2 (1s)"));
    t3.async_wait(report("t3 (2s)"));

    io.run();   // one thread, three waits, about 3 seconds in total (not 6)
}
```

Output:

```text
t2 (1s) fired after 1000 ms
t3 (2s) fired after 2000 ms
t1 (3s) fired after 3000 ms
```

Three waits, one thread, **3 seconds in total, not 6**. The waits overlap. That's concurrency without parallelism.

`io.run()` *is* the event loop. It keeps running as long as there's pending work (timers, sockets, posted tasks), then returns.

### A real example: an echo server with callbacks

An echo server reads what a client sends and sends it right back. Here's the classic Asio callback version. One thread can serve any number of clients:

```cpp
#include <asio.hpp>
#include <array>
#include <iostream>
#include <memory>

using asio::ip::tcp;

class Session : public std::enable_shared_from_this<Session>
{
public:
    explicit Session(tcp::socket socket) : socket_(std::move(socket)) {}

    void start() { do_read(); }

private:
    void do_read()
    {
        auto self = shared_from_this();   // keep the session alive while we wait
        socket_.async_read_some(asio::buffer(data_),
            [this, self](asio::error_code ec, std::size_t n) {
                if (!ec)
                    do_write(n);
            });
    }

    void do_write(std::size_t n)
    {
        auto self = shared_from_this();
        asio::async_write(socket_, asio::buffer(data_, n),
            [this, self](asio::error_code ec, std::size_t) {
                if (!ec)
                    do_read();             // loop by starting the next read
            });
    }

    tcp::socket socket_;
    std::array<char, 1024> data_{};
};

void do_accept(tcp::acceptor& acceptor)
{
    acceptor.async_accept([&acceptor](asio::error_code ec, tcp::socket socket) {
        if (!ec)
            std::make_shared<Session>(std::move(socket))->start();
        do_accept(acceptor);               // accept the next client
    });
}

int main()
{
    asio::io_context io;
    tcp::acceptor acceptor(io, {tcp::v4(), 5555});
    do_accept(acceptor);
    std::cout << "echo server on port 5555\n";
    io.run();
}
```

It works well and scales to thousands of connections on one thread. But look at what it took:

- The logic "read, then write, then read again" is split across `do_read` and `do_write`, chained through callbacks.
- We need `shared_from_this()` so the `Session` object stays alive while operations are waiting. Forget it and you get a dangling `this`.
- Error handling is repeated in every callback.

This is what people call **callback hell**: simple step-by-step logic, chopped into pieces. Hold that thought.

### The golden rule: never block the loop

Because one thread runs every handler, **a handler that blocks freezes everything.** A 2-second `sleep_for` or heavy calculation inside a handler means no other client is served, no timer fires, for 2 seconds.

The fix is to combine the tools: the event loop handles I/O, a thread pool handles heavy CPU work, and the result is posted back to the loop:

```cpp
#include <asio.hpp>
#include <chrono>
#include <iostream>
#include <thread>

using namespace std::chrono_literals;

int main()
{
    asio::io_context io;           // the event loop (runs on the main thread)
    asio::thread_pool cpu_pool(2); // workers for heavy CPU jobs

    asio::steady_timer tick(io, 100ms);
    tick.async_wait([](const asio::error_code&) {
        std::cout << "tick handled on time\n";
    });

    // BAD:  std::this_thread::sleep_for(2s) inside a loop handler freezes every other handler.
    // GOOD: hand heavy work to the pool, then post the result back to the loop.
    asio::post(cpu_pool, [&io, work = asio::make_work_guard(io)] {
        std::this_thread::sleep_for(500ms);   // stand-in for heavy CPU work
        asio::post(io, [] { std::cout << "heavy result back on the loop\n"; });
    });   // 'work' keeps io.run() alive until this job is finished

    io.run();
    cpu_pool.join();
}
```

The `work` guard is a small detail worth understanding: `io.run()` returns as soon as it has nothing to do. The guard tells it "more work is coming," so it doesn't quit before the pool posts the result back. When the lambda finishes and the guard is destroyed, `run()` is allowed to return.

### Using all your cores: several threads on one loop

An event loop on one thread uses one core. To use more, you can call `io.run()` from several threads. Asio then works like a thread pool that also handles I/O events:

```cpp
#include <asio.hpp>
#include <iostream>
#include <syncstream>
#include <thread>
#include <vector>

int main()
{
    asio::io_context io;

    for (int i = 0; i < 8; ++i)
        asio::post(io, [i] {
            std::osyncstream(std::cout) << "task " << i << " ran on thread "
                                        << std::this_thread::get_id() << '\n';
        });

    std::vector<std::jthread> threads;
    for (unsigned i = 0; i < std::thread::hardware_concurrency(); ++i)
        threads.emplace_back([&io] { io.run(); });   // several threads share one loop
}   // jthreads join here; each run() returns when the queue is empty
```

Handlers now run in parallel, so shared data needs protection again, which is exactly what strands (section 9) are for.

### When to use an event loop

- **Yes:** many I/O-bound tasks: servers, clients with many connections, GUIs, anything that mostly waits.
- **No:** heavy CPU work inside handlers. Offload it to a thread pool.

## 11. Tool 3: coroutines

### The problem it solves

The event loop is efficient, but callback code is hard to read and easy to get wrong. What we really want is to write:

```text
loop:
    read some data
    write it back
```

…and still get the efficiency of an event loop. That's what coroutines give us.

### The idea

A **coroutine** is a function that can **pause itself in the middle and resume later**, right where it left off, with all its local variables intact.

In C++20, any function that uses one of these keywords is a coroutine:

- `co_await expr`: pause here until `expr` is ready, then continue.
- `co_yield value`: hand out a value and pause (used for generators).
- `co_return value`: finish the coroutine.

The important part: **pausing a coroutine is not blocking the thread.** When a coroutine hits `co_await` on a network read, it saves its state into a small heap object (the *coroutine frame*) and steps aside. The thread goes back to the event loop and runs other work. When the data arrives, the loop resumes the coroutine at the next line.

The analogy: you're reading a book, the doorbell rings, you put in a bookmark and go to the door. Later you open the book at the bookmark and carry on. The bookmark is the coroutine frame.

### Why they're cheap

Remember the earlier sections:

- A thread switch is done by the **kernel**, is **preemptive**, and costs a context switch.
- A coroutine switch happens entirely in **user space**, is **cooperative** (it only pauses at `co_await`), and is roughly as cheap as a function call.

So you can have hundreds of thousands of coroutines alive at once, where hundreds of thousands of threads would bring a machine to its knees.

One thing to be clear about: **a coroutine is not a thread**, and doesn't run "in the background" by itself. It always runs *on* some thread, usually driven by an event loop or thread pool. The C++20 standard gives you only the language keywords; the machinery that schedules coroutines comes from a library, such as Asio.

### With Asio: `awaitable`, `co_spawn`, `use_awaitable`

Two coroutines sharing one thread:

```cpp
#include <asio.hpp>
#include <chrono>
#include <iostream>

using namespace std::chrono_literals;

asio::awaitable<void> worker(const char* name, std::chrono::milliseconds step)
{
    asio::steady_timer timer(co_await asio::this_coro::executor);
    for (int i = 1; i <= 3; ++i)
    {
        timer.expires_after(step);
        co_await timer.async_wait(asio::use_awaitable);   // pauses this coroutine only
        std::cout << name << " step " << i << '\n';
    }
}

int main()
{
    asio::io_context io;   // a single thread runs both coroutines
    asio::co_spawn(io, worker("fast", 100ms), asio::detached);
    asio::co_spawn(io, worker("slow", 250ms), asio::detached);
    io.run();
}
```

Output:

```text
fast step 1
fast step 2
slow step 1
fast step 3
slow step 2
slow step 3
```

Each `worker` reads like a plain loop with a sleep in it, but no thread ever sleeps. Both run on the single `io.run()` thread, interleaving at each `co_await`.

- `asio::awaitable<T>` is the return type of an Asio coroutine that produces a `T`.
- `asio::co_spawn(executor, coroutine, asio::detached)` starts a coroutine on the event loop. `detached` means "I don't need its result."
- `asio::use_awaitable` tells an async operation "deliver your result to `co_await`" instead of to a callback.

### The echo server again, as a coroutine

Here's the same server from section 10, rewritten with coroutines:

```cpp
#include <asio.hpp>
#include <array>
#include <iostream>

using asio::ip::tcp;
using asio::awaitable;
using asio::use_awaitable;

awaitable<void> echo(tcp::socket socket)
{
    try
    {
        std::array<char, 1024> data{};
        for (;;)
        {
            std::size_t n = co_await socket.async_read_some(asio::buffer(data), use_awaitable);
            co_await asio::async_write(socket, asio::buffer(data, n), use_awaitable);
        }
    }
    catch (const std::exception&)
    {
        // client disconnected: the coroutine simply ends
    }
}

awaitable<void> listener(unsigned short port)
{
    auto executor = co_await asio::this_coro::executor;
    tcp::acceptor acceptor(executor, {tcp::v4(), port});

    for (;;)
    {
        tcp::socket socket = co_await acceptor.async_accept(use_awaitable);
        asio::co_spawn(executor, echo(std::move(socket)), asio::detached);
    }
}

int main()
{
    asio::io_context io;
    asio::co_spawn(io, listener(5556), asio::detached);
    std::cout << "echo server on port 5556\n";
    io.run();
}
```

Compare it with the callback version:

- The read–write loop is an actual `for (;;)` loop. You read the logic top to bottom.
- No `shared_from_this()`. The socket and buffer are ordinary local variables, kept alive in the coroutine frame for as long as the coroutine runs.
- Errors become exceptions, handled in one `try`/`catch`.
- Same efficiency: still one thread, still an event loop underneath, still non-blocking I/O.

This is why coroutines are described as letting you **write async code that looks sync**.

### When to use coroutines

- **Yes:** any async I/O code with more than one step (read → process → write, connect → handshake → request), where callbacks would get tangled.
- **Not a speed-up for CPU work.** A coroutine doing a long calculation without any `co_await` holds the thread just like a regular function. Coroutines make *waiting* cheap, not computing faster.

## 12. Putting it all together

Here's the whole picture in one place:

- The OS runs **processes**, which contain **threads**. The kernel's **scheduler** decides which thread runs on which core, using **preemption** to interrupt them and **context switches** to swap them. All of this happens in **kernel space**.
- Your code runs in **user space**, and asks the kernel for **I/O** through system calls. I/O is very slow, so *how you wait* matters.
- **Blocking** calls park your thread while waiting. **Non-blocking** calls return immediately. Programs that start work and pick up results later are **async**; programs that wait in order are **sync**.
- **Concurrency** is handling many tasks at once. **Parallelism** is running them at the same time on several cores.

And the three tools:

| | Thread pool | Event loop | Coroutine |
|---|---|---|---|
| What it is | Reused threads + task queue | One thread reacting to ready events | Function that pauses and resumes |
| Solves | Cost of creating/switching threads | Too many threads for waiting | Unreadable callback code |
| Best for | CPU-bound work | I/O-bound work | Writing I/O-bound logic clearly |
| Gives parallelism? | Yes | Not by itself (one thread) | Not by itself |
| Switching | Preemptive (kernel) | Cooperative (between handlers) | Cooperative, in user space |
| In Asio | `asio::thread_pool`, `post`, strands | `asio::io_context`, `run()` | `awaitable`, `co_spawn`, `co_await` |

They aren't competitors. They're **layers** that work together:

```text
  coroutines         ← how you write the code (looks sequential)
      runs on
  event loop         ← how waiting is handled (non-blocking I/O, epoll/IOCP)
      runs on
  thread(s)          ← one, or a pool of them for multiple cores
      scheduled by
  the OS kernel      ← preemption and context switches
```

A typical modern C++ server looks like this: an `io_context` running on a few threads (one per core), each client handled by a coroutine, and heavy CPU work sent to a separate `thread_pool`.

**Rule of thumb:**
- Mostly **computing**? Use a **thread pool** sized to your cores.
- Mostly **waiting**? Use an **event loop** with non-blocking I/O, and write the logic as **coroutines**.

## 13. Common mistakes

1. **One thread per task.** Fine for 4 tasks, a disaster for 10,000. Use a pool or an event loop.
2. **Blocking inside an event loop handler or coroutine.** A `sleep_for`, a blocking file read or a heavy loop freezes every other task on that thread. Use async operations, or offload to a thread pool.
3. **Thinking async means multithreaded.** An event loop gives you concurrency on a single thread. You only get parallelism when several threads are involved.
4. **Thinking coroutines make code faster.** They make waiting cheaper and code clearer. CPU-bound work still needs real threads to speed up.
5. **Forgetting shared data once you add threads.** As soon as `io.run()` runs on more than one thread, handlers can run at the same time. Use strands, mutexes or atomics.
6. **Letting objects die while an operation is pending.** In callback code, an object destroyed before its handler runs means a dangling `this`. Use `shared_from_this()`, or switch to coroutines where locals live in the frame.
7. **`io.run()` returning "too early."** It returns when there's no pending work. Use a work guard if more work will be added later.
8. **Oversizing a CPU pool.** More threads than cores just adds context switches for CPU-bound work.

## 14. Cheat sheet

- **Kernel space / user space:** OS core with full rights vs. your program with limited rights. Crossing between them (a system call) costs time.
- **Process:** a running program with its own isolated memory.
- **Thread:** a path of execution inside a process; shares memory with sibling threads.
- **Scheduling:** the OS deciding which thread runs on which core, and for how long.
- **Preemption:** the OS forcibly pausing a thread. Opposite: **cooperative**, where tasks yield voluntarily.
- **Context switch:** saving one thread's state and loading another's. Not free.
- **I/O:** talking to disk, network, devices. Very slow compared to the CPU.
- **Blocking / non-blocking:** does a single call wait until done, or return immediately?
- **Sync / async:** does the program wait for results in order, or pick them up later?
- **Concurrency / parallelism:** juggling many tasks vs. running many tasks at the same instant.
- **Thread pool:** a few reused threads + a task queue. For CPU work. Asio: `thread_pool`, `post`, strands.
- **Event loop:** one thread waits for any ready event and runs its handler. For I/O. Asio: `io_context::run()`.
- **Coroutine:** a function that pauses at `co_await` and resumes later, switching in user space. Asio: `awaitable`, `co_spawn`, `use_awaitable`.

## Conclusion

Concurrency vocabulary feels overwhelming because it's usually delivered as a list. But almost every term on that list is an answer to one of two questions: *how does the computer share its cores?* and *what do we do while we wait?*

Processes, threads, scheduling, preemption and context switches are the OS's answer to the first question. Blocking vs. non-blocking, sync vs. async, and the event loop are answers to the second. Thread pools, event loops and coroutines are the practical tools that come out of those answers, and in Asio they fit together neatly: coroutines on top of an event loop, running on a few threads, with a pool on the side for heavy computing.

*Previously in this series: [RAII in C++](RAII-Blog-Article.md) and [C++ Lambdas](Lambdas-Blog-Article.md). Lambdas show up everywhere in this post as Asio handlers, and RAII is what makes `std::jthread` and work guards clean up after themselves.*

### Further reading

- [Asio documentation](https://think-async.com/Asio/) and the [Asio GitHub repository](https://github.com/chriskohlhoff/asio)
- [Coroutines (C++20) on cppreference](https://en.cppreference.com/w/cpp/language/coroutines)
- [`std::jthread` on cppreference](https://en.cppreference.com/w/cpp/thread/jthread)
- [Concurrency is not parallelism (Rob Pike)](https://go.dev/blog/waza-talk)
- [Latency numbers every programmer should know](https://gist.github.com/jboner/2841832)
