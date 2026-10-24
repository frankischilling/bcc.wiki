# BCC wiki

Implementation notes reflect [revision b47ed96](https://github.com/frankischilling/bcc/tree/b47ed9649413f228bb55ce93e7d80920b6da4259).

BCC is a B compiler project with a host C backend, an x86-64 assembly-source
build, a B-written bootstrap compiler, and a separate native PDP-11 compiler.
Its historical language baseline is Thompson's January 7, 1972 PDP-11
*Users' Reference to B*. Historical compatibility remains work in progress.

## Start here

- [Build and run BCC](https://github.com/frankischilling/bcc/blob/b47ed9649413f228bb55ce93e7d80920b6da4259/README.md).
- [Language guide](https://github.com/frankischilling/bcc/wiki/B_LANGUAGE.md).
- [Compiler options](https://github.com/frankischilling/bcc/blob/b47ed9649413f228bb55ce93e7d80920b6da4259/docs/cli.md).
- [Historical sources and remaining differences](https://github.com/frankischilling/bcc/wiki/HISTORICAL_CONFORMANCE).

## Language and library

- [Words and literals](https://github.com/frankischilling/bcc/wiki/WIKI_DATA_TYPES.md).
- [Control flow](https://github.com/frankischilling/bcc/wiki/WIKI_CONTROL_STRUCTURES.md).
- [Functions](https://github.com/frankischilling/bcc/wiki/WIKI_FUNCTIONS.md).
- [Arrays and pointers](https://github.com/frankischilling/bcc/wiki/WIKI_ARRAYS_POINTERS.md).
- [Strings](https://github.com/frankischilling/bcc/wiki/WIKI_STRING_OPERATIONS.md).
- [Formatted output](https://github.com/frankischilling/bcc/wiki/WIKI_IO_FUNCTIONS.md).
- [File I/O](https://github.com/frankischilling/bcc/wiki/WIKI_FILE_IO.md).
- [Runtime library](https://github.com/frankischilling/bcc/wiki/WIKI_RUNTIME_LIBRARY.md).
- [Unix interfaces](https://github.com/frankischilling/bcc/wiki/WIKI_SYSTEM_CALLS.md).

## Examples and development

- [Examples](https://github.com/frankischilling/bcc/wiki/WIKI_EXAMPLES.md), including [runnable strict programs](https://github.com/frankischilling/bcc/blob/b47ed9649413f228bb55ce93e7d80920b6da4259/examples/b72/README.md).
- [Tests](https://github.com/frankischilling/bcc/wiki/WIKI_TESTS.md) and [all backend test commands](https://github.com/frankischilling/bcc/blob/b47ed9649413f228bb55ce93e7d80920b6da4259/docs/testing.md).
- [Architecture](https://github.com/frankischilling/bcc/blob/b47ed9649413f228bb55ce93e7d80920b6da4259/docs/architecture.md).
- [Assembly-source build](https://github.com/frankischilling/bcc/blob/b47ed9649413f228bb55ce93e7d80920b6da4259/asm/README.md).
- [B-written bootstrap](https://github.com/frankischilling/bcc/blob/b47ed9649413f228bb55ce93e7d80920b6da4259/bootstrap/README.md).
- [Native PDP-11 build](https://github.com/frankischilling/bcc/blob/b47ed9649413f228bb55ce93e7d80920b6da4259/pdp-11/bcc-pdp/README.md).

The chapter examples are executed by the documentation test. Claims about
language rules, host emulation, and original Unix behavior are kept separate;
a green build is not proof that the whole implementation is bug-free.
