# Lottery Scheduler for Linux Kernel 2.4.27

A CPU process scheduler implementation using probabilistic ticket-based allocation for the Linux kernel 2.4.27.

## Overview

This project implements a lottery scheduling algorithm within the Linux kernel. Instead of using traditional priority-based scheduling, the lottery scheduler assigns tickets to each process and selects the next process to run by drawing a random ticket. This approach provides probabilistic fairness guarantees where processes receive CPU time proportional to their ticket allocation.

## Features

- **Ticket-Based Scheduling**: Each process receives tickets upon creation (during `fork()`)
- **Lottery Selection**: Random ticket drawing determines which process runs next
- **System Call Control**: `set_lottery_scheduler(bool enabled)` to toggle between lottery and default scheduling
- **Scheduler Override Protection**: When active, lottery scheduling overrides `sched_setscheduler()` calls
- **Performance Analysis**: Includes benchmarking tools to compare lottery vs. default scheduler performance

## Architecture

The implementation is divided into kernel space and user space components:

### Kernel Space
- Modified scheduler logic in `kernel/sched.c`
- Ticket assignment during process creation
- Random selection algorithm using ticket accumulation
- System call interface for scheduler control

### User Space
- System call test utilities
- Performance benchmarking suite
- CPU-intensive workload testing

## Testing

The project includes two main test programs:

### `system_call_test.c`
Tests the lottery scheduler system call interface with basic process forking and scheduling verification.

### `performance_test.c`
Performs comparative benchmarking:
- Runs CPU-intensive tasks under default scheduler
- Runs identical tasks under lottery scheduler
- Measures and compares execution times

## Algorithm

The lottery selection process:
1. Iterate through all runnable processes
2. Generate a random number between 0 and total ticket count
3. Accumulate tickets as you traverse the process list
4. Select the process where accumulated tickets exceed the random number

## Building and Running

Requires Linux kernel 2.4.27 with modifications and recompilation.

## Project Phase

This is Phase 2 of an operating systems course project (CSE 331), focusing on hands-on kernel scheduling implementation and comparative performance analysis.
