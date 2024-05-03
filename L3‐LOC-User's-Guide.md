# What is L3 and LOC? 

L3 is a standalone high-performance `mmap()`'ed based logging library that can be used with C/C++ programs

LOC is an independent Line-Of-Code tracking library also designed for C/C++ programs.

L3 is integrated with LOC to generate log-entries capturing the exact line-of-code where the log-entry was generated.

Simple C-APIs are provided that can be used in user-applications. Python scripts are provided to generate required source / header files and to dump L3-log dumps.

## Typical Use-cases

There are several use-cases where L3 logging, either independently or enhanced with LOC-tracking, can be used. Some examples are:

- Instrumentation of high-performance computing applications to track race conditions
- Troubleshooting of concurrent programming systems with light-weight logging
- Logging of resource allocation / acquisition events (e.g., memory allocation, lock acquistion and release etc.)

# How to use the L3 and LOC packages in your application

Following is an evolving set of interfaces for these packages.

## L3 APIs

* `int l3_init(const char *path)`
* `void l3_log_simple(const char *msg, const uint64_t arg1, const uint64_t arg2)`
* `l3_log_fast(const char *msg, const uint64_t arg1, const uint64_t arg2)`

## LOC APIs