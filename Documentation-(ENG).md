# Math+ — Full Documentation

**Math+** is a universal, user-friendly math library for C (C99+), created ~just for fun~ for needs of coders.
It provides functions for basic and advanced math, works with int, float, double, and supports multilingual help.

Документация на русском: [Documentation (RUS)](https://github.com/Universalingnebula/mathplus/wiki/Documentation-(RUS))

---
## Quick Start

1. Download `math+.h` and `math+.c` into your project.
2. Include the header in your code:
   ```c
   #include "math+.h"
   ```
3. Compile your project together with `math+.c`.
4. Call `info()` or `info_ru()` for a quick reference of all functions.

---

## Table of Contents

- [Basic Types and Conventions](#basic-types-and-conventions)
- [Function List](#function-list)
- [Usage Examples](#usage-examples)
- [Error Handling](#error-handling)
- [Informational Functions](#informational-functions)
- [Extending the Library](#extending-the-library)
- [FAQ](#faq)
- [License](#license)

---

## Basic Types and Conventions

- Each operation is available in three versions for: `int`, `float`, and `double` (suffixes: i, f, d).
- All functions return their result via a pointer (e.g., `plusd(a, b, &res);`).
- If the computation fails, a non-zero error code is returned and the result is not changed.

---

## Function List

### Arithmetic

| Name     | Description       | Example usage                |
|----------|------------------|-----------------------------|
| `plusi`  | Add integers     | `plusi(3, 2, &res);`        |
| `plusf`  | Add floats       | `plusf(3.0f, 2.0f, &res);`  |
| `plusd`  | Add doubles      | `plusd(2.5, 3.7, &res);`    |
| `minusi` | Subtract ints    | etc.                        |
| `multi*` | Multiply         |                             |
| `divi*`  | Divide           |                             |
| `power*` | Power            |                             |

### Special Functions

| Name           | Description            | Example usage                  |
|----------------|-----------------------|--------------------------------|
| `factoriali`   | Factorial             | `factoriali(5, &res);`         |
| `fibonaccii`   | Fibonacci number      | `fibonaccii(10, &res);`        |

### Roots and Logarithms

| Name           | Description               | Example usage                  |
|----------------|--------------------------|--------------------------------|
| `square_rootd` | Square root              | `square_rootd(9.0, &res);`     |
| `logarithmd`   | Natural logarithm        | `logarithmd(10.0, &res);`      |
| `log10d`       | Base-10 logarithm        | `log10d(100.0, &res);`         |

### Trigonometry and Exponentials

| Name         | Description               | Example usage                  |
|--------------|--------------------------|--------------------------------|
| `sin_radd`   | Sine (radians)           | `sin_radd(1.57, &res);`        |
| `cos_radd`   | Cosine (radians)         |                                |
| `tan_radd`   | Tangent (radians)        |                                |
| `expd`       | Exponential              |                                |

### Random Numbers

| Name        | Description                   | Example usage              |
|-------------|------------------------------|---------------------------|
| `randomi`   | Random int (0..RAND_MAX)     | `randomi(&res);`          |
| `randomd`   | Random double in [0..1)      | `randomd(&res);`          |
| `randomf`   | Random float in [0..1)       | `randomf(&res);`          |

### Informational Functions

| Name        | Description                  |
|-------------|-----------------------------|
| `info()`    | Help in English             |
| `info_ru()` | Help in Russian             |

**See `math+.h` for the full function list.**

---

## Usage Examples

```c
#include "math+.h"
#include <stdio.h>

int main() {
    double sum;
    plusd(2.0, 3.0, &sum);
    printf("2.0 + 3.0 = %lf\n", sum);

    int fact;
    factoriali(5, &fact);
    printf("5! = %d\n", fact);

    int fib;
    fibonaccii(10, &fib);
    printf("10th Fibonacci number: %d\n", fib);

    info(); // Show help in English
    return 0;
}
```

---

## Error Handling

- All functions return int: 0 means success, other values indicate an error.
- If the input is invalid (e.g., division by zero), the result is not updated and the function returns an error code.
- Example:

```c
double res;
if (divd(1.0, 0.0, &res) != 0) {
    printf("Error: division by zero!\n");
}
```

---

## Informational Functions

- `info()` — prints a list of all available functions and their descriptions (English).
- `info_ru()` — the same, but in Russian.
- Use these functions in your program for quick reference.

---

## Extending the Library

- To add a new function:
  1. Declare it in `math+.h`, implement it in `math+.c`.
  2. Use the same conventions: type suffix, result by pointer, int return code.
- For more advanced features (e.g., vector math, statistics), consider a separate file (e.g., `mathplus_vector.h`).

---

## FAQ

**Q:** Can I use this library in a commercial project?  
**A:** Yes, as long as you comply with the GPL v3 license.

**Q:** How do I add my own function?  
**A:** See any existing function in the source code and follow its structure.

**Q:** How to list all available functions?  
**A:** Call `info()` or `info_ru()`.

**Q:** What should I do if there’s an error?  
**A:** Check the return code. See “Error Handling” above for details.

---

## License

GNU General Public License v3.0  
You may use, modify, and distribute this library freely under the terms of the license.

---

**Math+** — your mini math lab for C!