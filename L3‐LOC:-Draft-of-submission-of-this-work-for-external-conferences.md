## L3-LOC: Lightweight Logging Library integrated with C++20 source_location{} class v/s low-footprint Line-Of-Code [LOC] encoding techniques.

**Abstract:**

We present L3: a small C library designed for high-speed, non-intrusive, printf-style logging. It is lock-free and even with multiple threads doing nothing but logging, each log take 30ns, with single threaded log as low as 2ns. This is significantly less intrusive even than spdlog which is a popular logging library with an in-memory ring-buffer mode which takes 140ns per log for single-threaded and 730ns multi-threaded.  Each log message includes the thread id, and the source-location. We argue that L3 is particularly useful for diagnosing race conditions which are not possible to reproduce at will.

The messages are stored in a mmap'd file which is then post-processed to make human readable. C++-20's `source_location{}` class is used if it is available, with a fall-back available for older C++ and C code.

We also present two alternate, extremely compact, Line-Of-Code [LOC] encoding techniques, both requiring just 4 bytes of footprint for each source-location reference tracked.

Results from performance benchmarking of L3-logging show significant performance gains compared to stdout (printf,cout) and spdlog. Because L3 takes no mutex or other synchronization primitive, it is minimally intrusive and ideal for debugging race conditions.

L3 logging injected into a simple sender / receiver IPC applications show that L3-logging APIs are of very low impact: less than 5% even with very chatty logging.

L3-LOC tooling is supported on Ubuntu Linux and on Mac/OSX, with gcc, g++ and clang compilers.

**Keywords**: Diagnostics, Source-location tracking, Tooling, Event Monitoring, Event logging.

**Ref**: [C++ 20 source_location](https://en.cppreference.com/w/cpp/utility/source_location)

----
