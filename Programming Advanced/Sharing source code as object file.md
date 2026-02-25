# Sharing source code as object file

Below is a minimal, step‑by‑step example on Linux using GCC. It shows how to:

- write a library implementation (`mylib.c`)
- write its public header (`mylib.h`)
- build a static library (`libmylib.a`)
- write a user program (`main.c`) that uses the API
- compile and link the user program against the library

You can adapt paths/names as needed.

* * *

## 1\. Create the library source file

**File: `mylib.c`**

```c
// mylib.c - implementation, you keep this private

#include "mylib.h"
#include <stdio.h>

static int internal_state = 0;   // not visible outside this file

void mylib_init(int initial_value)
{
    internal_state = initial_value;
    printf("[mylib] initialized with %d\n", internal_value);
}

int mylib_add(int x)
{
    internal_state += x;
    return internal_state;
}
```

* * *

## 2\. Create the library header (the API)

**File: `mylib.h`**

```c
// mylib.h - public API, you ship this + libmylib.a to users

#ifndef MYLIB_H
#define MYLIB_H

// Initialize internal state
void mylib_init(int initial_value);

// Add to internal state and return the new value
int mylib_add(int x);

#endif  // MYLIB_H
```

Users will see only this file and the compiled library. They do **not** need `mylib.c`.

* * *

## 3\. Compile the library

From the terminal in the same directory:

```bash
# 1) Compile implementation to object file
gcc -c -O2 -Wall mylib.c -o mylib.o

# 2) Create a static library archive
ar rcs libmylib.a mylib.o
```

Now you have:

- `libmylib.a` ← the **library** you can distribute
- `mylib.h` ← the **API header** you distribute
- `mylib.c` ← keep this private if you don’t want to share code

* * *

## 4\. Create a user program that uses the library

**File: `main.c`**

```c
// main.c - user program, only needs mylib.h and libmylib.a

#include <stdio.h>
#include "mylib.h"

int main(void)
{
    mylib_init(10);          // start internal state at 10

    int result1 = mylib_add(5);
    int result2 = mylib_add(7);

    printf("Result1 = %d\n", result1);  // 15
    printf("Result2 = %d\n", result2);  // 22

    return 0;
}
```

Note: `main.c` does **not** include or know about `mylib.c`.

* * *

## 5\. Compile and link the user program with the library

```bash
# Compile main.c and link against libmylib.a in the current directory
gcc main.c -L. -lmylib -o main
```

Explanation:

- `-L.` tells the linker to search for libraries in the current directory.
- `-lmylib` links with `libmylib.a` (GCC prefixes `lib` and appends `.a` automatically).

* * *

## 6\. Run and test

```bash
./main
```

Expected output (similar):

```text
[mylib] initialized with 10
Result1 = 15
Result2 = 22
```

* * *

## 7\. What you give to users

To share your functionality without exposing source:

- **Give them:**
    - `libmylib.a` (or a shared `libmylib.so` if you prefer)
    - `mylib.h`
    - brief documentation / examples
- **Keep private:**
    - `mylib.c`
    - any other internal source files

They will:

```bash
gcc their_code.c -I/path/to/headers -L/path/to/libs -lmylib -o their_app
```

If you want a shared library version instead of static, I can add the exact commands for `libmylib.so` as well.