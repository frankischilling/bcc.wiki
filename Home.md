# B Programming Language Wiki

> *"You can't trust code that you did not totally create yourself,"*
> — Ken Thompson

## Welcome to the B Programming Language Wiki

**B** is the legendary programming language that served as the direct predecessor to C. Created by Ken Thompson at Bell Labs in 1972, B was the systems programming language used to develop early versions of Unix on the PDP-11 computer.

---

## 🚀 Quick Start

### Hello World in B
```b
main() {
    printf("hello world*n");
}
```

### Key Characteristics
- **Single Data Type**: Everything is a machine "word" (16-bit integer)
- **Simple Syntax**: Minimalist design with powerful operators
- **Systems Language**: Designed for Unix development
- **Type-Free**: No type declarations or type checking
- **Compact**: Extremely concise source code

---

## 📚 Documentation

### [Language Reference](B_LANGUAGE.md)
Complete guide to B syntax, operators, and features
- [Data Types & Literals](B_LANGUAGE.md#data-types-and-literals)
- [Control Structures](B_LANGUAGE.md#control-structures)
- [Functions](B_LANGUAGE.md#functions)
- [Arrays & Pointers](B_LANGUAGE.md#arrays-and-pointers)

### [Runtime Library](B_LANGUAGE.md#runtime-library-libba)
The complete `libb.a` standard library
- [I/O Functions](B_LANGUAGE.md#inputoutput-functions)
- [String Operations](B_LANGUAGE.md#string-functions)
- [File I/O](B_LANGUAGE.md#file-io)
- [System Calls](B_LANGUAGE.md#system-functions)

### [Examples](B_LANGUAGE.md#examples)
- Hello World
- Factorial Function
- Character Processing
- Array Operations

---

## 🏗️ Implementation

### [BCC Compiler](../README.md)
Faithful B compiler implementation in C99
- **Features**: Complete B language support
- **Build Instructions**: How to compile BCC
- **Usage**: Command-line options and examples
- **Technical Details**: Compiler architecture

### Historical Implementations
- **Original B (1972)**: PDP-11, Unix v1
- **B on Honeywell (1973)**: Ported to GCOS systems
- **Modern Ports**: Various retrocomputing projects

---

## 📖 Learn B

### Beginner Resources
- **[B Tutorial](https://www.nokia.com/bell-labs/about/dennis-m-ritchie/btut.pdf)** - Original Bell Labs tutorial
- **[Language Reference Manual](https://www.nokia.com/bell-labs/about/dennis-m-ritchie/kbman.html)** - Complete specification
- **[Examples](B_LANGUAGE.md#examples)** - Working code samples

### Advanced Topics
- **[Memory Model](B_LANGUAGE.md#memory-model)** - Word addressing and pointers
- **[Arithmetic Semantics](B_LANGUAGE.md#arithmetic-semantics)** - 16-bit wraparound behavior
- **[Historical Context](B_LANGUAGE.md#historical-context)** - Evolution and influence

### Reference Materials
- **[Unix v1 Manual](https://www.nokia.com/bell-labs/about/dennis-m-ritchie/man71.pdf)** - Original documentation
- **[Users' Reference (1972)](https://www.bell-labs.com/usr/dmr/www/kbman.html)** - Ken Thompson's manual
- **[CSTR #8](https://www.bell-labs.com/usr/dmr/www/cstr8.pdf)** - B on Honeywell systems

---

## 🔧 Tools & Resources

### Compilers
- **[BCC](../README.md)** - Modern B compiler in C99
- **[aap/b](https://github.com/aap/b)** - B compiler for historical Unix systems
- **Original B** - PDP-11 assembler implementation (1972)

### Development Environment
```bash
# Using BCC (modern)
./bcc program.b -o program
./program

# Cross-compilation for historical systems
# (See BCC documentation for details)
```

### Testing & Debugging
- **Built-in Debuggers**: `--dump-tokens`, `--dump-ast`, `--dump-c`
- **Error Messages**: Historic 2-letter codes or verbose output
- **Test Suites**: Comprehensive B language test cases

---

## 🕰️ Historical Significance

### The B Family Tree
```
BCPL (1967)
    ↓
    B (1972)
    ↓
    C (1974)
    ↓
    C++ (1983)
    ↓
    Modern Languages
```

### Key Innovations
- **Single Data Type**: Simplified compilation and runtime
- **Word Addressing**: Efficient for PDP-11 architecture
- **Compact Operators**: `=+`, `=-` instead of `+=`, `-=`
- **Systems Integration**: Direct Unix system call access

### Legacy & Influence
B directly shaped C's design philosophy:
- Minimalist syntax
- Powerful operators
- Systems programming focus
- Type system evolution

---

## 🤝 Community & Resources

### Online Communities
- **Unix Heritage Society**: Historical Unix documentation
- **Retrocomputing Forums**: PDP-11 and early Unix discussions
- **Compilers Mailing Lists**: Language implementation discussions

### Related Projects
- **[BCC Compiler](../README.md)** - Modern B implementation
- **[Historical Unix](https://www.tuhs.org/)** - Unix v1-v7 source code
- **[PDP-11 Emulation](https://simh.trailing-edge.com/)** - Hardware simulation

### Contributing
Found an error? Have additional examples? Want to improve the documentation?

**Contribute to BCC**: [GitHub Repository](../README.md)

---

## 📋 Quick Reference

### Basic Program Structure
```b
// External declarations
extrn putchar, getchar;

// Global variables
auto global_var;

// Function definition
main() {
    auto local_var;
    // statements...
}
```

### Common Patterns
```b
// Loop with counter
auto i = 0;
while (i < 10) {
    // do something
    i =+ 1;
}

// String processing
auto str[100];
str[0] = 'h'; str[1] = 'i'; str[2] = '*e';

// Function call
result = my_function(arg1, arg2);
```

### Operator Quick Reference
```b
// Assignment operators
x =+ 5;    // x += 5
x =- 3;    // x -= 3
x =* 2;    // x *= 2
x =/ 4;    // x /= 4

// Relational assignments
x =< y;    // x = (x < y)
x => y;    // x = (x > y)
```

---

*"The B language was designed to be a simple, efficient systems programming language for the PDP-11, with a syntax that was meant to be easy to compile and efficient to execute."*
— Dennis M. Ritchie

---

**Last Updated**: $(date)
**Version**: B Language Specification (1972)
**Maintained by**: BCC Project