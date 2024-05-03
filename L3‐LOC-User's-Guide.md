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

# Interfaces

Following is an evolving set of interfaces for these packages.

## L3 APIs

A small set of interfaces are provided:

* `int l3_init(const char *mmap_file_path)`
* `void l3_log_simple(const char *msg, const uint64_t arg1, const uint64_t arg2)`
* `void l3_log_fast(const char *msg, const uint64_t arg1, const uint64_t arg2)`

There are plans to enhance these as follows:

- Provide `l3_deinint()`, to disable logging and flush the `mmap()`-ed file
- Provide `l3_stop()` and `l3_resume()` to pause and restart L3-logging
- Simplify logging interfaces to `l3_log()` and `l3_log_fast()`

## LOC APIs

The interfaces for use in your programs and project Makefiles are:

* `__LOC__` - Generates a unique 4-byte LOC-ID (code-location ID)
* `LOC_FILE()`, `LOC_LINE()`, `LOC_FUNC()` - Interfaces to unpack the LOC-ID to its constituent parts
* `LineOfCode/loc/gen_loc_files.py` - Python script to generate required `loc.h` and `loc.c` files, defining the aboe-specified LOC-interfaces

* `LineOfCode/include/loc.h` and `LineOfCode/src/loc.c` - Provide interfaces for LOC-ELF encoding

# How to use the L3 and LOC packages in your application
