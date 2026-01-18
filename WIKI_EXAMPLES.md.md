# Examples

This page contains practical examples demonstrating B programming language concepts, from basic programs to advanced techniques. Each example includes the B source code, explanation of key concepts, and the generated C output.

---

## Hello World

The classic "Hello World" program demonstrates basic output and program structure.

### B Source Code
```b
main() {
    printf("hello world*n");
}
```

### Key Concepts
- **Function Definition**: `main()` is the entry point
- **Library Functions**: `printf()` from `libb.a`
- **String Literals**: `"hello world*n"` with `*n` for newline

### Generated C Code
```c
#include <stdio.h>
typedef intptr_t word;
typedef uintptr_t uword;

static word b_printf(word s) {
    const char *str = (const char*)B_CPTR(s);
    return printf(str);
}

word main(void) {
    return b_printf((word)"hello world\n");
}
```

### Running the Program
```bash
$ ./bcc hello.b -o hello
$ ./hello
hello world
```

---

## Factorial Function

Demonstrates recursive functions and mathematical computation.

### B Source Code
```b
main() {
    auto n;
    n = 5;
    printf("factorial of %d is %d*n", n, factorial(n));
}

factorial(n) {
    if (n <= 1) {
        return 1;
    }
    return n * factorial(n - 1);
}
```

### Key Concepts
- **Function Parameters**: No type declarations needed
- **Recursion**: Functions can call themselves
- **Return Values**: Implicit word-sized return
- **Mathematical Operations**: Standard arithmetic operators

### Generated C Code
```c
#include <stdio.h>
typedef intptr_t word;
typedef uintptr_t uword;

static word b_printf(word fmt, ...) {
    /* Formatted print implementation */
}

word factorial(word n) {
    if (n <= 1) {
        return 1;
    }
    return n * factorial(n - 1);
}

word main(void) {
    word n = 5;
    return b_printf((word)"factorial of %d is %d\n", n, factorial(n));
}
```

### Running the Program
```bash
$ ./bcc factorial.b -o factorial
$ ./factorial
factorial of 5 is 120
```

---

## Recursion: Printing Numbers Digit by Digit

This simplified version of the library `putnum` shows recursive digit output (works for `n > 0`):
```b
putnumb(n) {
    auto a;
    if (a = n/10)        /* assignment, not equality test */
        putnumb(a);      /* recursive */
    putchar(n%10 + '0');
}

main() {
    putnumb(1234);
    putchar('*n');
}
```

**How it works:** `a` receives the quotient `n/10`; if non-zero, recurse to print higher-order digits first. As recursion unwinds, each call prints its trailing digit, yielding the full number in order.

### Running the Program
```bash
$ ./bcc putnumb.b -o putnumb
$ ./putnumb
1234
```

---

## Argument Passing by Value vs Address (Swapping)

B uses call-by-value; to mutate caller variables you must pass addresses. This swap example illustrates the pattern:
```b
main() {
    auto a, b;

    a = 3;
    b = 7;

    putnum(a); putchar(' ');
    putnum(b); putchar('*n');

    flip(&a, &b);  /* pass addresses explicitly */

    putnum(a); putchar(' ');
    putnum(b); putchar('*n');
}

flip(x, y) {
    auto t;
    t = *x;
    *x = *y;
    *y = t;
}
```

Expected output:
```
3 7
7 3
```

**Key point:** a naive `flip(a, b)` only swaps copies; you must pass `&a` and `&b` and dereference inside `flip`.

---

## Calling Fortran/GMAP via `callf`

Use `callf` to invoke linked Fortran (or C shims) that expect addresses. This mirrors the classic B manual guidance:
```b
/* Fortran stub (or C shim) must be linked in, e.g.:
      subroutine fswap(a,b)
      integer a,b,t
      t = a
      a = b
      b = t
      return
      end
*/

flip(x, y) {
    callf("fswap", x, y);    /* pass addresses to Fortran */
}

main() {
    auto a, b;
    a = 3; b = 7;
    flip(&a, &b);
    printf("%d %d*n", a, b); /* prints: 7 3 */
}
```

