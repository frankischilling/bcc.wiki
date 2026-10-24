# Examples

Implementation notes reflect [revision d888b73](https://github.com/frankischilling/bcc/tree/d888b7328d08523c21284d44f5e2b3d5a859f2bd). These changes are being reviewed in [PR #1](https://github.com/frankischilling/bcc/pull/1); this page does not claim they are merged.

The chapter examples are complete programs with checked output:

- [Hello](https://github.com/frankischilling/bcc/wiki/B_LANGUAGE.md).
- [Parameters, recursion, and function values](https://github.com/frankischilling/bcc/wiki/WIKI_FUNCTIONS.md).
- [Contiguous cells and pointer arithmetic](https://github.com/frankischilling/bcc/wiki/WIKI_ARRAYS_POINTERS.md).
- [Loops and switches](https://github.com/frankischilling/bcc/wiki/WIKI_CONTROL_STRUCTURES.md).
- [Packed characters](https://github.com/frankischilling/bcc/wiki/WIKI_DATA_TYPES.md).
- [Building strings and preserving NUL bytes](https://github.com/frankischilling/bcc/wiki/WIKI_STRING_OPERATIONS.md).
- [Formatting](https://github.com/frankischilling/bcc/wiki/WIKI_IO_FUNCTIONS.md).
- [Writing and reading a file](https://github.com/frankischilling/bcc/wiki/WIKI_FILE_IO.md).
- [Formatting a historical date](https://github.com/frankischilling/bcc/wiki/WIKI_RUNTIME_LIBRARY.md).

The documentation test compiles these programs rather than maintaining
handwritten examples of their generated C. To inspect current generated C,
use `bcc -E program.b`; the output depends on the compiler revision, word
mode, pointer mode, and runtime layout.

## Downloadable strict examples

[`examples/b72/`](https://github.com/frankischilling/bcc/blob/d888b7328d08523c21284d44f5e2b3d5a859f2bd/examples/b72/README.md) contains runnable sources for
formatting, directory creation, and persistent label cells. The same example
checker runs these files as well as the chapter examples. Directory creation
runs in a fresh temporary directory during tests.

## Repository examples

The [`examples/`](https://github.com/frankischilling/bcc/tree/d888b7328d08523c21284d44f5e2b3d5a859f2bd/examples) directory also contains larger programs:
`euclid.b`, `sieve.b`, `binary_search.b`, `hanoi.b`, `string_bytes.b`,
`digit_histogram.b`, `mandelbrot.b`, and `brainfuck.b`, among others.
These are project examples, not transcriptions certified as strict PDP-11 B.
Some use host compatibility syntax or libraries.

```sh
./bcc examples/euclid.b -o euclid
./euclid
```

Interactive and graphical examples have additional requirements. For
example, curses programs require curses headers and `-l ncurses`;
`donut.b` uses host helpers and terminal output. Do not assume such examples
are native PDP-11 test cases. Inspect their inputs and dependencies before
running them, especially examples that create files or change terminal state.

Tutorial-derived programs should be read in their original dialect context.
Kernighan's tutorial describes H6070/MH-TSS B, not the Unix syscall library.
The [historical source guide](https://github.com/frankischilling/bcc/wiki/HISTORICAL_CONFORMANCE) explains why a
program from one source may require adaptation for another environment.
