## Client-Server Performance

A very simple [client-server](https://github.com/undoio/l3/tree/main/use-cases/client-server-msgs-perf) program has been developed which forms the basis for performance benchmarking of overheads due to L3-logging.

This document explains how to use the `./test.sh` scripts to exercise these micro-benchmarks.

### Makefile

These programs can be built to compile conditionally-defined code which is enabled using environment-variables.

`make help` will report this section to build the client/server programs to exercise each kind of logging.

```
To build client-server performance test programs and run performance test(s)
 make clean && CC=gcc LD=g++ L3_ENABLED=0         make client-server-perf-test  # Baseline
 make clean && CC=gcc LD=g++ L3_LOGT_FPRINTF=1    make client-server-perf-test  # fprintf() logging
 make clean && CC=gcc LD=g++ L3_LOGT_WRITE=1      make client-server-perf-test  # write() logging
 make clean && CC=gcc LD=g++                      make client-server-perf-test  # L3-logging
 make clean && CC=gcc LD=g++ L3_FASTLOG_ENABLED=1 make client-server-perf-test  # L3 Fast logging
 make clean && CC=gcc LD=g++ L3_LOC_ENABLED=1     make client-server-perf-test  # L3+LOC logging
 make clean && CC=gcc LD=g++ L3_LOC_ENABLED=2     make client-server-perf-test  # L3+LOC-ELF logging
```

To manually run the pair of client/server programs, do:

* Build the programs:

```
make clean && CC=gcc LD=g++ L3_ENABLED=0 make client-server-perf-test
```

* Start the server: `./build/release/bin/use-cases/svmsg_file_server`

* Run one or more instances of the client program: `./build/release/bin/use-cases/svmsg_file_client`

These steps are packaged in test-methods in the `test.sh` script, which can be used as described below.

### test.sh

This driver script supports different test-methods to build-and-run the client/server performance benchmark with different logging modes.

```
agurajada-Linux-Vm:[3990] $ ./test.sh --list
test.sh: List of builds and test cases to execute:
[...]
  run-all-client-server-perf-tests
  test-build-and-run-client-server-perf-test
  test-build-and-run-client-server-perf-test-l3_loc_eq_1
  test-build-and-run-client-server-perf-test-l3_loc_eq_2
```

The test-method `run-all-client-server-perf-tests` will build the client/server programs in all supported logging-modes and will execute the workload. Default configuration is 5-clients sending 1000 messages to the server.

You can customize this configuration as follows:

`$ ./test.sh run-all-client-server-perf-tests [ <num-msgs> [ <num-clients> ] ]`

A typical measurement would be to run 5-concurrent clients, sending 1 Million messages each, as:

`$ ./test.sh run-all-client-server-perf-tests $((1000 * 1000))`

Single-client measurements can be run as follows:

`$ ./test.sh run-all-client-server-perf-tests $((1000 * 1000)) 1`

## Sample execution steps

A typical execution would be something like the following:

Execute the workload:

```
./test.sh run-all-client-server-perf-tests $((1000 * 1000)) > /tmp/perf-test.1Mil-rows.5ct.1.out  2>&1
```

Post-process the outputs looking for aggregated throughput metrics:

```
egrep -B1 -E 'Start Server|, num_ops=' /tmp/perf-test.1Mil-rows.5ct.1.out
```

There are many other metrics gathered while the micro-benchmarks are running, but the above aggregated throughput metric is a good starting point for comparing logging overheads across different configurations.