**Notes:** scalars must be passed by address; constants require a temporary (`t=0; callf("ftime", &t)`); floating-point returns should be passed back via an output argument rather than a function return.

### Linking real Fortran: `B_CALLF_LIB` quickstart
1. Save `shim.f90`:
   ```fortran
         subroutine sin2(x,y)
         real(8) x
         integer(8) y
         y = nint(sin(x) * 10000.0d0)  ! scaled to fit B's 16-bit print range
         return
         end

         subroutine itimez(t)
         integer(8) t
         integer values(8)
         call date_and_time(values=values)
         t = values(5)*100 + values(6)   ! HHMM fits signed 16-bit
         return
         end
   ```
2. Build a shared lib: `gfortran -shared -fPIC shim.f90 -o libtssshim.so`
3. Run your B program with the library preloaded for `callf`:  
   `B_CALLF_LIB=./libtssshim.so ./your_program`

`callf` will then resolve `sin2`/`itimez` via `dlsym` (tries both `name` and `name_`).

---

## Canonical Programs from the B Tutorial (Sections 11–28)

> Adapted from Dennis Ritchie's B tutorial ([btut](https://www.nokia.com/bell-labs/about/dennis-m-ritchie/btut.html)). These are the reference examples used throughout the manual.

1. **echo_line_goto.b** (Section 11 — if/goto/labels) — Echo one line via labels and explicit goto.  
2. **echo_line_nested.b** (Section 13 — nested calls) — Echo one line using nested `putchar(getchar())`.  
3. **echo_line_while.b** (Section 14 — `while`, assignment in expressions) — Echo one line without the trailing newline.  
4. **split_words.b** (Section 15 — nested while, null statement, exit) — Print each word of a line on its own line.  
5. **min_if_else.b** (Section 16 — `else`) — Minimum of two numbers with if/else.  
6. **min_conditional.b** (Section 16 — `?:`) — Minimum using the conditional expression.  
7. **count_chars.b** (Section 17 — unary operators) — Count characters in a line with `++`.  
8. **prefix_postfix.b** (Section 17 — prefix vs postfix) — Show the difference between `++k` and `k++`.  
9. **pack_chars_basic.b** (Section 18 — bit operators) — Pack four 9-bit chars into one word with shifts and `|`.  
10. **pack_chars_assignops.b** (Section 19 — assignment operators) — Same as #9 using `=-` and `=|`.  
11. **vector_sum.b** (Section 20 — vectors) — Initialize a vector and sum its elements.  
12. **find_zero.b** (Section 20 — increment in subscript) — Find first zero element with `++i` in the subscript.  
13. **external_vector.b** (Section 21 — external vectors) — Access and print an extern vector with initialization.  
14. **pointer_trap.b** (Section 22 — addressing) — Show pointer aliasing when assigning arrays.  
15. **string_copy.b** (Section 23 — strings) — Copy a string using `char`/`lchar`.  
16. **line_copy.b** (Section 25 — `getstr`/`putstr`) — Copy one input line to output.  
17. **file_copy.b** (Section 28 — file I/O) — Copy a file with `openr`/`openw` + `getchar`/`putchar`.  
18. **io_prompt.b** (Section 28 — `flush`, `reread`) — Read command line via `reread`, prompt with `flush`, echo.  
19. **command_switch.b** (Section 26 — `switch`/`break`) — Simple command dispatcher with fall-through cases.  

---

### Complete Listings

#### echo_line_goto.b (Section 11)
```b
main() {
    auto c;
read:
    c = getchar();
    putchar(c);
    if (c != '*n') goto read;
}
```

#### echo_line_nested.b (Section 13)
```b
main() {
read:
    if (putchar(getchar()) != '*n')
        goto read;
}
```

#### echo_line_while.b (Section 14)
```b
main() {
    auto c;
    while ((c = getchar()) != '*n')
        putchar(c);
}
```

#### split_words.b (Section 15)
```b
main() {
    auto c;
    while (1) {
        while ((c = getchar()) != ' ')
            if (putchar(c) == '*n') exit();

        putchar('*n');

        while ((c = getchar()) == ' ');
        if (putchar(c) == '*n') exit();
    }
}
```

