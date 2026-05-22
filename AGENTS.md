## Cursor Cloud specific instructions

This repository contains a single C file (`6.cpp`) — a console program that finds the 3 largest numbers in a user-input array (comments in Indonesian).

### Build & Run

```bash
g++ 6.cpp -o 6 -Wall -Wextra
echo "5\n10\n25\n7\n42\n18" | ./6
```

The program reads from stdin: first the number of elements, then each element. It requires at least 3 elements.

### Notes

- The file uses a `.cpp` extension but is pure C (`#include <stdio.h>`). Both `gcc` and `g++` work.
- No package manager, build system, linter, or test framework is present. Compilation with `-Wall -Wextra` and zero warnings serves as the lint check.
- The compiled binary (`6`) is gitignored implicitly (no `.gitignore` exists, but it should not be committed).
