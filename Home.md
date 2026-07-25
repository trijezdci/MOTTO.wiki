# MOTTO &mdash; Classic Modula-2 Translator Tokyo #
Welcome to the Wiki of the MOTTO Modula-2 Compiler & Translator Project

## Objective ##

The objective of this project is to develop a highly portable, reliable, readable and maintainable classic Modula-2 to C translator and via-C compiler that generates authentic and readable C source code.

## Purpose ##

The intended purpose for the MOTTO compiler is to provide a means:

* to compile and run program examples from early Modula-2 books, e.g. works by Wirth
* to migrate programs written for classical Modula-2 compilers to modern 64-bit platforms

## Classic Dialects ##

MOTTO supports a unified subset of the three dialects of the classic Modula-2 language described in the second, third and fourth editions of [*Programming in Modula-2*](https://link.springer.com/book/10.1007/978-3-642-83565-0) (Wirth, 1982-1983). The subset was derived following the recommendations in [*On the Maintenance of Classic Modula-2 Compilers*](https://arxiv.org/pdf/1809.07080) (Kowarsch, 2018).

### Translating PIM2, PIM3, PIM4 ###

When translating legacy sources written in any of the classic dialects known as PIM2, PIM3 and PIM4, the sources are first reduced by the [M2-Redux](https://github.com/trijezdci/M2-Redux) utility to a unified, dialect-agnostic form. In a second stage the dialect-agnostic source files are translated by MOTTO to C99. In a third stage, the C99 source files are compiled, assembled and linked to executable code by clang, gcc or tcc.

|reduction | translation | compilation | assembly | linking |
|:--------:|:-----------:|:-----------:|:--------:|:-------:|
| [M2-Redux](https://github.com/trijezdci/M2-Redux) | [MOTTO](https://github.com/trijezdci/MOTTO)      | clang/gcc/tcc| assembler | linker |


## Modern Mode ##

MOTTO further provides a modern mode that supports **indeterminate and extensible record types** as described in [*Modula-2 Revision 2010*](https://github.com/m2sf/m2bsk/wiki/Language-Specification) (Kowarsch & Sutcliffe, 2010-2021). However, it does not support the entire Modula-2 R10 specification.

### Translating Unified and Extended PIM

When translating newly developed source code written in the unified and extended PIM dialect of MOTTO, no dialect reduction is required and the sources can be translated directly by MOTTO to C99, then compiled, assembled and linked to executable code by clang, gcc or tcc.

| translation | compilation | assembly | linking |
|:-----------:|:-----------:|:--------:|:-------:|
| [MOTTO](https://github.com/trijezdci/MOTTO)      | clang/gcc/tcc| assembler | linker |

## ISO Modula-2

The ISO Modula-2 dialect will **NOT** be supported. For an ISO Modula-2 compiler that can generate C, see [XDS-C](https://github.com/excelsior-oss/xds-2.60#xds-c).

## Language ##

See [Dialect & Language](https://github.com/trijezdci/MOTTO/wiki/Dialects-&-Language)

## Compiler Options ##

See [Compiler Options](https://github.com/trijezdci/MOTTO/wiki/Compiler-Options)

## Grammar ##

_The grammar and syntax diagrams still need to be revised._

The grammar of the compiler is in the project repository

https://github.com/trijezdci/m2c/blob/master/m2c-grammar.gll

For a graphical representation of the grammar, see section [Syntax Diagrams](https://github.com/m2sf/m2c/wiki/Syntax-Diagrams).

## License ##

MOTTO is licensed under the GNU Lesser General Public License (LGPL) both v.2.1 and v.3.

## Prerequisites ##

MOTTO is written in C99 and requires a C99 compiler to build. There are no dependencies on any third party libraries.

## OS support ##

MOTTO can be build and run on any operating system with a C99 compiler.

## IDE support ##

MOTTO integrates with Vim.

## Contact ##

If you have questions or would like to contribute to the project, get in touch via

* [Modula2 Telegram group](https://t.me/+hTKSWC2mWoM1OGVl) chat

* [email](mailto:REMOVE+REVERSE.com.gmail@trijezdci) to the project maintainer

+++