#### min_if_else.b (Section 16)
```b
main() {
    auto a, b, x;
    a = 5;
    b = 9;

    if (a < b)
        x = a;
    else
        x = b;

    putnum(x);
    putchar('*n');
}
```

#### min_conditional.b (Section 16)
```b
main() {
    auto a, b, x;
    a = 5;
    b = 9;

    x = a < b ? a : b;

    putnum(x);
    putchar('*n');
}
```

#### count_chars.b (Section 17)
```b
main() {
    auto k;
    k = 0;
    while (getchar() != '*n')
        ++k;
    putnum(k);
    putchar('*n');
}
```

#### prefix_postfix.b (Section 17)
```b
main() {
    auto k, x;

    k = 5;
    x = ++k;
    putnum(x); putchar(' ');
    putnum(k); putchar('*n');

    k = 5;
    x = k++;
    putnum(x); putchar(' ');
    putnum(k); putchar('*n');
}
```

#### pack_chars_basic.b (Section 18)
```b
main() {
    auto c, i;
    c = 0;
    i = 36;

    while ((i = i - 9) >= 0)
        c = c | getchar() << i;

    putnum(c);
    putchar('*n');
}
```

#### pack_chars_assignops.b (Section 19)
```b
main() {
    auto c, i;

    c = 0;
    i = 36;
    while ((i =- 9) >= 0)
        c =| getchar() << i;

    putnum(c);
    putchar('*n');
}
```

#### vector_sum.b (Section 20)
```b
main() {
    auto v[10], i, sum;

    i = 0;
    while (i <= 10) {
        v[i] = i;
        i++;
    }

    sum = 0;
    i = 0;
    while (i <= 10)
        sum =+ v[i++];

    putnum(sum);
    putchar('*n');
}
```

#### find_zero.b (Section 20)
```b
main() {
    auto v[10], i;

    v[0] = 0;
    i = -1;
    while (v[++i]);
    putnum(i);
    putchar('*n');
}
```

#### external_vector.b (Section 21)
```b
main() {
    extrn v;
    auto i;

    i = 0;
    while (i <= 10) {
        putnum(v[i]);
        putchar(' ');
        i++;
    }
    putchar('*n');
}

v[10] 'hi!', 1, 2, 3, 0777;
```

#### pointer_trap.b (Section 22)
```b
main() {
    auto u[2], v[2];

    u[0] = 1;
    v[0] = 9;

    u = v;
    v[0] = 99;

    putnum(u[0]);
    putchar('*n');
}
```

#### string_copy.b (Section 23)
```b
strcopy(s1, s2) {
    auto i;
    i = 0;
    while (lchar(s1,i,char(s2,i)) != '*e')
        i++;
}

main() {
    extrn s1, s2, s3;
    strcopy(s3, s2);
    putstr(s3);
    putchar('*n');
}

s1 "hello";
s2 "world";
s3[10];
```

#### line_copy.b (Section 25)
```b
main() {
    auto s[80];
    putstr(getstr(s));
    putchar('*n');
}
```

#### file_copy.b (Section 28)
```b
main() {
    auto c;
    openr(5, "infile");
    openw(6, "outfile");

    while ((c = getchar()) != '*e')
        putchar(c);
}
```

#### io_prompt.b (Section 28)
```b
main() {
    auto s[80];
    reread();
    getstr(s);

    putstr("command: ");
    putstr(s);
    putchar('*n');

    putstr("type a line: ");
    flush();
    getstr(s);
}
```

#### command_switch.b (Section 26)
```b
main() {
    auto c;
    putchar('>');
    c = getchar();

    switch (c) {
    case 'p': case 'P':
        putstr("print");
        putchar('*n');
        break;

    case 's': case 'S':
        putstr("substitute");
        putchar('*n');
        putstr("print");
        putchar('*n');
        break;

    case 'd': case 'D':
        putstr("delete");
        putchar('*n');
        break;

    case '*n':
        break;

    default:
        putstr("error");
        putchar('*n');
    }
}
```


