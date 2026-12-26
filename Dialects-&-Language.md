# Dialect Modes

## Legacy Mode ##

MOTTO supports a unified subset of the three dialects of the classic Modula-2 language described in the second, third and fourth editions of [*Programming in Modula-2*](https://link.springer.com/book/10.1007/978-3-642-83565-0) (Wirth, 1982-1983). The subset was derived following the recommendations in [*On the Maintenance of Classic Modula-2 Compilers*](https://arxiv.org/pdf/1809.07080) (Kowarsch, 2018).

### Translating PIM2, PIM3, PIM4 ###

When translating legacy sources written in any of the classic dialects known as PIM2, PIM3 and PIM4, the sources are first reduced by the [M2-Redux](https://github.com/trijezdci/M2-Redux) utility to a unified, dialect-agnostic form. In a second stage the dialect-agnostic source files are translated by MOTTO to C99. In a third stage, the C99 source files are compiled, assembled and linked to executable code by a C99 compiler, such as clang, gcc or tcc.

|reduction | translation | compilation | assembly | linking |
|:--------:|:-----------:|:-----------:|:--------:|:-------:|
| [M2-Redux](https://github.com/trijezdci/M2-Redux) | [MOTTO](https://github.com/trijezdci/MOTTO)      | clang/gcc/tcc| assembler | linker |

To select legacy mode use ...

    motto --legacy sourcefile

## Direct Mode ##

### Translating Unified PIM

When translating source code written in the unified PIM dialect of MOTTO, no dialect reduction is required and the sources can be translated directly by MOTTO to C99, then compiled, assembled and linked to executable code by a C99 compiler such as clang, gcc or tcc.

| translation | compilation | assembly | linking |
|:-----------:|:-----------:|:--------:|:-------:|
| [MOTTO](https://github.com/trijezdci/MOTTO)      | clang/gcc/tcc| assembler | linker |

To select direct mode use ...

    motto sourcefile


# Language Overview #


### Removed Features ###

The following features have been **removed**: 
* no synonyms
* no octal literals
* no module priority
* no export lists
* no local modules
* no WITH statements
* no long form array type definitions
* no `TRUNC()` and `FLOAT()` functions

### Modified Features ###

The following features have been **modified**:
* unary minus
* cast syntax
* module `SYSTEM`
* semantics of `FOR` loop control variables
* global variables are always read-only when imported (recommended by PIM)

### Added Features ###

The following features have been **added**:
* `0x` prefixed radix-16 literals
* pervasive types `CARDINAL16`/`32`/`64`, `INTEGER16`/`32`/`64`, `LONGCARD`
* constant `BytesPerWord` and 8-bit unsigned type `BYTE` in module `SYSTEM`
* functions `BWAND`, `BWOR`, `BWNOT`, `SHL`, `SHR` and `ASHR` in module `SYSTEM`

### Unified Features ###

Features that were ambiguous or different between PIM editions have been **unified**:
* cardinal types are **not** subrange types of integer types (follows PIM3)
* `ARRAY OF CHAR` values are always terminated by ASCII NUL (follows PIM4)
* `DIV` and `MOD` are based on floored integer division (follows PIM4)
* unary minus may not precede multi-term expression unless enclosed in parentheses

### Optional Feature ###

The following feature is optional:
* lowline `_` in identifiers (use with care)

To enable lowline use ...

    motto --lowline-identifiers sourcefile


## Language In Detail ##

### Octal Literals ###
In place of octal character code literals, pervasive function `CHR` is used.
```modula-2
CONST newLine = CHR(10); (* in place of 12C *)
```
In place of octal number literals, decimal number literals are used.
```modula-2
CONST foo = 255; (* in place of 377B *)
```

### Cast Syntax ###
Function `SYSTEM.CAST()` replaces PIM cast syntax.

```modula-2
IMPORT SYSTEM;

foo := SYSTEM.CAST(FooType, bar); (* in place of FooType(bar) *)
bar := SYSTEM.CAST(BarType, foo); (* in place of BarType(foo) *)
```

### Module Priority ###

Module priority syntax has been removed.

### Export Lists ###

The `EXPORT` statement has been removed.

### Pervasive Functions and Procedures

| PIM2 / PIM3 / PIM4            | MOTTO                                | Change
|:----------------------------- |:------------------------------------ |:-----------
| pervasive function `FLOAT()`  | pervasive function `VAL()`           | obsoleted
| pervasive function `TRUNC()`  | pervasive function `VAL()`           | obsoleted

The return type of functions `SIZE` and `SYSTEM.TSIZE` is `LONGCARD`, results are expressed in octets.


### Prefix Literals ###

MOTTO supports C-style `0x` prefixed radix-16 literals.
```modula-2
CONST int = 0xFF00; (* whole number *)
```

### Module SYSTEM ###

Module `SYSTEM` provides constant `BytesPerWord` with the number of bytes in a `WORD` given in octets.

```modula-2
CONST BytesPerWord = <<target dependent value>> ;
```

Module `SYSTEM` provides type `SYSTEM.BYTE`.

Module `SYSTEM` provides a cast function:
```modula-2
PROCEDURE CAST ( <<target type identifier>>; value : SourceType ) : TargetType;
```

Module `SYSTEM` provides the following bit manipulation functions:
```modula-2
(* shift left *)
PROCEDURE SHL ( value : T; shiftFactor : CARDINAL ) : T ;
(* shift right *)
PROCEDURE SHR ( value : T; shiftFactor : CARDINAL ) : T ;
(* bitwise not *)
PROCEDURE BWNOT ( value : T ) : T;
(* bitwise and *)
PROCEDURE BWAND ( leftVal, rightVal : T ) : T;
(* bitwise or *)
PROCEDURE BWOR ( leftVal, rightVal : T ) : T;
(* bitwise xor *)
PROCEDURE BWXOR ( leftVal, rightVal : T ) : T;
```
where operand type `T` may be any of `CHAR`, `WORD`, `CARDINAL`, `INTEGER`, `LONGINT`, `LONGCARD`. Operand types must match.


### Foreign Function Interface Pragmas ###

MOTTO supports foreign function interface pragmas `FFI` to declare a Modula-2 definition module as an interface for a foreign implementation module written in C and `FFIDENT` to map a Modula-2 identifier to a C library provided identifier.
```modula-2
(* Modula-2 interface for C library jurassic_flintstones *)
DEFINITION MODULE Flintstones <*FFI="C"*>
  <*FFIDENT="jurassic_flintstones"*>;

PROCEDURE Fred ( foo : INTEGER ) <*FFIDENT="flintstones_fred"*>;
(* => public void fred (int foo); *)

PROCEDURE wilma ( bar : CARDINAL ) : INTEGER <*FFIDENT="flintstones_wilma"*>;
(* => public int wilma (uint bar); *)
...
END Flintstones.
```


### Disabling Sections of Source Code ###

MOTTO supports special non-nesting tags `?<` and `>?` to temporarily and safely disable arbitrary sections of source code. The tags must always be used at the first column of a line. The compiler emits a warning for each disabled code section.
```modula-2
MODULE Foo;
?<
CONST delimiter = '*)';
>?
BEGIN
...
END Foo.
```
Please note that these tags are debugging aids. They should be removed again before the code is committed to a repository or published or shipped. They should not be used for commenting either. Hence the warnings.


### Lowline Character in Identifiers ###

Identifiers may contain non-leading, non-trailing and non-consecutive lowline `_` characters.
```modula-2
CONST ASCII_TAB = CHR(9);
```
This feature is disabled by default and may be enabled by compiler option `--lowline-identifiers`. It is primarily intended for use with foreign function interfaces. Ideally, pragma `FFIDENT` should be used instead.


### Source File Types ###

MOTTO recognises source files according to their file type.

| Source File            | File Type
|:---------------------- |:----------
| Definition modules     | `.def`
| Implementation modules | `.mod`
| Program modules        | `.mod`

+++