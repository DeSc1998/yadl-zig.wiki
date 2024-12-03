This page is Work in Progress.

# Parsing Rules

The following Symbols will be defined in a mix of BNF and regex.

> NOTE: handling of white-space characters is left out to make the expressions more readable.\
> Handle white-space accordingly.

## Fundamental Symbols

### Digits

```
DIGIT ::= [0-9]
HEX ::= [0-9A-Fa-f]
OCT ::= [0-7]
BIN ::= '0' | '1'
```

### Identifiers (`IDENT`)

```
INITIAL_IDENT_CHAR ::= [a-zA-Z]
IDENT_CHAR ::= INITIAL_IDENT_CHAR | DIGIT | '_'
IDENT ::= INITIAL_IDENT_CHAR {IDENT_CHAR}
```

### Parenthesis

```
PAREN_OPEN ::= '('
PAREN_CLOSE ::= ')'
CURLY_OPEN ::= '{'
CURLY_CLOSE ::= '}'
BRACK_OPEN ::= '['
BRACK_CLOSE ::= ']'
```
### Operators (`OP`, `FUNC_ARROW`)

```
ARITH_OP ::= '+' | '-' | '*' | '^' | '/' | '%'
CMP_OP ::= '<' | '>' | '<=' | '>=' | '==' | '!='
BOOL_OP ::= 'and' | 'or' | 'not'
OP ::= ARITH_OP | CMP_OP | BOOL_OP
FUNC_ARROW ::= '=>'
```
### Miscellaneous

Let `CHAR` be any character. \
Let `CHAR_NO_LINE_END` be any character excluding line ending.

```
COMMA ::= ','
COLON ::= ':'
ASSIGN ::= '='
LINE_END_COMMENT ::= '//' {CHAR_NO_LINE_END} LINE_END
INLINE_COMMENT ::= '/*' {CHAR} '*/'
```

> NOTE: A `INLINE_COMMENT` may occur at the places where white-space is.

## Expressions

### Basic

#### Numbers

I define the numbers only for the decimal system here. \
Assume the same structure for the other basis but with
`0b` (binary), `0o` (octal), and `0x` (hexadecimal) prefixes.

```
OPT_UNDERSCORE ::= '_' | empty
DIGITS ::= DIGIT {OPT_UNDERSCORE DIGIT}
NUMBER ::= DIGITS | '.' DIGITS | DIGITS '.' DIGITS
```

#### Strings

Let `STRING_CHAR` be any readable character and any white-space character.

```
FORMAT_PREFIX ::= 'f' | empty
STRING ::= FORMAT_PREFIX '\'' {STRING_CHAR} '\'' | '"' {STRING_CHAR} '"'
```

#### Booleans

```
BOOL ::= 'true' | 'false'
```

### "Complex"

#### General Expression

```
VALUE ::= IDENT | NUMBER | ARRAY | DICT | STRING | BOOL | FUNC | FUNC_CALL | STRUCT_ACCESS
EXPR ::= VALUE OP EXPR | PAREN_OPEN EXPR PAREN_CLOSE | VALUE
```

#### Structured Access

```
STRCT ::= IDENT | PAREN_OPEN EXPR PAREN_CLOSE
STRUCT_ACCESS ::= STRCT BRACK_OPEN EXPR BRACK_CLOSE
```

#### Function call

```
CALL_ARGS ::= EXPR COMMA CALL_ARGS | EXPR
CALL_ARGUMENTS ::= CALL_ARGS | empty
FUNC_CALL ::= EXPR PAREN_OPEN CALL_ARGUMENTS PAREN_CLOSE
```

> TODO: should optional arguments be allowed at any position? If so would that be confusing?

#### Array

```
ENTRIES ::= EXPR COMMA ENTRIES | EXPR
FULL_ENTRIES ::= ENTRIES | empty
ARRAY ::= BRACK_OPEN FULL_ENTRIES BRACK_CLOSE
```

#### Dictionary

```
ENTRY ::= EXPR COLON EXPR
ENTRIES ::= ENTRY COMMA ENTRIES | ENTRY
FULL_ENTRIES ::= ENTRIES | empty
DICT ::= CURLY_OPEN FULL_ENTRIES CURLY_CLOSE
```

#### Function

The expression `CODE_BLOCK` will be defined later.

```
BODY ::= EXPR | CODE_BLOCK
ARGS ::= IDENT COMMA ARGS | IDENT
OPTINAL_ARGS ::= IDENT ASSIGN EXPR COMMA OPTINAL_ARGS | IDENT ASSIGN EXPR
VAR_ARGS ::= IDENT '...'
ARGUMENTS ::= ARGS | OPTINAL_ARGS | VAR_ARGS
        | ARGS COMMA OPTINAL_ARGS
        | OPTINAL_ARGS COMMA VAR_ARGS
        | ARGS COMMA OPTINAL_ARGS COMMA VAR_ARGS
        | empty
FUNC ::= PAREN_OPEN ARGUMENTS PAREN_CLOSE FUNC_ARROW BODY
```

## Statemants

### General Statement

```
STATEMENT_END ::= LINE_END | LINE_END_COMMENT
STMT ::= ASSIGNMENT | FUNC_CALL | LOOP | IF_BRANCHES | RETURN
STATEMENT ::= STMT STATEMENT_END
```

> NOTE: Work in Progress! Currently thinking about changing `STATEMENT_END` to be\
> a different symbol like `;` to simplify parsing a little bit if not much.

### Code block

```
CODE_BLOCK ::= CURLY_OPEN {STATEMENT} CURLY_CLOSE
```

### Condition

```
CONDITION ::= PAREN_OPEN EXPR PAREN_CLOSE
```

### Assignment

```
ASSIGNMENT ::= IDENT ASSIGN EXPR
```

### Loops

```
WHILE_LOOP ::= 'while' CONDITION CODE_BLOCK
LOOP ::= WHILE_LOOP
```

### If-branches

```
INITIAL_BRANCH ::= 'if' CONDITION CODE_BLOCK
MIDDLE_BRANCH ::= 'elif' CONDITION CODE_BLOCK
CLOSING_BRANCH ::= 'else' CODE_BLOCK | empty
IF_BRANCHES ::= INITIAL_BRANCH {MIDDLE_BRANCH} CLOSING_BRANCH
```

### Return

```
RETURN ::= 'return' EXPR
```

# Behavior

> TODO: Specify 
