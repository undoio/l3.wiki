## L3-LOC: Lightweight Logging Library - very fast, lock-free logging with compact line-of-code for debugging race conditions in production.

**Abstract:**

We present L3: a small C library designed for high-speed, non-intrusive, printf-style logging. It is lock-free and very fast, with a log message taking less than 2ns if single-threaded and no worse than 30ns even in heavily threaded and very verbose cases. This is much faster and less intrusive than buffered fprintf or in-memory ring-buffer logging with spdlog (both took about 80ns per log message in the single-threaded case, and 300ns per log message when multi-threaded). All benchmarks on Intel(R) Core(TM) i7-1365U on Ubuntu 22-04.

Each log message includes the thread id, and the source-location. C++-20's `source_location{}` class may be used if it is available. We also present an alternative line-of-code encoding that is both more compact (just 4 bytes of footprint for each source-location reference tracked) and works with older C++ code and C code.

Unlike most other solutions, L3 is thread-safe without using a mutex or other synchronization primitive, meaning it is minimally intrusive and does not force any unwanted synchronization and so it is ideal for debugging race conditions. Messages are stored as raw pointers in a file-backed mmap, which is then post-processed to make human readable. This is both fast, and guarantees a fully flushed and consistent log even if the program crashes.

L3 logging injected into a simple sender / receiver IPC applications shows it is very low impact: less than 1% overhead even with extremely verbose logging.

We believe that L3 is particularly useful for diagnosing race conditions which are not possible to reproduce at will.

L3-LOC tooling is supported on Ubuntu Linux and on Mac/OSX, with gcc, g++ and clang compilers.

**Keywords**: Diagnostics, Source-location tracking, Tooling, Event Monitoring, Event logging.

**Ref**: [C++ 20 source_location](https://en.cppreference.com/w/cpp/utility/source_location)

----

## L3-LOC: Lightweight Logging Library - very fast, lock-free logging with compact source-location tracking for debugging race conditions in production.

*Abstract*

We present L3: a small, minimally intrusive, thread-safe C library designed for
high-speed, printf-style logging. It uses lock-free primitives, does
not need other synchronization, so is ideal for debugging race conditions.
L3-log message takes less than 2ns if single-threaded and no worse than 30ns even
in heavily-threaded and with very verbose logging. This is much faster and less
intrusive than in-memory ring-buffer logging with spdlog or logging via
buffered fprintf() / write() system-call logging. Both took about 80ns per log
message in the single-threaded case, and 300ns per log message when
multi-threaded.

L3 logging injected into a simple sender / receiver IPC-message application shows it
adds very low overhead: less than 1% overhead even with extremely verbose logging.
All benchmarks were run on Intel(R) Core(TM) i7-1365U on Ubuntu Linux 22-04.

Each log message includes the thread ID, and, optionally, the source-location
generating the log message. C++20's source_location{} class may be used if it is available.
We also present two
alternative Line-Of-Code encoding schemes that are more compact (just 4 bytes
of footprint for each source-location reference tracked), work with older C++
compilers and with C/C++ code. Messages are stored as raw / binary data in an
mmap()'-ed file-based ring-buffer, which is then post-processed, along with
the program-binary, to generate a human readable log. This guarantees a fully-flushed
and consistent log even if the program crashes.

We believe that L3 is particularly useful for diagnosing race conditions which
are not possible to reproduce at will, and where sensitive race-condition
timings are perturbed by any other form of logging.

L3-LOC tooling is supported on Ubuntu Linux and on Mac/OSX, with gcc, g++ and
clang compilers.

*Keywords:* Diagnostics, Source-location tracking, Tooling, Event Monitoring,
Event logging.

*Ref:* [C++ 20 source_location](https://en.cppreference.com/w/cpp/utility/source_location)
