# Command Format #
    motto information
or

    motto [dialects] [products] [capabilities] sourcefile [diagnostics]

## Information Options ##
    --help, -h
    --version, -V
    --license

## Diagnostic Options ##
    --verbose, -v
    --lexer-debug
    --parser-debug
    --print-settings

### Defaults ###
all diagnostics are off

## Compilation Product Options ##
    --ast, --no-ast
    --graph, --no-graph
    --xlat, --no-xlat
    --obj, --no-obj

    --syntax-only  (--no-ast, --no-graph, --no-xlat, --no-obj)
    --ast-only     (--no-graph, --no-xlat, --no-obj)
    --graph-only   (--no-ast, --no-xlat, --no-obj)
    --xlat-only    (--no-ast, --no-graph, --no-obj)
    --obj-only     (--no-ast, --no-graph, --no-xlat)

### In combination with option --xlat ###
    --strip-comments
    --preserve-comments

### Defaults ###
    --ast, --xlat, --obj, --preserve-comments

## Dialect Options ###

    --legacy (variant record support)
    --modern (indeterminate and extensible record support)

### Default ###
    --legacy

## Capability Options ##

### Suffix Literals ###

    --suffix-literals, --no-suffix-literals

#### Defaults ####

in legacy mode, the default is `--suffix-literals`

in modern mode, the default is `--no-suffix-literals`

### Prefix Literals ###
    --prefix-literals, --no-prefix-literals

#### Defaults ####

in legacy mode, the default is `--no-prefix-literals`

in modern mode, the default is `--prefix-literals`

### WORD Size ###

    --wordsize-16bit, --wordsize-32bit

#### Default ####

    --wordsize-32bit

### Lowline Identifiers ###

    --lowline-identifiers, --no-lowline-identifiers

#### Default ####

    --no-lowline-identifiers

+++
