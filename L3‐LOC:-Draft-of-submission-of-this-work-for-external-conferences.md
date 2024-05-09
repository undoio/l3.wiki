## L3-LOC: Lightweight Logging Library integrated with C++20 source_location{} class v/s low-footprint Line-Of-Code [LOC] encoding techniques.

**Abstract:**

This talk presents L3, a small C/C++ library designed for high-speed, non-intrusive, logging of events in an mmap()'ed log file, integrated with C++20's `source_location{}` class. We then present two alternate, extremely compact, Line-Of-Code [LOC] encoding techniques, both requiring just 4 bytes of footprint for each source-location reference tracked. And, both these schemes work with older C++ compilers and also with C. We show how L3-LOC logging can be very effective to troubleshoot race-conditions in high-performance timing-sensitive applications.

Results from performance benchmarking of L3-logging show significant performance gains compared to stdout (printf,cout) and spdlog. A simple message was measured at just 9ns with L3-LOC, compared to [90]ns for spdlog and [180]ns for cout. In addition L3 takes no mutex or other synchronization primitive, meaning far less intrusive and better for debugging race conditions.


L3 logging injected into a very simple sender / receiver IPC application, show that L3-logging APIs are of very low impact (less than 2%; _tbd_). We then show that, in comparison to the use of C++ `source_location{}` tracking, L3-logging enhanced with either of the LOC-encoding techniques has (a) near-zero impact on run-time performance, (b) consumes much lower space for the log-entries and, yet, (c) retaining most of the critical diagnostic data tracked by the C++ native `source_location{}` class approach.

Comparison of performance overheads of LOC-encoding v/s C++ `source_location{}` tracking, when integrated under the L3-library, will be discussed. L3-LOC tooling is supported on Ubuntu Linux and on Mac/OSX, with gcc, g++ and clang compilers.

**Keywords**: Diagnostics, Source-location tracking, Tooling, Event Monitoring, Event logging.

**Ref**: [C++ 20 source_location](https://en.cppreference.com/w/cpp/utility/source_location)

Aspirational goals for this work:

* **Caveats**: Our tooling is working, but performance benchmarking work is still underway. At this time, I cannot predict the actual impact on performance and expect to have that part of the toolkit and results ready by the time of the talk (if selected).

----
