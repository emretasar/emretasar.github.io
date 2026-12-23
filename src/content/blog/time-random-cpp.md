---
title: "Time and Random Numbers in C++ for Beginners: std::chrono and <random> Explained"
description: "A plain-language guide to measuring time, handling dates and generating random numbers in modern C++: durations, clocks, time points, calendar dates, timestamps, engines, distributions and shuffling, with compilable examples and the classic beginner mistakes."
publishedAt: 2026-11-17
draft: false
tags: [cpp, modern-cpp, chrono, random, standard-library]
---

# Time and Random Numbers in C++ for Beginners: std::chrono and <random> Explained

> **TL;DR:** In `std::chrono`, the **unit is part of the type**: `seconds` and `milliseconds` are different types, so you can't mix them up by accident. Measure how long something takes with **`steady_clock`**; ask "what time is it?" with **`system_clock`**. For random numbers, forget `rand()`: create **one engine** (`std::mt19937`) seeded once, and ask a **distribution** (`uniform_int_distribution`, `normal_distribution`...) to shape its output into the numbers you need.

Quick quiz. What does this line mean?

```cpp
int timeout = 5000;
```

Five thousand... what? Milliseconds? Microseconds? Seconds? You can't tell. The person who wrote it knew, but the code doesn't say. Now imagine a function `connect(int timeout)` that expects seconds, called by someone who thought it was milliseconds. The program waits 83 minutes instead of 5 seconds, and no compiler warning ever appears.

Modern C++ fixes this with the `<chrono>` library, where the unit is written into the type:

```cpp
auto timeout = std::chrono::milliseconds(5000);   // no doubt at all
```

This post covers the two "everyday" libraries every C++ programmer needs sooner or later: **`<chrono>`** for durations, clocks, dates and timestamps, and **`<random>`** for random numbers. Both follow the same philosophy: say clearly what you mean, and let the type system catch the mistakes.

## Contents

