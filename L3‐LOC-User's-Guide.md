# What is L3 and LOC? 

L3 is a standalone high-performance `mmap()`'ed based logging library that can be used with C/C++ programs

LOC is an independent Line-Of-Code tracking library also designed for C/C++ programs.

L3 is integrated with LOC to generate log-entries capturing the exact line-of-code where the log-entry was generated.

Simple C-APIs are provided that can be used in user-applications. Python scripts are provided to generate required source / header files and to dump L3-log dumps.

# How to use the L3 and LOC packages in your application