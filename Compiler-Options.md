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
    --classic (variant record support)
    --extended (indeterminate and extensible record support)

### Default ###
    --classic

## Capability Options ##

### Available in Classic Mode ###
    --lowline-identifiers, --no-lowline-identifiers

#### Default ####
    --no-lowline-identifiers

### Available in Extended Mode ###
    --suffix-literals, --no-suffix-literals

#### Default
    --suffix-literals

+++