```b
/* Drive TSS SYSTEM? by writing to output unit -1 */
main() {
    extrn wr.unit;
    auto opts, fname;

    opts = "(w)";
    fname = "file";

    wr.unit = -1;                    // send output to TSS SYSTEM? unit
    printf("./rj %s ident;%s*n", opts, fname);
}
```

---

## TSS System Call Smoke Test

Minimal check that `system` executes a command line and how to decode the wait status:
```b
main() {
    auto rc, ec;
    rc = system("/bin/echo hello TSS*n");
    ec = (rc >> 8) & 0377;
    printf("wait status=%d, exit=%d*n", rc, ec);
}
```

Expected output:
```
hello TSS
wait status=0, exit=0
```

## Character Processing

Demonstrates string manipulation and character operations.

### B Source Code
```b
main() {
    auto s;
    s = "hello world*e";

    auto up 100;
    auto rev 100;

    printf("original: %s*n", s);
    printf("length: %d*n", length(s));

    to_upper(s, up);
    printf("uppercase: %s*n", up);

    reverse(s, rev);
    printf("reversed: %s*n", rev);
}

length(s) {
    auto i;
    i = 0;
    while (char(s, i) != '*e') {
        i =+ 1;
    }
    return i;
}

to_upper(src, dst) {
    auto i;
    auto c;

    i = 0;
    while ((c = char(src, i)) != '*e') {
        if (c >= `a' && c <= `z')
            c = c - (`a' - `A');
        lchar(dst, i, c);
        i =+ 1;
    }
    lchar(dst, i, '*e');
}

reverse(src, dst) {
    auto len;
    auto i;

    len = length(src);
    i = 0;

    while (i < len) {
        lchar(dst, i, char(src, len - 1 - i));
        i =+ 1;
    }
    lchar(dst, i, '*e');
}
```

### Key Concepts
- **String Handling**: B-style strings with `*e` termination
- **Character Access**: `char()` and `lchar()` functions
- **Array Operations**: Word arrays for string storage
- **Loop Constructs**: `while` loops for iteration
- **Function Calls**: Passing arrays between functions

### Generated C Code
```c
#include <stdio.h>
typedef intptr_t word;
typedef uintptr_t uword;

#define B_CPTR(w) ((uword)(w))

static word b_char(word s, word i) {
    return ((char*)B_CPTR(s))[i];
}

static word b_lchar(word s, word i, word c) {
    ((char*)B_CPTR(s))[i] = c;
    return s;
}

word length(word s) {
    word i = 0;
    while (b_char(s, i) != 4) {  // *e = ASCII 4 (EOT)
        i = i + 1;
    }
    return i;
}

word to_upper(word s) {
    word result[100];
    word i = 0;
    word c;

    while ((c = b_char(s, i)) != 4) {
        if (c >= 'a' && c <= 'z') {
            c = c - ('a' - 'A');
        }
        b_lchar(result, i, c);
        i = i + 1;
    }
    b_lchar(result, i, 4);
    return (word)result;
}

word length(word s) {
    word i = 0;
    while (b_char(s, i) != 4) {  // *e = ASCII 4 (EOT)
        i = i + 1;
    }
    return i;
}

word to_upper(word src, word dst) {
    word i = 0;
    word c;

    while ((c = b_char(src, i)) != 4) {
        if (c >= 'a' && c <= 'z') {
            c = c - ('a' - 'A');
        }
        b_lchar(dst, i, c);
        i = i + 1;
    }
    b_lchar(dst, i, 4);
}

word reverse(word src, word dst) {
    word len = length(src);
    word i = 0;

    while (i < len) {
        b_lchar(dst, i, b_char(src, len - 1 - i));
        i = i + 1;
    }
    b_lchar(dst, i, 4);
}

