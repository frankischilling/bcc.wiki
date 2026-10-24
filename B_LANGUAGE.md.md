# B language guide

Implementation notes reflect [revision d888b73](https://github.com/frankischilling/bcc/tree/d888b7328d08523c21284d44f5e2b3d5a859f2bd). These changes are being reviewed in [PR #1](https://github.com/frankischilling/bcc/pull/1); this page does not claim they are merged.

BCC's historical baseline is Thompson's January 7, 1972 PDP-11 B reference.
The repository contains several implementations and host conveniences;
choosing a compiler or a flag changes which parts of that baseline are
modeled. Start with the [README](https://github.com/frankischilling/bcc/blob/d888b7328d08523c21284d44f5e2b3d5a859f2bd/README.md) for build commands and the
[conformance notes](https://github.com/frankischilling/bcc/wiki/HISTORICAL_CONFORMANCE) for evidence and known gaps.

## A small program

<!-- bcc-example {"stdout":"hello\n","native":true,"bootstrap":true} -->
```b
main() {
    extrn printf;
    printf("hello*n");
    return(0);
}
```

Strict programs use `/* comments */`, names of at most eight characters,
asterisk character escapes, and parenthesized return values. An automatic
vector is written `auto v 3;`, not `auto v[3];`. Initialize an automatic
scalar with a following assignment; `auto n 3;` declares a vector rather
than setting a scalar to three.

## Read by topic

- [Words and literals](https://github.com/frankischilling/bcc/wiki/WIKI_DATA_TYPES.md): numeric modes, packed characters,
  string terminators, and EOF.
- [Arrays and pointers](https://github.com/frankischilling/bcc/wiki/WIKI_ARRAYS_POINTERS.md): cells versus vectors,
  address units, indexing, and lifetime.
- [Functions](https://github.com/frankischilling/bcc/wiki/WIKI_FUNCTIONS.md): parameters, recursion, function values,
  return syntax, and backend limits.
- [Control flow](https://github.com/frankischilling/bcc/wiki/WIKI_CONTROL_STRUCTURES.md): conditions, loops, switches,
  and computed branches.
- [Strings](https://github.com/frankischilling/bcc/wiki/WIKI_STRING_OPERATIONS.md): packed-byte access and buffer sizes.
- [Formatted I/O](https://github.com/frankischilling/bcc/wiki/WIKI_IO_FUNCTIONS.md): B72 formatting and host extensions.
- [File I/O](https://github.com/frankischilling/bcc/wiki/WIKI_FILE_IO.md): byte counts, permissions, and descriptors.
- [Runtime](https://github.com/frankischilling/bcc/wiki/WIKI_RUNTIME_LIBRARY.md): Unix interfaces and emulation limits.
- [Examples](https://github.com/frankischilling/bcc/wiki/WIKI_EXAMPLES.md) and [tests](https://github.com/frankischilling/bcc/wiki/WIKI_TESTS.md).

The [CLI guide](https://github.com/frankischilling/bcc/blob/d888b7328d08523c21284d44f5e2b3d5a859f2bd/docs/cli.md) covers host options. The
[B-written bootstrap](https://github.com/frankischilling/bcc/blob/d888b7328d08523c21284d44f5e2b3d5a859f2bd/bootstrap/README.md) and
[native PDP-11 compiler](https://github.com/frankischilling/bcc/blob/d888b7328d08523c21284d44f5e2b3d5a859f2bd/pdp-11/bcc-pdp/README.md) have their own interfaces.
Do not assume a host flag is accepted by the native driver.

## Dialects are not interchangeable

Default host mode accepts compatibility syntax. `--strict --pedantic`
selects the PDP-11 syntax checks, while `--word=16` separately selects
16-bit arithmetic with translated addresses. These options do not make a
host executable into an original PDP-11 process image or implement every
historical library detail.

Some syntax rejected by this baseline appears in other historical B
dialects. Kernighan's H6070/MH-TSS tutorial is useful, but its library and
some statement forms differ from the PDP-11 manual. The
[source comparison](https://github.com/frankischilling/bcc/wiki/HISTORICAL_CONFORMANCE) records those distinctions.