1. [The three ideas behind chrono](#1-the-three-ideas-behind-chrono)
2. [Durations: an amount of time](#2-durations-an-amount-of-time)
3. [Clocks and time points](#3-clocks-and-time-points)
4. [Measuring elapsed time the right way](#4-measuring-elapsed-time-the-right-way)
5. [Wall-clock time and timestamps](#5-wall-clock-time-and-timestamps)
6. [Calendar dates (C++20)](#6-calendar-dates-c20)
7. [Why rand() is not good enough](#7-why-rand-is-not-good-enough)
8. [Engines and distributions](#8-engines-and-distributions)
9. [Practical random recipes](#9-practical-random-recipes)
10. [Common mistakes](#10-common-mistakes)
11. [Cheat sheet](#11-cheat-sheet)

## 1. The three ideas behind chrono

Everything in `<chrono>` is built from three simple ideas:

| Idea | What it is | Everyday example |
|---|---|---|
| **duration** | an *amount* of time | "3 seconds", "150 milliseconds", "2 hours" |
| **clock** | a source of "now", with a starting point (the *epoch*) and a tick size | your phone's clock, a stopwatch |
| **time_point** | a *moment* on a specific clock's timeline | "14:30 today", "when I pressed start" |

A useful way to remember the difference:

- *"The meeting lasts 45 minutes"* is a **duration**.
- *"The meeting starts at 14:00"* is a **time point**.
- Subtract two time points and you get a duration. Add a duration to a time point and you get a new time point. Adding two time points together makes no sense, and chrono won't let you do it.

All of it lives in one header: `#include <chrono>`.

## 2. Durations: an amount of time

The standard library gives you ready-made duration types:

| Type | Unit |
|---|---|
| `std::chrono::nanoseconds` | 1/1,000,000,000 s |
| `std::chrono::microseconds` | 1/1,000,000 s |
| `std::chrono::milliseconds` | 1/1,000 s |
| `std::chrono::seconds` | 1 s |
| `std::chrono::minutes` | 60 s |
| `std::chrono::hours` | 3600 s |
| `std::chrono::days`, `weeks`, `months`, `years` | C++20 |

### Creating and adding durations

```cpp
#include <chrono>
#include <iostream>

int main()
{
    std::chrono::seconds s(5);
    std::chrono::milliseconds ms(250);

    auto total = s + ms;   // chrono converts for you: total is in milliseconds

    std::cout << total.count() << '\n';   // 5250
}
```

Notice what happened: you added *seconds* to *milliseconds*, and chrono automatically picked the finer unit so nothing was lost. With plain integers, `5 + 250` would have given the meaningless answer `255`.

`count()` gives you the raw number inside a duration. Use it only at the very edge of your program, for example when printing or when calling an old API that needs a plain integer.

### Literals: the friendly way to write durations

Writing `std::chrono::milliseconds(250)` gets long. Chrono has **literals** that read like normal English:

```cpp
#include <chrono>
#include <iostream>

int main()
{
    using namespace std::chrono_literals;

    auto a = 2s;      // seconds
    auto b = 500ms;   // milliseconds
    auto c = 3min;    // minutes
    auto d = 1h;      // hours

    auto total = a + b + c + d;
    std::cout << total.count() << " ms\n";   // 3782500 ms
}
```

> 💡 Since C++20 you can print a duration directly, unit included: `std::cout << 1500ms;` prints `1500ms`.

### Converting between units

Converting to a **finer** unit (seconds to milliseconds) never loses information, so it happens automatically. Converting to a **coarser** unit (milliseconds to seconds) might drop a fraction, so chrono asks you to be explicit with `duration_cast`:

```cpp
#include <chrono>
#include <iostream>

int main()
{
    using namespace std::chrono;

    milliseconds ms(3500);

    // seconds s = ms;                      // error: would silently drop 500 ms
    auto s = duration_cast<seconds>(ms);    // OK: you said you accept truncation

    std::cout << s.count() << '\n';         // 3 (the .5 is cut off)

    seconds whole(7);
    milliseconds fine = whole;              // OK automatically: no information lost
    std::cout << fine.count() << '\n';      // 7000
}
```

That compile error is chrono protecting you. Losing data has to be a conscious choice.

> 💡 `duration_cast` always cuts toward zero. If you'd rather round, C++17 also offers `std::chrono::round`, `floor` and `ceil`.

## 3. Clocks and time points

A **clock** answers the question "what time is it now?" by returning a **time_point** from `now()`. The standard gives you several clocks, and the two you'll use 99% of the time are very different.

### `system_clock`: the wall clock

`system_clock` is the computer's normal date-and-time clock, the one shown in the corner of your screen. Use it when the answer should mean something to a human:

- the current date and time
- timestamps in log files
- converting to calendar dates

But there's a catch: **it can jump**. The user can change the clock, the computer can sync with an internet time server, or it can be adjusted manually. Time on `system_clock` can even move *backwards*.

### `steady_clock`: the stopwatch

`steady_clock` is **monotonic**: it only ever moves forward, at a steady rate. It has no connection to the calendar (its starting point is often "when the computer booted"), so it's useless for telling the time. But that makes it perfect for:

- measuring how long code takes
- timeouts ("give up after 2 seconds")
- retry windows and rate limits

### `high_resolution_clock`: not what it sounds like

`high_resolution_clock` sounds like the "best" clock, but the standard only says it has the smallest tick the system offers. In practice it's just another name (an *alias*) for one of the other clocks. On Microsoft's compiler (MSVC) it's the same as `steady_clock`; on some other systems it's `system_clock`. So it's not a special clock, and you can't rely on it being steady everywhere. Just use `steady_clock` directly.

| Clock | Can jump? | Tied to the calendar? | Use it for |
|---|---|---|---|
| `system_clock` | yes | yes | "what time is it?", log timestamps |
| `steady_clock` | **never** | no | measuring durations, timeouts |
| `high_resolution_clock` | depends | depends | avoid; use `steady_clock` |

> **The golden rule:** `system_clock` for **when**, `steady_clock` for **how long**.

## 4. Measuring elapsed time the right way

Here's the standard pattern. Grab the time before and after, subtract, and convert to the unit you want to show:

```cpp
#include <chrono>
#include <iostream>
#include <thread>

int main()
{
    using namespace std::chrono_literals;

    auto start = std::chrono::steady_clock::now();

    std::this_thread::sleep_for(150ms);   // pretend to do some work

    auto end = std::chrono::steady_clock::now();
    auto elapsed = std::chrono::duration_cast<std::chrono::milliseconds>(end - start);

    std::cout << "took " << elapsed.count() << " ms\n";   // about 150
}
```

`end - start` subtracts two time points and gives you a duration, exactly as described in section 1.

### A reusable timing helper

Wrap the pattern in a small function template, and you can time any piece of code by passing it as a lambda:

```cpp
#include <chrono>
#include <iostream>

template <typename Func>
void measure_ms(const char* label, Func f)
{
    auto start = std::chrono::steady_clock::now();
    f();
    auto end = std::chrono::steady_clock::now();

    auto ms = std::chrono::duration_cast<std::chrono::milliseconds>(end - start);
    std::cout << label << ": " << ms.count() << " ms\n";
}

int main()
{
    measure_ms("sum loop", [] {
        volatile long long sum = 0;   // volatile: stop the optimizer from removing the loop
        for (int i = 0; i < 10'000'000; ++i)
            sum += i;
    });
}
```

> ⚠️ Timing very short pieces of code is tricky. The optimizer may remove work whose result isn't used, and a single run can be noisy. For serious benchmarking, run the code many times or use a library such as Google Benchmark.

### Sleeping and timeouts

Anything in the standard library that waits takes a chrono duration, so the unit is always clear:

```cpp
#include <chrono>
#include <thread>

int main()
{
    using namespace std::chrono_literals;

    std::this_thread::sleep_for(1s);          // clearly one second
    std::this_thread::sleep_for(250ms);       // clearly a quarter second

    auto deadline = std::chrono::steady_clock::now() + 2s;
    std::this_thread::sleep_until(deadline);  // wake up at a moment, not after a delay
}
```

Compare that with the Windows `Sleep(1000)` or the POSIX `sleep(1)`: one takes milliseconds, the other seconds, and nothing in the code tells you which.

## 5. Wall-clock time and timestamps

### Printing the current date and time

The classic way converts a chrono time point into the old C type `std::time_t`, which the C functions know how to format:

```cpp
#include <chrono>
#include <ctime>
#include <iomanip>
#include <iostream>

int main()
{
    auto now = std::chrono::system_clock::now();
    std::time_t t = std::chrono::system_clock::to_time_t(now);

    std::tm local_tm{};
#ifdef _WIN32
    localtime_s(&local_tm, &t);     // Windows' safe version
#else
    localtime_r(&t, &local_tm);     // POSIX's safe version
#endif

    std::cout << std::put_time(&local_tm, "%Y-%m-%d %H:%M:%S") << '\n';
    // e.g. 2026-12-21 18:30:05
}
```

`std::put_time` uses format codes: `%Y` is the year, `%m` month, `%d` day, `%H` hour, `%M` minute, `%S` second. This is a common pattern for log file timestamps.

> 💡 Why `localtime_s` / `localtime_r` instead of plain `std::localtime`? The plain version returns a pointer to one shared internal buffer, which isn't safe if several threads call it. The `_s` and `_r` versions write into a `std::tm` that you own.

### The modern way: std::format (C++20)

With C++20, chrono time points work directly with `std::format`, no `time_t` needed:

```cpp
#include <chrono>
#include <format>
#include <iostream>

int main()
{
    auto now = std::chrono::system_clock::now();
    std::cout << std::format("{:%Y-%m-%d %H:%M:%S}", now) << '\n';   // UTC time
}
```

Note that a plain `system_clock` time point is in **UTC**, not your local time. To show local time with C++20 you can wrap it in a `std::chrono::zoned_time` with `std::chrono::current_zone()`, which uses the time zone database (supported in Visual Studio 2022 and GCC 14+).

### Going back and forth with time_t

Older APIs often hand you a `std::time_t` (seconds since 1 January 1970). Chrono can convert in both directions:

```cpp
#include <chrono>
#include <ctime>
#include <iostream>

int main()
{
    std::time_t t = std::time(nullptr);                     // C-style "now"
    auto tp = std::chrono::system_clock::from_time_t(t);    // into chrono

    std::time_t back = std::chrono::system_clock::to_time_t(tp);   // and back
    std::cout << (back == t ? "round trip OK" : "mismatch") << '\n';
}
```

## 6. Calendar dates (C++20)

Before C++20, a date was usually three loose integers, and it was easy to swap the month and the day. C++20 added proper calendar types: `year`, `month`, `day`, and `year_month_day` to combine them.

```cpp
#include <chrono>
#include <iostream>

int main()
{
    using namespace std::chrono;

    year_month_day date{year{2026}, month{3}, day{20}};

    std::cout << int(date.year()) << '-'
              << unsigned(date.month()) << '-'
              << unsigned(date.day()) << '\n';   // 2026-3-20
}
```

### The slash syntax

You can also build dates with `/`, which reads almost like writing a date by hand. Named months and the `y` / `d` literals make it even clearer:

```cpp
#include <chrono>
#include <iostream>

int main()
{
    using namespace std::chrono;

    auto d1 = year{2026} / month{3} / day{20};
    auto d2 = 2026y / March / 20d;       // the same date, with literals

    std::cout << std::boolalpha << (d1 == d2) << '\n';   // true

    auto bad = 2026y / February / 30d;   // there is no 30th of February
    std::cout << bad.ok() << '\n';       // false: you can check validity
}
```

### Doing arithmetic with dates

To count days between dates, convert them to `sys_days`, a time point measured in whole days:

```cpp
#include <chrono>
#include <iostream>

int main()
{
    using namespace std::chrono;

    sys_days today    = 2026y / December / 21d;
    sys_days new_year = 2027y / January / 1d;

    auto days_left = new_year - today;   // a duration in days
    std::cout << days_left.count() << " days until new year\n";   // 11

    year_month_day next_week = today + days{7};
    std::cout << unsigned(next_week.month()) << '/' << unsigned(next_week.day()) << '\n';   // 12/28
}
```

### A quick word on other clocks and time zones

C++20 also added a few more specialized tools you'll meet later:

- `utc_clock`: true UTC, including leap seconds.
- `file_clock`: the clock used for file timestamps (`std::filesystem::last_write_time`).
- `local_t` / `local_time`: "a time on the wall clock somewhere, but which time zone isn't decided yet".
- `zoned_time` and the time zone database (`tzdb`): convert between time zones properly.

A good design habit when working with human time: **store** times in UTC (`system_clock`), and only convert to a local time zone when you **show** them to a person.

## 7. Why rand() is not good enough

Now let's switch to random numbers. Many tutorials still show the old C way:

```cpp
#include <cstdlib>
#include <ctime>
#include <iostream>

int main()
{
    std::srand(static_cast<unsigned>(std::time(nullptr)));
    int die = std::rand() % 6 + 1;   // "random" 1..6
    std::cout << die << '\n';
}
```

It works, sort of, but it has real problems:

- **Low quality.** On some platforms `RAND_MAX` is only 32767, and older implementations produce visible patterns.
- **The `%` trick is biased.** Unless the range divides evenly into `RAND_MAX + 1`, some numbers come up slightly more often than others.
- **Awkward for anything else.** Random decimals between 0 and 1? A bell curve? You'd have to do the math yourself, and it's easy to get wrong.
- **Hidden global state.** There's one shared generator for the whole program, which also makes it unsafe to use from several threads.

## 8. Engines and distributions

The `<random>` header splits the job into two separate pieces. This split is the key idea.

| Piece | Job | Examples |
|---|---|---|
| **Engine** | produce a long stream of raw random bits | `std::mt19937`, `std::mt19937_64` |
| **Distribution** | turn those raw bits into the *shape* of numbers you want | `uniform_int_distribution`, `uniform_real_distribution`, `normal_distribution`, `bernoulli_distribution` |

Think of the engine as a machine that spits out random noise, and the distribution as a mold that shapes the noise into exactly what you asked for: "whole numbers from 1 to 6", "decimals between 0 and 1", "values around 170 with most of them close by".

### Rolling a die

```cpp
#include <iostream>
#include <random>

int main()
{
    std::random_device rd;                           // 1. a source of a truly random seed
    std::mt19937 gen(rd());                          // 2. the engine, seeded once
    std::uniform_int_distribution<int> die(1, 6);    // 3. the shape: 1..6, all equally likely

    for (int i = 0; i < 5; ++i)
        std::cout << die(gen) << ' ';                // ask the distribution, pass the engine
    std::cout << '\n';
}
```

Three steps, each with a clear job:

1. **`std::random_device`** asks the operating system for real randomness. It can be slow, so we use it only once, to get a starting value (a **seed**).
2. **`std::mt19937`** is the *Mersenne Twister* engine. It's fast and has good quality for everyday use (games, simulations, tests). Seeded once, it can produce billions of numbers.
3. **`uniform_int_distribution<int>(1, 6)`** shapes the output to 1..6, with no bias. Note that **both ends are included**.

### Choosing an engine

| Engine | Notes |
|---|---|
| `std::mt19937` | The usual choice. Fast, good quality, 32-bit output. |
| `std::mt19937_64` | Same idea with 64-bit output. |
| `std::minstd_rand` | Tiny and fast, but lower quality. |
| `std::default_random_engine` | "Whatever the library likes." Differs between compilers, so avoid it if you want the same results everywhere. |

> ⚠️ None of these engines are safe for **security** purposes (passwords, keys, tokens). They're predictable once someone sees enough output. For security, use your operating system's cryptographic API or a crypto library.

### The most useful distributions

```cpp
#include <iostream>
#include <random>

int main()
{
    std::mt19937 gen(std::random_device{}());

    std::uniform_int_distribution<int> three_digits(100, 999);   // whole numbers, ends included
    std::uniform_real_distribution<double> unit(0.0, 1.0);        // decimals in [0, 1)
    std::normal_distribution<double> height(170.0, 10.0);         // bell curve: mean 170, spread 10
    std::bernoulli_distribution coin(0.5);                        // true or false, 50/50

    std::cout << three_digits(gen) << '\n';
    std::cout << unit(gen) << '\n';
    std::cout << height(gen) << '\n';
    std::cout << std::boolalpha << coin(gen) << '\n';
}
```

The **normal distribution** (the "bell curve") is how many real-world measurements behave: most values cluster around the average, and extreme values are rare. That makes it ideal for realistic simulations.

### Seeds and repeatable results

Here's a useful trick: if you seed an engine with a **fixed** number, it produces **the same sequence every time**. That sounds un-random, but it's very handy for testing and debugging:

```cpp
#include <iostream>
#include <random>

int main()
{
    std::mt19937 a(42);   // fixed seed
    std::mt19937 b(42);   // same seed

    std::cout << std::boolalpha << (a() == b()) << '\n';   // true, and it stays true
}
```

Use `std::random_device` when you want different results on every run, and a fixed seed when you want to reproduce a bug or a test.

## 9. Practical random recipes

### A small reusable random helper

Creating the engine in every function is wasteful and error-prone. Wrap it once:

```cpp
#include <iostream>
#include <random>

class RandomInt
{
public:
    RandomInt() : gen_(std::random_device{}()) {}

    int operator()(int min_value, int max_value)
    {
        std::uniform_int_distribution<int> dist(min_value, max_value);
        return dist(gen_);
    }

private:
    std::mt19937 gen_;   // created and seeded once, reused forever
};

int main()
{
    RandomInt rnd;
    for (int i = 0; i < 3; ++i)
        std::cout << rnd(1, 10) << ' ';
    std::cout << '\n';
}
```

Creating a distribution object is cheap, so making a new one per call is fine. Creating and seeding an engine is not cheap, which is why it's a member that lives as long as the helper.

### Filling a container with random values

`std::generate` calls a function once for each element. A lambda that captures the engine and the distribution does the rest:

```cpp
#include <algorithm>
#include <iostream>
#include <random>
#include <vector>

int main()
{
    std::mt19937 gen(std::random_device{}());
    std::uniform_int_distribution<int> dist(1, 100);

    std::vector<int> values(10);
    std::generate(values.begin(), values.end(), [&] { return dist(gen); });

    for (int v : values)
        std::cout << v << ' ';
    std::cout << '\n';
}
```

### Shuffling

To put elements in random order, use `std::shuffle` with your engine. (The old `std::random_shuffle` was removed in C++17.)

```cpp
#include <algorithm>
#include <iostream>
#include <random>
#include <vector>

int main()
{
    std::vector<int> cards{1, 2, 3, 4, 5};
    std::mt19937 gen(std::random_device{}());

    std::shuffle(cards.begin(), cards.end(), gen);

    for (int c : cards)
        std::cout << c << ' ';
    std::cout << '\n';
}
```

### Picking a random element

Combine a distribution over valid indexes with the container:

```cpp
#include <iostream>
#include <random>
#include <string>
#include <vector>

int main()
{
    std::vector<std::string> colors{"red", "green", "blue", "yellow"};
    std::mt19937 gen(std::random_device{}());
    std::uniform_int_distribution<std::size_t> pick(0, colors.size() - 1);   // last valid index

    std::cout << colors[pick(gen)] << '\n';
}
```

Remember: `uniform_int_distribution` includes both ends, so the upper bound is `size() - 1`, not `size()`.

## 10. Common mistakes

| Mistake | Why it hurts | Do this instead |
|---|---|---|
| Timing code with `system_clock` | The clock can jump, even backwards | `steady_clock` for anything "how long" |
| Times stored as plain `int`s | Nobody knows the unit; mixups go unnoticed | Chrono durations: `500ms`, `std::chrono::seconds(5)` |
| Assuming `high_resolution_clock` is special | It's just an alias, not always steady | Use `steady_clock` |
| Calling `.count()` everywhere | Throws away the unit safety | Keep durations as durations; call `.count()` only to print or for old APIs |
| Creating and seeding an engine for every number | Slow, and can give poor or repeated values | Create the engine once and reuse it |
| `std::rand() % n` in new code | Low quality and biased | `<random>` engine + distribution |
| Scaling raw engine output yourself | Easy to introduce bias | Use a standard distribution |
| `uniform_int_distribution(0, v.size())` for an index | The upper bound is *included*: out of range | Upper bound `v.size() - 1` |
| Using `mt19937` for passwords or tokens | Predictable, not secure | The OS's cryptographic random API |

## 11. Cheat sheet

- **Duration** = how much time. **Time point** = a moment. **Clock** = gives you "now".
- The unit is part of the type. Use literals: `2s`, `500ms`, `3min`, `1h` (`using namespace std::chrono_literals;`).
- Finer units convert automatically; coarser units need `duration_cast` (or `round`/`floor`/`ceil`).
- **`steady_clock`** for "how long" (benchmarks, timeouts). **`system_clock`** for "when" (timestamps, dates).
- Elapsed time: `auto t0 = steady_clock::now(); ... ; auto d = steady_clock::now() - t0;`
- Dates (C++20): `2026y / March / 20d`, check with `.ok()`, convert to `sys_days` for arithmetic.
- Random: **one engine** (`std::mt19937`), **seeded once** (`std::random_device{}()`), plus **a distribution** for the shape.
- `uniform_int_distribution(a, b)` includes both `a` and `b`.
- Shuffle with `std::shuffle(begin, end, gen)`. Fixed seed = repeatable results for tests.
- Never use these engines for security.

## Conclusion

Time and randomness look like small topics, but they're where a lot of quiet bugs live: a timeout in the wrong unit, a benchmark ruined by a clock adjustment, a "random" die that favors certain numbers. Both libraries solve these problems the same way: **by making you say what you mean**. A duration carries its unit. A clock tells you whether it can jump. An engine and a distribution each do one clearly defined job.

Once you start writing `500ms` instead of `500`, and `steady_clock` instead of whichever clock you found first, you'll notice that a whole category of "what does this number mean?" questions simply disappears from your code.

**Try it yourself:** search your code for `int timeout`, `Sleep(`, `sleep(` or `rand()`. Replace one of them with a chrono duration or a `<random>` engine and distribution, and see how much clearer the line becomes.

---

*If you found this useful, share it with someone who's still writing `rand() % 6 + 1`. Earlier in this series: [RAII in C++](/blog/raii-cpp), [C++ Lambdas](/blog/lambdas-cpp) and [C++ Utility Types](/blog/utility-cpp).*

### Further reading

- [Date and time library (chrono) on cppreference](https://en.cppreference.com/w/cpp/chrono)
- [Pseudo-random number generation (`<random>`) on cppreference](https://en.cppreference.com/w/cpp/numeric/random)
- [&lt;chrono&gt; reference on Microsoft Learn](https://learn.microsoft.com/en-us/cpp/standard-library/chrono)
- [rand() Considered Harmful (Stephan T. Lavavej, talk)](https://learn.microsoft.com/en-us/events/goingnative-2013/rand-considered-harmful)