word main(void) {
    word s = (word)"hello world*e";  // String literal address
    word up[100];
    word rev[100];

    b_printf((word)"original: %s\n", s);
    b_printf((word)"length: %d\n", length(s));

    to_upper(s, up);
    b_printf((word)"uppercase: %s\n", up);

    reverse(s, rev);
    b_printf((word)"reversed: %s\n", rev);
    return 0;
}
```

### Running the Program
```bash
$ ./bcc char_proc.b -o char_proc
$ ./char_proc
original: hello world
length: 11
uppercase: HELLO WORLD
reversed: dlrow olleh
```

---

## Array Operations

Demonstrates vector (array) operations and manipulation.

### B Source Code
```b
main() {
    auto numbers 10;
    auto size;
    size = 0;

    // Fill array
    while (size < 10) {
        numbers[size] = size * size;
        size =+ 1;
    }

    printf("array contents:*n");
    print_array(numbers, size);

    printf("sum: %d*n", sum_array(numbers, size));
    printf("max: %d*n", max_array(numbers, size));
    printf("average: %d*n", average_array(numbers, size));

    reverse_array(numbers, size);
    printf("reversed:*n");
    print_array(numbers, size);
}

print_array(arr, size) {
    auto i;
    i = 0;
    while (i < size) {
        printf("  [%d] = %d*n", i, arr[i]);
        i =+ 1;
    }
}

sum_array(arr, size) {
    auto sum;
    sum = 0;
    auto i;
    i = 0;
    while (i < size) {
        sum =+ arr[i];
        i =+ 1;
    }
    return sum;
}

max_array(arr, size) {
    if (size == 0) return 0;

    auto max;
    max = arr[0];
    auto i;
    i = 1;
    while (i < size) {
        if (arr[i] > max) {
            max = arr[i];
        }
        i =+ 1;
    }
    return max;
}

average_array(arr, size) {
    if (size == 0) return 0;
    return sum_array(arr, size) / size;
}

reverse_array(arr, size) {
    auto i;
    i = 0;
    auto j;
    j = size - 1;
    while (i < j) {
        auto temp;
        temp = arr[i];
        arr[i] = arr[j];
        arr[j] = temp;
        i =+ 1;
        j =- 1;
    }
}
```

### Key Concepts
- **Array Declaration**: `auto numbers 10;` creates vector of size 10
- **Array Indexing**: `arr[i]` accesses elements (0-based)
- **Pass by Reference**: Arrays are passed by reference automatically
- **Array Bounds**: No automatic bounds checking in B
- **Multiple Functions**: Modular design with separate functions

### Generated C Code
```c
#include <stdio.h>
typedef intptr_t word;
typedef uintptr_t uword;

word print_array(word arr, word size) {
    word i = 0;
    while (i < size) {
        word *array_ptr = (word*)B_CPTR(arr);
        b_printf((word)"  [%d] = %d\n", i, array_ptr[i]);
        i = i + 1;
    }
    return 0;
}

word sum_array(word arr, word size) {
    word sum = 0;
    word i = 0;
    word *array_ptr = (word*)B_CPTR(arr);

    while (i < size) {
        sum = sum + array_ptr[i];
        i = i + 1;
    }
    return sum;
}

word main(void) {
    word numbers[10];
    word size = 0;

    // Fill array
    while (size < 10) {
        numbers[size] = size * size;
        size = size + 1;
    }

    b_printf((word)"array contents:\n");
    print_array((word)numbers, size);

    b_printf((word)"sum: %d\n", sum_array((word)numbers, size));
    return 0;
}
```

### Running the Program
```bash
$ ./bcc arrays.b -o arrays
$ ./arrays
array contents:
  [0] = 0
  [1] = 1
  [2] = 4
  [3] = 9
  [4] = 16
  [5] = 25
  [6] = 36
  [7] = 49
  [8] = 64
  [9] = 81
sum: 285
max: 81
average: 28
reversed:
  [0] = 81
  [1] = 64
  [2] = 49
  [3] = 36
  [4] = 25
  [5] = 16
  [6] = 9
  [7] = 4
  [8] = 1
  [9] = 0
