# B Programming Language Reference

This document provides documentation for B programming language dialects. The **baseline dialect** implemented in `pdp11/bcc.c` is **Thompson B PDP-11 1972** as documented in kbman/btut.

## Dialect Definitions

### THOMPSON_B_PDP11_1972 - CURRENT TARGET DIALECT
**Reference**: [Users' Reference to B (kbman)](https://www.bell-labs.com/usr/dmr/www/kbman.html), [B Tutorial (btut)](https://www.bell-labs.com/usr/dmr/www/btut.pdf)

**Core Model**:
- **Typeless word language**: PDP-11 word = 16 bits
- **Arrays are word vectors**: pointers/indexing are word-based
- **Strings terminated by *e**: EOT (ASCII 4), escape introducer is *
- **Word arithmetic**: Operations wrap at 16-bit boundaries

**Lexical**:
- **Comments**: `/* ... */`
- **Identifiers**: `[A-Za-z_][A-Za-z0-9_]*`
- **Numbers**: decimal; leading 0 = octal
- **Character constants**: `'...'` with `*n *t *e *0` etc.; packed into word(s)
- **String constants**: `"..."` with `*` escapes, compiler ensures `*e` termination

**Declarations & Program Structure**:
- **Auto locals**: `auto x;` and vectors `auto v[10];`
- **External declarations**: `extrn x;` (usable inside functions as in btut examples)
- **Function definitions**: `name(a,b){ ... }`
- **External initializers**: `v[10] 'hi!', 1, 2, 3, 0777; s1 "hello";`

**Statements**:
- Expression statements
- Blocks `{ ... }`
- `if (...) ... [else ...]`
- `while (...) ...`
- `goto label;` and `label: statement;`
- `switch (...) { case K: ... default: ... }`
- `break` (at least for switch)

**Expressions/Operators**:
- **Unary**: `- ! * & ++ --`
- **Binary**: `+ - * / % << >> & | < <= > >= == !=`
- **Assignment**: `= =+ =- =* =/ =% =& =| =<< =>>`
- **Conditional**: `?:`
- **Logical**: `&` and `|` (no `&&` / `||`, no short-circuit promise)

**Keywords**: `auto`, `extrn`, `if`, `else`, `while`, `goto`, `switch`, `case`, `default`, `break`, `return`

### Extensions (Later Additions - NOT in Baseline)
- **Relational Assignment Ops**: `=< => =<= =>= === =!=` (post-1972)
- **Advanced Operators**: Beyond kbman/btut specification
- **Additional Control Structures**: `for`, `do/while` etc.
- **Types/Structs**: Added in later dialects

## Syntax and Features

### Program Structure

B programs consist of:
- External variable declarations (`extrn`)
- Function definitions
- Global auto declarations (for compatibility)

```b
// External declarations
extrn putchar, getchar;

// Global variables
auto global_var;

// Function definition
main() {
    // Function body
}
```

### Variable Declarations

**Auto Variables** (local scope):
```b
auto x;           // Single variable
auto y, z;        // Multiple variables
auto arr[10];     // Array with size
auto vec[5] 1,2,3,4,5;  // Array with initialization
```

**External Variables** (global scope):
```b
extrn x;          // Declaration only
x = 42;           // Definition with initialization
x[10];            // Array declaration
x[5] 1,2,3,4,5;   // Array with comma-separated initialization
```

### Functions

Function definitions follow a simple syntax:
```b
function_name(parameter1, parameter2) {
    auto local_var;
    // Function body
    return expression;
}
```

**Function Calls**:
```b
result = function_name(arg1, arg2);
putchar('A');
```

### Expressions

#### Operators and Precedence

B's operator precedence (highest to lowest):

1. **Primary**: `x`, `123`, `"string"`, `(expr)`, `func(args)`, `arr[index]`
2. **Unary**: `-`, `!`, `*`, `&`, `++`, `--`
3. **Multiplicative**: `*`, `/`, `%`
4. **Additive**: `+`, `-`, `<<`, `>>`
5. **Relational**: `<`, `<=`, `>`, `>=`
6. **Equality**: `==`, `!=`
7. **Bitwise AND**: `&`
8. **Bitwise OR**: `|`
9. **Assignment**: `=`, `=+`, `=-`, `=*`, `=/`, `=%`, `<<=`, `>>=`, `&=`, `|=`

#### Assignment Operators

B uses unique assignment operators where the operation is written after the `=`:

```b
x =+ 5;    // x += 5;  (add 5 to x)
x =- 3;    // x -= 3;  (subtract 3 from x)
x =* 2;    // x *= 2;  (multiply x by 2)
x =/ 4;    // x /= 4;  (divide x by 4)
x =% 3;    // x %= 3;  (modulo x by 3)
```

#### Relational Assignments

B supports relational assignment operators:

```b
x =< y;    // x = (x < y)
x => y;    // x = (x > y)
x =<= y;   // x = (x <= y)
x =>= y;   // x = (x >= y)
x === y;   // x = (x == y)
x =!= y;   // x = (x != y)
```

### Control Structures

#### Conditional Statements

```b
if (condition) {
    // then branch
}

if (condition) {
    // then branch
} else {
    // else branch
}
```

#### Loops

```b
while (condition) {
    // loop body
}
```

#### Switch Statements

```b
switch (expression) {
case constant1:
    // statements
case constant2:
    // statements
}
```

#### Goto and Labels

```b
goto label_name;

label_name:
    statement;
```

### Data Types and Literals

#### Numeric Literals
```b
123     // Decimal
012     // Octal (leading zero)
0x1A    // Hexadecimal (if supported)
```

#### Character Constants
```b
'A'           // Single character
'AB'          // Two characters packed into one word
'*e'          // Escape sequence for EOT
'*n'          // Newline
'*t'          // Tab
'*0'          // Null character
```

#### String Literals
```b
"hello world"           // String literal
"hello*e"               // Explicit EOT termination
"line 1*nline 2"        // Multi-line string
```

### Arrays and Pointers

#### Array Declaration and Access
```b
auto arr[10];           // Declare array of 10 words
arr[5] = 42;            // Access element (word-addressed)
```

#### Pointer Operations
```b
auto p;                 // Pointer variable
p = &variable;          // Address-of operator
value = *p;             // Dereference operator
```

### Advanced Features

#### Comma-Separated Initializers

B supports comma-separated initializers for external variables:

```b
// Scalar initialization
x 42;

// Array initialization
arr[5] 1, 2, 3, 4, 5;

// Blob initialization (contiguous words)
data { 10, 20, 30, 40 };
```

#### Vector Operations

Arrays in B are word-addressed by default:
```b
auto vec[100];
vec[0] = 1;        // First element
vec[99] = 100;     // Last element
```

#### Function Parameters

Functions can take parameters:
```b
print_number(n) {
    putchar(n + '0');
}

main() {
    print_number(5);
}
```

## Runtime Library (libb.a)

B programs have access to a comprehensive runtime library:

### Input/Output Functions
- `putchar(c)` - Output character
- `getchar()` - Input character
- `print(expr)` - Print expression value
- `printf(fmt, ...)` - Formatted output

### String Functions
- `char(str, i)` - Get character at index
- `lchar(str, i, c)` - Set character at index

### File I/O
- `open(name, mode)` - Open file
- `close(fd)` - Close file
- `read(fd, buf, n)` - Read from file
- `write(fd, buf, n)` - Write to file
- `creat(name, mode)` - Create file
- `seek(fd, offset, whence)` - Seek in file

### Process Control
- `fork()` - Create process
- `wait()` - Wait for process
- `execl(path, ...)` - Execute program
- `execv(path, argv)` - Execute with argument array

### System Functions
- `time(tvp)` - Get current time
- `ctime(tvp)` - Format time as string
- `getuid()` - Get user ID
- `chdir(path)` - Change directory
- `unlink(path)` - Delete file

## Implementation Details

### Memory Layout

B uses a word-based memory model:
- **Word Size**: 16 bits (PDP-11 architecture)
- **Pointer Representation**: Word indices, not byte addresses
- **Array Storage**: Contiguous word storage
- **String Storage**: Word arrays with `*e` termination

### Arithmetic Semantics

B arithmetic wraps at 16-bit boundaries:
```b
auto x = 65535;
x =+ 1;        // x becomes 0 (wraparound)
x =- 1;        // x becomes 65535 (underflow)
```

### Scope Rules

- **Global Scope**: External variables and functions
- **Function Scope**: Parameters and auto variables
- **Block Scope**: Variables declared within blocks
- **No Variable Shadowing**: B allows variable redeclaration

### Error Handling

B has limited runtime error checking:
- **No Bounds Checking**: Array access can overflow
- **No Null Pointer Checks**: Dereferencing invalid pointers crashes
- **Limited Type Safety**: All operations are valid on word values

## Historical Context

### Development Timeline
- **1971**: B development begins at Bell Labs
- **1969**: B development begins
- **1972**: B runs on Unix v1, PDP-11
- **1973**: B used for Unix v4 development
- **1974-1975**: B evolves toward C
- **1978**: C supersedes B as primary development language

### Key Innovations
- **Single Data Type**: Simplified compiler implementation
- **Word Addressing**: Efficient for PDP-11 architecture
- **Compact Syntax**: Influenced C's design decisions
- **Runtime Library**: Comprehensive system interface

### Evolution to C
B directly influenced C's development:
- **Type System**: C added types to B's typeless design
- **Syntax**: Many B constructs carried over to C
- **Libraries**: B's runtime functions became C standard library
- **Philosophy**: B's simplicity influenced C's design principles

## Examples

### Hello World
```b
main() {
    printf("hello world*n");
}
```

### Factorial Function
```b
fact(n) {
    auto result = 1;
    while (n > 1) {
        result =* n;
        n =- 1;
    }
    return result;
}

main() {
    print(fact(5));  // Prints 120
}
```

### Character Processing
```b
main() {
    auto c;
    while ((c = getchar()) != '*e') {
        if (c >= 'a' && c <= 'z') {
            c =+ ('A' - 'a');  // Convert to uppercase
        }
        putchar(c);
    }
}
```

### Array Usage
```b
main() {
    auto arr[10];
    auto i = 0;

    while (i < 10) {
        arr[i] = i * i;
        i =+ 1;
    }

    i = 0;
    while (i < 10) {
        print(arr[i]);
        putchar(' ');
        i =+ 1;
    }
    putchar('*n');
}
```

## References

### Primary Sources
- [B Reference Manual - Bell Labs](https://www.nokia.com/bell-labs/about/dennis-m-ritchie/kbman.html)
- [B Tutorial - Bell Labs](https://www.nokia.com/bell-labs/about/dennis-m-ritchie/btut.pdf)
- [Unix Programmer's Manual v1](https://www.nokia.com/bell-labs/about/dennis-m-ritchie/man71.pdf)

### Historical Documentation
- [Users' Reference to B (1972)](https://www.bell-labs.com/usr/dmr/www/kbman.html)
- [B on Honeywell Systems (1973)](https://www.bell-labs.com/usr/dmr/www/cstr8.pdf)
- [Unix Heritage Society Archives](https://www.tuhs.org/)

---

## See Also

- [BCC Compiler Reference](../README.md)
- [B Programming Language Wiki](../WIKI_HOME.md)
- [Data Types & Literals](../WIKI_DATA_TYPES.md)
- [Examples](../WIKI_EXAMPLES.md)
- [File I/O](../WIKI_FILE_IO.md)
- [System Calls](../WIKI_SYSTEM_CALLS.md)
