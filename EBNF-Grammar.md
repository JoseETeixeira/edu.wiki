# EDU grammar summary

This abridged EBNF documents the canonical source shape. The parser source and
its canonical syntax tests are authoritative for exact recovery and
diagnostics. Grammar acceptance does not imply release support; consult
[FEATURE_STATUS.md](https://github.com/JoseETeixeira/edu/blob/main/docs/FEATURE_STATUS.md).

```ebnf
program             = { declaration | statement } ;

declaration         = type-alias
                    | interface-declaration
                    | class-declaration
                    | struct-declaration
                    | function-declaration
                    | variable-declaration
                    | import-declaration
                    | export-declaration ;

type-alias          = "type" identifier "=" type ";" ;
type                = identifier [ generic-arguments ] [ "?" ] ;
generic-arguments   = "<" type { "," type } ">" ;
generic-parameters  = "<" generic-parameter { "," generic-parameter } ">" ;
generic-parameter   = identifier [ "extends" type ] [ "=" type ] ;

function-declaration =
    [ "export" ] [ "async" ] type "function" identifier
    [ generic-parameters ] "(" [ parameters ] ")" block
  | [ "export" ] "native" type "function" identifier
    [ generic-parameters ] "(" [ parameters ] ")" ";" ;

parameters          = parameter { "," parameter } ;
parameter           = type identifier ;

interface-declaration =
    "interface" identifier [ generic-parameters ]
    [ "extends" type { "," type } ] "{"
    { property-signature | function-signature } "}" ;

class-declaration   =
    "class" identifier [ generic-parameters ]
    [ "extends" type ] [ "implements" type { "," type } ]
    "{" { class-member } "}" ;

class-member        = [ access ]
    ( constructor-declaration | property-declaration | method-declaration ) ;
method-declaration  = [ "async" ] type "function" identifier
    [ generic-parameters ] "(" [ parameters ] ")" block ;
access              = "public" | "protected" | "private" ;

import-declaration  = "import" (
      identifier
    | "{" import-item { "," import-item } "}"
    | "*" "as" identifier
    ) "from" string-literal ";" ;

statement           = block | variable-declaration | expression ";"
                    | if-statement | while-statement | for-statement
                    | switch-statement | try-catch | return-statement
                    | "break" ";" | "continue" ";" | throw-statement ;
```

Canonical examples and explicit negative cases live in
`src/parser/__tests__/canonical_syntax.test.cpp`.
