# Hospital Patient Triage & Bed Allocator

## OS Lab Project (FAST NUCES)

This project simulates a hospital emergency system using Operating System concepts.

## Features
- Shell scripting (triage, start, stop, stress test)
- Process management (fork, execv, waitpid, SIGCHLD)
- IPC (FIFO + Shared Memory)
- Stress testing with 20 concurrent patients

## How to Run
```bash
make all
make run
./scripts/triage.sh Ali 21 9
make test
