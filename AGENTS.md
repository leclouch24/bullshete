## Cursor Cloud specific instructions

This repository contains a single C program (`6.cpp`) that finds the 3 largest numbers in an array.

### Build & Run

```bash
g++ 6.cpp -o 6 -Wall -Wextra
printf '5\n10\n25\n7\n42\n18\n' | ./6
```

### Notes

- The file uses a `.cpp` extension but is pure C code (`#include <stdio.h>`). Both `gcc` and `g++` compile it successfully.
- There is no build system (no Makefile, CMake, etc.), no package manager, no test framework, and no external dependencies. The only requirement is a C/C++ compiler (`g++` or `gcc`), which is pre-installed in the VM.
- Compilation with `-Wall -Wextra` and zero warnings serves as the lint/quality check.
- The compiled binary (`6`) should not be committed to the repository.
