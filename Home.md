## MOTTO &mdash; Classic Modula-2 Translator Tokyo ##
Welcome to the Wiki of the MOTTO Modula-2 Compiler & Translator Project

### Objective ###

The objective of this project is to develop a highly portable, reliable, readable and maintainable classic Modula-2 to C translator and via-C compiler that generates authentic and readable C source code.

### Purpose ###

The intended purpose for the MOTTO compiler is to provide a means:

* to compile and run program examples from early Modula-2 books, e.g. works by Wirth
* to migrate programs written for classical Modula-2 compilers to modern 64-bit platforms

### Dialects ###

MOTTO supports a unified subset of the three dialects of the classic Modula-2 language described in the second, third and fourth editions of [*Programming in Modula-2*](https://link.springer.com/book/10.1007/978-3-642-83565-0) (Wirth, 1982-1983). The subset was derived following the recommendations in [*On the Maintenance of Classic Modula-2 Compilers*](https://arxiv.org/pdf/1809.07080) (Kowarsch, 2018).

MOTTO further provides an extended mode that supports indeterminate and extensible record types as described in [*Modula-2 Revision 2010*](https://github.com/m2sf/m2bsk/wiki/Language-Specification) (Kowarsch & Sutcliffe, 2010-2021). However, it does not support the entire Modula-2 R10 specification.

The ISO Modula-2 dialect will **not** be supported.

### Grammar ###

The grammar of the compiler is in the project repository

https://github.com/trijezdci/m2c/blob/master/m2c-grammar.gll

For a graphical representation of the grammar, see section [Syntax Diagrams](https://github.com/m2sf/m2c/wiki/Syntax-Diagrams).

### License ###

MOTTO is licensed under the GNU Lesser General Public License (LGPL) both v.2.1 and v.3.

### Prerequisites ###

MOTTO is written in C99 and requires a C99 compiler to build. There are no dependencies on any third party libraries.

### OS support ###

MOTTO can be build and run on any operating system with a C99 compiler.

### IDE support ###

MOTTO integrates with Vim.

### Contact ###

If you have questions or would like to contribute to the project, get in touch via

* [Modula2 Telegram group](https://t.me/+hTKSWC2mWoM1OGVl) chat

* [email](mailto:REMOVE+REVERSE.com.gmail@trijezdci) to the project maintainer

+++