```

---

## Control Flow Examples

### Conditional Processing

```b
main() {
    auto score;
    score = 85;

    if (score >= 90) {
        printf("grade: A*n");
    } else if (score >= 80) {
        printf("grade: B*n");
    } else if (score >= 70) {
        printf("grade: C*n");
    } else {
        printf("grade: F*n");
    }
}
```

### Loop Constructs

```b
main() {
    auto i;
    i = 0;

    // While loop
    printf("while loop:*n");
    while (i < 5) {
        printf("  i = %d*n", i);
        i =+ 1;
    }

    // Do-while equivalent (using while)
    printf("countdown:*n");
    i = 5;
    while (i > 0) {
        printf("  %d*n", i);
        i =- 1;
    }
    printf("  blast off!*n");
}
```

---

## Control Flow Example

```b
main() {
    auto choice;
    choice = 2;

    printf("menu choice: %d*n", choice);

    if (choice == 1)
        printf("option 1 selected*n");
    else if (choice == 2)
        printf("option 2 selected*n");
    else if (choice == 3)
        printf("option 3 selected*n");
    else
        printf("invalid choice*n");
}
```

**Key Concepts:**
- **If-Else Chains**: Multi-way branching using conditional statements
- **Comparison Operators**: `==` for equality testing
- **Logical Flow**: Sequential evaluation of conditions

---

## File I/O Example

```b
main() {
    auto fd;
    auto buf 100;
    auto n;

    fd = creat("example.txt", 0644);
    if (fd < 0) {
        printf("cannot create file*n");
        return 1;
    }

    write(fd, "Hello*n", 6);
    close(fd);

    fd = open("example.txt", 0);
    if (fd < 0) {
        printf("cannot open file*n");
        return 1;
    }

    n = read(fd, buf, 99);
    if (n < 0) {
        printf("read error*n");
        close(fd);
        return 1;
    }

    /* terminate so %s printing is safe in a B-style *e string world */
    lchar(buf, n, '*e');

    printf("read %d bytes: %s*n", n, buf);
    close(fd);
    return 0;
}
```

---

## Function Examples

### Function with Multiple Parameters

```b
main() {
    printf("area of rectangle: %d*n", rectangle_area(10, 5));
    printf("area of circle: %d*n", circle_area(7));
}

rectangle_area(width, height) {
    return width * height;
}

circle_area(radius) {
    // Approximate pi as 3
    return 3 * radius * radius;
}
```

### Recursive Functions

```b
main() {
    printf("fibonacci(10) = %d*n", fibonacci(10));
    printf("gcd(48, 18) = %d*n", gcd(48, 18));
}

fibonacci(n) {
    if (n <= 1) {
        return n;
    }
    return fibonacci(n - 1) + fibonacci(n - 2);
}

