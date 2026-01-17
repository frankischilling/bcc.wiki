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
