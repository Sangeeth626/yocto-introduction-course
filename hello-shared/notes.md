# Cross-Compiled C Application and Shared Library

## Goal

Build a small C application and a separate shared library for 64-bit ARM Linux
(AArch64), using my x86_64 Linux laptop. Confirm the target architecture and
the dynamic link between the application and library.

Running on an ARM board is optional for this assignment, so I did not run the
program on hardware.

## Basic idea: cross-compilation

My laptop has an x86_64 processor, while this program targets AArch64. A
cross-compiler runs on the laptop but creates program files for the target
processor. I used the Bootlin toolchain with the prefix `aarch64-linux-`.

The C source describes the program's behavior. The compiler and linker turn
that source into AArch64 executable and library files. Because the target and
host processors differ, the resulting `hello` program is not a normal
x86_64 laptop executable.

## Source files

- `main.c` contains `main()` and calls `print_message()`.
- `message.h` declares `print_message()` so `main.c` can use it.
- `message.c` implements `print_message()` and prints
  `Hello from a shared library!`

The header is the function's interface: it tells the compiler the function's
name and signature. The implementation is kept separately in `message.c`.

## Makefile and build

The Makefile records the build steps and dependencies. Running `make` builds:

1. `main.c` into `main.o`.
2. `message.c` into `message.o`.
3. `message.o` into the shared library `libmessage.so`.
4. `main.o` into the executable `hello`, linked against `libmessage.so`.

The `-fPIC` option creates position-independent code for the shared library.
The `-shared` option creates a shared library. `-L. -lmessage` tells the
linker to find `libmessage.so` in the project directory during the build.

The `make clean` rule removes generated files so the next build starts fresh.
Make uses the dependencies in the Makefile to know which outputs to rebuild
when a source file or header changes.

## Runtime library lookup

Linking the executable to a library during the build and finding that library
when the executable runs are separate steps.

The executable records `$ORIGIN` as its runtime search path. `$ORIGIN` means
the directory containing `hello`, so the runtime loader can find
`libmessage.so` beside the executable. This avoids using an absolute path
specific to my laptop.

The program and library also need a compatible target C library on the
AArch64 Linux system. `libmessage.so` depends on `libc.so.6`.

## Verification

- `file hello libmessage.so` identified both files as AArch64; `hello` is a
  dynamically linked executable and `libmessage.so` is a shared object.
- `readelf -d hello` showed `NEEDED: libmessage.so` and the `$ORIGIN` search
  path.
- `readelf -s hello` showed `print_message` as `UND`, meaning it is referenced
  by `hello` but implemented elsewhere.
- `readelf -s libmessage.so` showed `print_message` as a defined function.
- The library's symbol table showed an undefined reference to `puts`, and
  `readelf -d libmessage.so` showed `NEEDED: libc.so.6`. The C library
  supplies the output routine. The compiler optimized the simple `printf`
  call into `puts`.
- `build.log` records the compiler version, clean build commands, and a
  successful build exit status of 0.
- `verification.log` records the architecture and ELF linkage checks.

## Toolchain setup issue

GNU Make was not initially installed on the development laptop. I installed
it with `sudo apt install make`, then repeated the clean build successfully.
