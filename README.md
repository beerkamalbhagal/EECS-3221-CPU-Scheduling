# EECS 3221 - CPU Scheduling Algorithms

This project implements five fundamental CPU scheduling algorithms and evaluates their performance by calculating average waiting time, turnaround time, and response time.

## Implemented Algorithms

| Algorithm | Description |
|---|---|
| **FCFS** | First-Come, First-Served scheduling. |
| **SJF** | Shortest Job First scheduling. |
| **Priority** | Non-preemptive Priority Scheduling. |
| **RR** | Round-Robin scheduling with a 10 ms time quantum. |
| **Priority RR** | Priority Scheduling with Round-Robin scheduling among tasks of equal priority, using a 10 ms time quantum. |

## Requirements

- GCC compiler
- GNU Make

## Building the Project

### 1. Clone the Repository

```bash
git clone https://github.com/beerkamalbhagal/EECS-3221-CPU-Scheduling.git
cd EECS-3221-CPU-Scheduling
```

### 2. Build and Run the Scheduling Algorithms

Each scheduling algorithm can be compiled and executed independently using the provided Makefile.

**FCFS – First-Come, First-Served**
```bash
make fcfs
./fcfs schedule.txt
```

**SJF – Shortest Job First**
```bash
make sjf
./sjf schedule.txt
```

**Priority Scheduling**
```bash
make priority
./priority schedule.txt
```

**RR – Round-Robin**
```bash
make rr
./rr schedule.txt
```

**Priority RR – Priority Round-Robin**
```bash
make priority_rr
./priority_rr schedule.txt
```

Replace `schedule.txt` with another valid input file to test different task configurations.

## Input Format

Each task is defined using the following format:

```text
[Task Name], [Priority], [CPU Burst]
```

### Example Input

```text
T1, 4, 20
T2, 2, 25
T3, 3, 25
T4, 3, 15
T5, 10, 10
```

**Input Assumptions:**
- All tasks are assumed to arrive at time 0.
- Priorities range from 1–10.
- Higher numerical values represent higher priorities.
- CPU burst times are specified in milliseconds.

## Performance Metrics

Each scheduling algorithm calculates the following performance metrics:

| Metric | Description |
|---|---|
| **Waiting Time** | Total time a task spends waiting in the ready queue before execution or between CPU allocations. |
| **Turnaround Time** | Total elapsed time from task arrival to task completion. |
| **Response Time** | Time elapsed between task arrival and its first CPU execution. |

The simulator calculates the average waiting time, average turnaround time, and average response time to evaluate and compare the scheduling algorithms.

## Testing and Grading

The repository includes reference output files and a grading script to verify the scheduling implementations.

### Running the Grader

Execute the following commands from the project directory:

```bash
chmod +x grader_student.sh
./grader_student.sh
```

The grading script runs the provided tests against the scheduling implementations and helps verify their expected behaviour.

### Cleaning the Build

To remove compiled object files and executables before rebuilding, run:

```bash
make clean
```

## Repository Contents

The repository includes:

- C source files implementing the five scheduling algorithms.
- Makefile for compiling individual scheduling implementations.
- Input schedule files for testing different task configurations.
- Reference output files for comparing scheduling results.
- `grader_student.sh` for automated testing and validation.
