## 1. `M_PI` (exercise 09)
 
**What it is:** the value of π, defined as a constant in `math.h`.
 
**How to use it (Linux / Pop!_OS):** just include `math.h`. No `#define` needed.
 
```c
#include <stdio.h>
#include <math.h>
 
int main() {
    double graus = 90;
    double radianos = graus * M_PI / 180;
    printf("%.2f\n", radianos);   // 1.57
    return 0;
}
```
 
```
gcc -o teste ex09.c
```
 
**Remember:**
- `M_PI` is **not** standard C. glibc provides it by default, but it's hidden with `-std=c11` / `-std=c99`.
- `#define _USE_MATH_DEFINES` is only for **Windows (MSVC)**, and it must come **before** `#include <math.h>`.
- Never write `#define M_PI` without a value, because it becomes empty and breaks your code.
- Portable fallback, if `M_PI` is ever missing:
```c
#ifndef M_PI
#define M_PI 3.14159265358979323846
#endif
```
 
## 2. `-lm` (exercise 11)
 
**What it is:** a linker flag meaning "link the **m**ath library" (`libm`).
 
**When to use it:** whenever you call a **function** from `math.h` (`pow`, `sqrt`, `sin`, `cos`, `log`…).
 
```c
#include <stdio.h>
#include <math.h>
 
int main() {
    double raio = 2.0;
    double area = M_PI * pow(raio, 2.0);
    printf("%.2f\n", area);   // 12.57
    return 0;
}
```
 
```
gcc -o teste ex11.c -lm
```
 
**Why it's needed:**
- `#include <math.h>` → *declares* `pow` (tells the compiler it exists).
- `-lm` → gives the linker the actual *code* of `pow`.
- Without it: `undefined reference to 'pow'`, an error from `ld`, the linker.
**Remember:**
- Put `-lm` **at the end** of the command.
- Constants like `M_PI` don't need `-lm`, only functions do.
- `man 3 pow` shows "Link with -lm" at the top.
## Quick summary
 
| You use…             | Need `#include <math.h>` | Need `-lm` |
|----------------------|:------------------------:|:----------:|
| `M_PI` only          | ✅                       | ❌         |
| `pow`, `sqrt`, `sin`… | ✅                       | ✅         |
