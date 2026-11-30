# OS Lab 5 - Process Management, Linker and Loader

Course: Operating Systems (CSE233), Alamein International University

## Description
Small C programs and shell exercises that demonstrate:
- Process creation with `fork()`
- Starting, stopping, pausing and resuming processes from the shell
- The role of the **linker** (two `.c` files linked into one program)
- The role of the **loader** (inspecting shared libraries with `ldd`)

The written explanations are in [`answers.txt`](answers.txt).

## Project Structure
| File | Purpose |
|------|---------|
| `process_creation.c` | Exercise 1 - `fork()` example |
| `file1.c`, `file2.c` | Exercise 5 - linking two files |
| `simple_program.c` | Exercise 6 - inspected with `ldd` |
| `Makefile` | Builds and runs everything |
| `answers.txt` | Explanations and answers |

## Requirements
- Linux (or WSL / macOS for most parts)
- GCC and Make: `sudo apt install gcc make`

## Usage
```bash
make          # build all programs
make run      # build and run all programs (+ ldd)
make clean    # remove binaries
```
Run a single program: `./process_creation`, `./output_program`, `./simple_program`.

Shell exercises 2-4:
```bash
sleep 300 &            # start in background
jobs                   # list background jobs
ps aux | grep sleep    # find the PID
kill -STOP <PID>       # pause
kill -CONT <PID>       # resume
kill <PID>             # terminate
```

## Author
jana abdalziz

## License
Released under the [MIT License](LICENSE).