gcd(a, b) {
    if (b == 0) {
        return a;
    }
    return gcd(b, a % b);
}
```

---

## Advanced Examples

### Simple Calculator

```b
main() {
    auto op;
    op = `+';
    auto a;
    a = 10;
    auto b;
    b = 5;

    printf("%d %c %d = ", a, op, b);

    if (op == `+')
        printf("%d", a + b);
    else if (op == `-')
        printf("%d", a - b);
    else if (op == `*')
        printf("%d", a * b);
    else if (op == `/') {
        if (b != 0) printf("%d", a / b);
        else printf("division by zero");
    } else
        printf("unknown operator");

    printf("*n");
}
```

### Prime Number Checker

```b
main() {
    auto n;
    n = 17;
    if (is_prime(n)) {
        printf("%d is prime*n", n);
    } else {
        printf("%d is not prime*n", n);
    }
}

is_prime(n) {
    if (n <= 1) return 0;
    if (n <= 3) return 1;
    if (n % 2 == 0 || n % 3 == 0) return 0;

    auto i;
    i = 5;
    while (i * i <= n) {
        if (n % i == 0 || n % (i + 2) == 0) {
            return 0;
        }
        i =+ 6;
    }
    return 1;
}
```

### String Tokenization

```b
main() {
    auto s;
    s = "hello world from b*e";

    printf("original: %s*n", s);
    printf("words:*n");
    print_words(s);
}

print_words(s) {
    auto i;
    auto c;
    auto inword;

    i = 0;
    inword = 0;

    while ((c = char(s, i)) != '*e') {
        if (c != ` ' && c != `*t' && c != `*n') {
            if (!inword) {
                printf("  ");
                inword = 1;
            }
            putchr(c);
        } else {
            if (inword) {
                printf("*n");
                inword = 0;
            }
        }
        i =+ 1;
    }

    if (inword)
        printf("*n");
}
```

---

## Error Handling Examples

### Safe Array Access

```b
main() {
    auto arr 5;
    auto index;
    index = 10;  // Out of bounds!

    // Safe access with bounds checking
    if (safe_set(arr, 5, index, 42)) {
        printf("set arr[%d] = %d*n", index, 42);
    } else {
        printf("index %d out of bounds*n", index);
    }

    auto value;
    if (safe_get(arr, 5, 2, &value)) {
        printf("arr[2] = %d*n", value);
    }
}

safe_set(arr, size, index, value) {
    if (index < 0 || index >= size) {
        return 0;  // Error
    }
    arr[index] = value;
    return 1;  // Success
}

safe_get(arr, size, index, result) {
    if (index < 0 || index >= size) {
        return 0;  // Error
    }
    *result = arr[index];
    return 1;  // Success
}
```

### File Operation Error Handling

```b
main() {
    auto filename 20;
    filename[0]=`d'; filename[1]=`a'; filename[2]=`t'; filename[3]=`a';
    filename[4]=`.'; filename[5]=`t'; filename[6]=`x'; filename[7]=`t';
    filename[8]='*e';
    auto buffer 100;

    if (!safe_write_file(filename, "hello world*n", 12)) {
        printf("failed to write file*n");
        return 1;
    }

    if (!safe_read_file(filename, buffer, 100)) {
        printf("failed to read file*n");
        return 1;
    }

    printf("file contents: %s", buffer);
    return 0;
}

safe_write_file(filename, data, size) {
    auto fd;
    fd = creat(filename, 0644);
    if (fd < 0) return 0;

    if (write(fd, data, size) != size) {
        close(fd);
        return 0;
    }

    if (close(fd) < 0) return 0;
    return 1;
}

safe_read_file(filename, buffer, max_size) {
    auto fd;
    fd = open(filename, 0);
    if (fd < 0) return 0;

    auto bytes_read;
    bytes_read = read(fd, buffer, max_size);
    close(fd);

    if (bytes_read < 0) return 0;

    // Null-terminate for safety
    if (bytes_read < max_size) {
        buffer[bytes_read] = 0;
    }

    return 1;
}
```

---

## Brainfuck Interpreter (REPL)

Demonstrates byte-addressed pointers, interactive I/O, and simple control flow by interpreting Brainfuck code.

### B Source Code
```b
STDIN;
BUF_LEN;
MEMORY_LEN;

main() {
  extrn malloc, memset, read, printf, getchar, atoi, fflush;
  auto memory, cursor, input_buf, stop, addr_buf, W;

  MEMORY_LEN = 30000; STDIN = 0; BUF_LEN = 512;

  W      = &0[1];          /* byte stride in byte-pointer mode */
  cursor = 0; stop = 0;

  memory    = malloc(MEMORY_LEN*W);
  addr_buf  = malloc(5);
  input_buf = malloc(BUF_LEN);

  memset(memory, 0, MEMORY_LEN*W);
  memset(addr_buf, 0, 5);
  memset(input_buf, 0, BUF_LEN);

  while (!stop) {
    auto cmdslen; cmdslen = 0;
    auto input_cursor; input_cursor = 0;

    printf("# ");
    fflush(0);
    cmdslen = read(STDIN, input_buf, BUF_LEN);
    if (cmdslen > 0) {
      *(input_buf + cmdslen - 1) = 0;  /* strip newline */
      cmdslen -= 1;
    } else { stop = 1; }

    while (input_cursor < cmdslen) {
      auto cmd, fullfilled; fullfilled = 0;
      cmd = *(input_buf + input_cursor) & 0xFF;

      if ((!fullfilled) & (cmd == '>')) { if (cursor < MEMORY_LEN) cursor += 1; fullfilled = 1; }
      if ((!fullfilled) & (cmd == '<')) { if (cursor > 0) cursor -= 1; fullfilled = 1; }
      if ((!fullfilled) & (cmd == '+')) { memory[cursor] = (memory[cursor] == 255) ? 0 : memory[cursor] + 1; fullfilled = 1; }
      if ((!fullfilled) & (cmd == '-')) { memory[cursor] = memory[cursor] ? memory[cursor] - 1 : 255; fullfilled = 1; }
      if ((!fullfilled) & (cmd == '.')) { printf("%c", memory[cursor]); fflush(0); fullfilled = 1; }
      if (cmd == ',') { memory[cursor] = getchar(); fullfilled = 1; }

      if (cmd == '[') {
        if (!memory[cursor]) {
          auto stack, jumped; stack = 1; jumped = 0; input_cursor += 1;
          while((!jumped) & (input_cursor < cmdslen)) {
            cmd = *(input_buf + input_cursor) & 0xFF;
            if (cmd == '[') stack += 1;
            if (cmd == ']') { stack -= 1; if (stack == 0) { jumped = 1; input_cursor -= 1; } }
            input_cursor += 1;
          }
        }
        fullfilled = 1;
      }

      if ((!fullfilled) & (cmd == ']')) {
        if (memory[cursor]) {
          auto stack, jumped; stack = 1; jumped = 0; input_cursor -= 1;
          while((!jumped) & (input_cursor >= 0)) {
            cmd = *(input_buf + input_cursor) & 0xFF;
            if (cmd == ']') stack += 1;
            if (cmd == '[') { stack -= 1; if (stack == 0) jumped = 1; }
            input_cursor -= 1;
          }
        }
        fullfilled = 1;
      }

      if ((!fullfilled) & (cmd == '#')) { cursor = 0; memset(memory, 0, MEMORY_LEN*W); }

      if ((!fullfilled) & (cmd == '$') & (cmdslen == 1)) {
        printf("MEMORY ADDRESS (0-29999): ");
        auto addr_len, addr; addr_len = read(STDIN, addr_buf, 5);
        if (addr_len > 0) {
          *(addr_buf + addr_len - 1) = 0;
          addr = atoi(addr_buf);
          printf("MEMORY(+%d) -> %d*n", addr, memory[addr]);
        }
      }

      input_cursor += 1;
    }

    printf("*n");  /* prompt spacer */
  }
}
```

### How to use it
- Build: `./bcc test.b -o test` (byte-pointer mode is default).
- At the prompt `# `, paste a Brainfuck program (e.g., classic Hello World) and press Enter.
- Special commands: `#` resets memory/cursor; `$` inspects a cell (prompts for an address).

### Notes on pointer model
- The compiler emits byte-addressed lvalues in B_BYTEPTR mode (`B_DEREF`/`B_INDEX` as byte lvalues), so buffers like `input_buf` and `memory` are safe to index and assign without word-stride bugs.
- `W = &0[1];` evaluates to 1 in byte mode; multiply by `W` to size byte buffers consistently.

---

## Performance and Optimization Examples

### Efficient Array Summation

```b
main() {
    auto data 1000;
    auto i;
    i = 0;

    // Initialize array
    while (i < 1000) {
        data[i] = i;
        i =+ 1;
    }

    // Efficient summation
    auto sum;
    sum = 0;
    i = 0;
    while (i < 1000) {
        sum =+ data[i];
        i =+ 1;
    }

    printf("sum = %d*n", sum);
}
```

### Loop Unrolling Example

```b
main() {
    auto arr 8;
    arr[0] = 1; arr[1] = 2; arr[2] = 3; arr[3] = 4;
    arr[4] = 5; arr[5] = 6; arr[6] = 7; arr[7] = 8;

    // Manual loop unrolling for small arrays
    auto sum;
    sum = arr[0] + arr[1] + arr[2] + arr[3] + arr[4] + arr[5] + arr[6] + arr[7];

    printf("sum = %d*n", sum);
}
```

---

## See Also

- [B Programming Language Reference](B_LANGUAGE.md)
- [Data Types & Literals](WIKI_DATA_TYPES.md)
- [Control Structures](WIKI_CONTROL_STRUCTURES.md)
- [Functions](WIKI_FUNCTIONS.md)
- [Arrays & Pointers](WIKI_ARRAYS_POINTERS.md)
- [Runtime Library](WIKI_RUNTIME_LIBRARY.md)
- [File I/O](WIKI_FILE_IO.md)
- [System Calls](WIKI_SYSTEM_CALLS.md)
