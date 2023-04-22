## Mapping Identifiers from Modula-2 to C

All Modula-2 identifiers are converted to a C representation in `snake_case` or `MACRO_CASE`, depending on the object they represent. In order to convert a Modula-2 identifier to its C representation, it is first split at word boundaries, the resulting components are then converted to all-lowercase or all-uppercase, and are then rejoined by inserting a lowline `_` between any two components. Certain types of identifiers are additionally prefixed or suffixed or both.


### Word Boundaries

Word boundaries in the Modula-2 identifier are determined as follows:

(1) a sequence of lowercase letters and digits preceding a capital letter, or

(2) a sequence of capital letters and digits preceding a sequence of a capital letter followed by lowercase letters and digits

sets the word boundary before the capital letter;

(3) a sequence of a capital letters followed by digits preceding a sequence of lowercase letters sets the word boundary before the first lowercase letter.

(4) where lowlines are enabled and used, any lowline sets the word boundary at the lowline.


### Module Prefixes

The C representations of all exported and all imported Modula-2 identifiers are qualified with a module prefix, derived from the module identifier of the module that exports the identifier.

* To derive the module prefix for C macro identifiers, the module identifier is converted to `MACRO_CASE`.
* To derive the module prefix for all other C identifiers, the module identifier is converted to `snake_case`.

To obtain the C representation of the fully qualified identifier, the derived module prefix is prepended to the C representation of the unqualified identifier while two lowlines `__` are inserted between them.


### Local Suffixes

With the exception of local variable identifiers, the C representation of all other local identifiers are qualified with a local suffix, derived from the base-36 representation of a hash value computed from the identifier of the surrounding function or procedure.

To obtain the C representation of the fully qualified identifier, the derived local suffix is appended to the C representation of the unqualified identifier while a lowline followed by digit zero `_0` is inserted between them.


### Constant Identifiers

C does not have constants. Instead macros are widely used as constants. Modula-2 constant identifiers are therefore converted to `MACRO_CASE`.

**Examples**

* A non-local non-exported Modula-2 constant `FooBar` is mapped to C Macro `FOO_BAR`.
* A Modula-2 constant `BazBam` exported by module `FooBar` is mapped to C Macro `FOO_BAR__BAZ_BAM`.
* A local Modula-2 constant `BazBam` in procedure `FooBar` is mapped to C Macro `BAZ_BAM_0XXXXX` where `XXXXX` is the base-36 hash value of `FooBar`.


### Enumerated Value Identifiers

To do


### Type Identifiers

To do


### Variable Identifiers

To do


### Function Identifiers

To do


### Procedure Identifiers

To do


### Identifiers whose Mapping coincides with Reserved Words of C

To do