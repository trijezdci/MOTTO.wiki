# Dialect Modes

## Classic Mode ##

MOTTO supports a unified subset of the three dialects of the classic Modula-2 language described in the second, third and fourth editions of [*Programming in Modula-2*](https://link.springer.com/book/10.1007/978-3-642-83565-0) (Wirth, 1982-1983). The subset was derived following the recommendations in [*On the Maintenance of Classic Modula-2 Compilers*](https://arxiv.org/pdf/1809.07080) (Kowarsch, 2018).

### Translating PIM2, PIM3, PIM4 ###

When translating legacy sources written in any of the classic dialects known as PIM2, PIM3 and PIM4, the sources are first reduced by the [M2-Redux](https://github.com/trijezdci/M2-Redux) utility to a unified, dialect-agnostic form. In a second stage the dialect-agnostic source files are translated by MOTTO to C99. In a third stage, the C99 source files are compiled, assembled and linked to executable code by clang, gcc or tcc.

|reduction | translation | compilation | assembly | linking |
|:--------:|:-----------:|:-----------:|:--------:|:-------:|
| [M2-Redux](https://github.com/trijezdci/M2-Redux) | [MOTTO](https://github.com/trijezdci/MOTTO)      | clang/gcc/tcc| assembler | linker |

To select classic mode use ...

    motto --classic sourcefile


## Extended Mode ##

MOTTO further provides an extended mode that supports **indeterminate and extensible record types** as described in [*Modula-2 Revision 2010*](https://github.com/m2sf/m2bsk/wiki/Language-Specification) (Kowarsch & Sutcliffe, 2010-2021). However, it does not support the entire Modula-2 R10 specification. Variant record types are **not** supported in extended mode.

### Translating Unified and Extended PIM

When translating newly developed source code written in the unified and extended PIM dialect of MOTTO, no dialect reduction is required and the sources can be translated directly by MOTTO to C99, then compiled, assembled and linked to executable code by clang, gcc or tcc.

| translation | compilation | assembly | linking |
|:-----------:|:-----------:|:--------:|:-------:|
| [MOTTO](https://github.com/trijezdci/MOTTO)      | clang/gcc/tcc| assembler | linker |

To select extended mode use ...

    motto --extended sourcefile


## Language Features ##
MOTTO supports a simplified and unified PIM dialect.

The following outdated, redundant and non-essential features are **removed**: 
* no synonyms
* no octal literals
* no module priority
* no export lists
* no local modules
* no long form array type definitions
* no `INT()`, `CARD()`, `TRUNC()`, `FLOAT()` and `LFLOAT()` functions

The following features are **modified**:
* unary minus
* cast syntax
* module `SYSTEM`
* `MIN()`, `MAX()`, `SIZE()` and `TSIZE()` functions

The following features are dependent on the dialect mode:
* variant records and the `SIZE()` function (classic mode only)
* indeterminate and extensible records (extended mode only)

The following features are optional:
* lowline `_` in identifiers (classic mode only)
* `0x` prefix literals (extended mode only)

The following features have been added:
* escaped tab and newline in string literals
* pervasive types `SYSTEM.BYTE` and `LONGCARD`


### Changes ###
* cardinal types are **not** subrange types of integer types (same as in PIM3)
* `ARRAY OF CHAR` values are always terminated by ASCII NUL (same as in PIM4)
* global variables are always read-only when imported (recommended by PIM)
* functions `MIN()` and `MAX()` have been renamed to `TMIN()` and `TMAX()`
* function `TSIZE()` is pervasive and function `SIZE() has moved to module `SYSTEM`
* `FOR` loop control variables may not be read outside of the body of the `FOR` loop

#### Octal Literals ####
In place of octal character code literals, the built-in `CHR` function should be used.
```modula-2
CONST newLine = CHR(10); (* in place of 12C *)
```
In place of octal number literals, decimal number literals should be used.
```modula-2
CONST foo = 255; (* in place of 377B *)
```

#### Cast Syntax ####
In place of PIM cast syntax, the PIM dialect modes provide a `CAST` function which may be imported from module `SYSTEM`.

```modula-2
IMPORT SYSTEM;

foo := SYSTEM.CAST(FooType, bar); (* in place of FooType(bar) *)
bar := SYSTEM.CAST(BarType, foo); (* in place of BarType(foo) *)
```

#### Module Priority ####
Module priority syntax has been removed.

#### Export Lists ####
The export statement has been removed.








#### Changes in Built-in Functions and Procedures

PIM3/4                      | Ext                                  | Change
----------------------------|--------------------------------------|-------------
pervasive function `CAP`    | library function `Char.toUpper()`    | replaced
pervasive function `FLOAT`  | pervasive function `VAL`             | obsoleted
pervasive function `MAX`    | pervasive function `TMAX`            | renamed
pervasive function `MIN`    | pervasive function `TMIN`            | renamed
pervasive function `TRUNC`  | library function `RealMath.trunc()`  | replaced
pervasive function `SIZE`   | -                                    | removed
function `SYSTEM.TSIZE`     | pervasive function `TSIZE`           | moved

The return type of pervasive function `TSIZE` is `LONGCARD`, its result is given in octets

### Extensions ###
In addition to the basic PIM subset, the extended dialect supports a number of language extensions drawn from Oberon and Modula-2 R10 which are described below.
* line comments
* lowline character in identifiers
* prefix literals replacing suffix literals
* increment and decrement statements
* `CONST` parameters
* variadic parameters
* extensible record types
* indeterminate record types
* explicit typecast function `SYSTEM.CAST`
* additional pervasive functions and built-ins


#### Lowline Character in Identifiers ####
The extended dialect supports the use of non-leading, non-trailing and non-consecutive lowline `_` in identifiers.
```modula-2
CONST ASCII_TAB = CHR(9);
```
This feature is disabled by default and may be enabled by compiler option `--lowline-identifiers`. It is primarily intended for use with foreign function interfaces. In some cases it may be useful to visibly separate an all-caps acronym from a preceding or following word or another all-caps acronym within a Modula-2 identifier.

#### Prefix Literals ####
In place of PIM-style suffix literals, the extended dialect uses C-style prefix literals.
```modula-2
CONST int = 0xFF00; (* whole number *)
```

#### Escaped Tab and Newline ####
The extended dialect supports C-style `\t` and `\n` escaped character codes within string literals.
```modula-2
CONST header = "Foo\tBar\tBaz";
CONST newLine = "This is the end of the line\n";
```

#### Extensible Record Types ####
In place of variant record types, the extended dialect provides Oberon-style extensible record types.
```modula-2
TYPE Base = RECORD ( NIL )
  (* compiler inserts hidden type tag *)
  foo : Foo
END;
```
In the above example, `NIL` is specified as the base type of the new record type. This tells the compiler that this type is intended as a base type to be extended in other declarations. As a result, the compiler inserts a hidden type tag field into its field list. By contrast, a record type declaration without a base type parameter will not receive a hidden type tag field and will not be extensible.

```modula-2
TYPE ExtBar = RECORD ( Base )
  (* inherits foo from Base *)
  bar : Bar
END;

TYPE ExtBaz = RECORD ( ExtBar )
  (* inherits foo and bar from ExtBar *)
  baz : Baz
END;
```
In the above example, type `ExtBar` is declared to be an extension of type `Base` and type `ExtBaz` is declared to be an extension of type `ExtBar`. An extension type inherits all the fields from its base type, including the hidden type tag field.
```modula-2
PROCEDURE bam ( x : Base );
BEGIN
  CASE x OF (* type: *)
  | ExtBar : x.bar := BarValue
  | ExtBaz : x.bar := BarValue; x.baz := BazValue
  END
END bam;
```
In the above example, the `CASE` statement is used to test the actual type of a record of an extensible type. The hidden type tag field of the record is used to determine its actual type at runtime. Only those fields that are present in the actual type are accessible. Addressing such fields outside of the appropriate case branch in a `CASE` statement raises a compile time error. This facility obsoletes Oberon type guard syntax.

#### Indeterminate Record Types ####
The extended dialect supports a type safe and bounds checked variant of C99-style variable length array members.
```modula-2
TYPE Buffer = POINTER TO RECORD
  (* field declarations may appear here *)
+ buffer (* indeterminate field *) : ARRAY size (* hidden field of type LONGCARD *) OF SomeType
END;
```
The example above is equivalent to the following C99 declaration:
```c
struct buffer_t {
  unsigned size;
  sometype_t buffer[];
}
```
However, in C the compiler does not associate the size field with the buffer array and consequently the array is not bounds checked. It is the responsibility of the C programmer to insert any such checks manually.

By contrast, M2C automatically inserts code to calculate the size for the buffer at allocation, write the value into the hidden `size` field. The buffer array is then automatically bounds checked against the value stored in the `size` field. Built-in function `COUNT()` may be used to obtain the value of the size field.
```modula-2
VAR b : Buffer;

NEW(b, 100); (* allocate buffer of size 100 *)

FOR i := 0 TO COUNT(b) - 1 DO
  b^.buffer[i] := someValue
END;

b^.size := 0; (* compile time error: no such field 'size' *)
```

#### Explicit Cast Function ####

In place of PIM cast syntax, the extended dialect provides a `CAST` function which may be imported from module `SYSTEM`.
```modula-2
IMPORT SYSTEM;

foo := SYSTEM.CAST(FooType, bar);
bar := SYSTEM.CAST(BarType, foo);
```

#### Additional Built-in Types ####
The extended dialect supports the following additional built-in types:
```modula-2
SYSTEM.BYTE, LONGCARD;
```
Module `SYSTEM` further provides constant `BytesPerWord`.

#### Additional Built-in Functions ####

Further, module `SYSTEM` provides the following bit manipulation primitives:
```modula-2
SHL, SHR, BWNOT, BWAND, BWOR, BWXOR;
```


## Implementation Defined Features Common To All Dialects ##

#### Foreign Function Interface Pragmas ####
M2C supports foreign function interface pragmas `FFI` to declare a Modula-2 definition module as an interface for a foreign implementation module written in C and `FFIDENT` to map a Modula-2 identifier to a C library provided identifier.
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

#### Custom Identifier Translation Pragma ####
MOTTE supports pragma `FFIDENT` to specify a user supplied translation of a Modula-2 identifier to a custom C identifier.
```modula-2
VAR fooBar : BazType (*$FFIDENT="foobar"*) ;
```
In the example above, Modula-2 identifier `fooBar` is translated to `foobar` in the generated C source code.




#### Disabling Sections of Source Code ####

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

#### Size of Type WORD ####

The size of built-in type `WORD` is implementation defined.

#### Source File Types ####

MOTTO recognises source files according to their file types.

Source File            | File Types
-----------------------|------------------
Definition modules     | `.def` or `.DEF`
Implementation modules | `.mod` or `.MOD`
Program modules        | `.mod` or `.MOD`

+++