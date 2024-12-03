This page is Work in Progress.

# Parsing Rules

The following Symbols will be defined as augmented BNF grammar rules.

> NOTE: handling of white-space characters is left out to make the expressions more readable.\
> Handle white-space accordingly.

## Fundamental Symbols

### Digits

```abnf
Digit = DIGIT
Hex = HEXDIG
Oct = %x30-37 ; Digit without 8 and 9
Bin = BIT
```

### Identifiers

```abnf
Initial-Ident-Char = ALPHA
Ident-Char = Initial-Ident-Char | Digit | "_"
Ident = Initial-Ident-Char {Ident-Char}
```

### Operators

```abnf
Arith-op = "+" / "-" / "*" / "^" / "/" / "%"
Cmp-op = "<" / ">" / "<=" / ">=" / "==" / "!="
Bool-op = "and" / "or" / "not"
Op = Arith-op / Cmp-op / Bool-op
Func-Arrow = "=>"
```
### Miscellaneous

```abnf
Comma = ","
Colon = ":"
Assign = "="
Line-End-Comment = "//" {VCHAR / WSP} CRLF
Inline-Comment = "/*" {VCHAR / WSP / CRLF} "*/"
```

> NOTE: A `Inline_Comment` may occur at the places where white-space is.

## Expressions

### Basic

#### Numbers

I define the numbers only for the decimal system here. \
Assume the same structure for the other basis but with
`0b` (binary), `0o` (octal), and `0x` (hexadecimal) prefixes.

```abnf
Dec-Digits = Digit {[ "_" ] Digit}
Hex-Digits = Hex {[ "_" ] Hex}
Oct-Digits = Oct {[ "_" ] Oct}
Bin-Digits = Bin {[ "_" ] Bin}
Number = Dec-Digits / "." Dec-Digits / Dec-Digits "." Dec-Digits
Number /= Hex-Digits / "." Hex-Digits / Hex-Digits "." Hex-Digits
Number /= Oct-Digits / "." Oct-Digits / Oct-Digits "." Oct-Digits
Number /= Bin-Digits / "." Bin-Digits / Bin-Digits "." Bin-Digits
```

#### Strings

```abnf
String = [ "f" ] "'" {VCHAR / WSP} "'" / DQUOTE {VCHAR / WSP} DQUOTE
```

#### Booleans

```abnf
Bool = "true" / "false"
```

### "Complex"

#### General Expression

```abnf
Value = Ident / Number / Array / Dict / String / Bool / Func / Func_call / Struct_access
Expr = Value Op Expr / "(" Expr ")" / Value
```

#### Structured Access

```abnf
Strct = Ident / "(" Expr ")"
Struct_access = Strct "[" Expr "]"
```

#### Function call

```abnf
Call_args = Expr {"," Expr}
Func_call = Expr "(" [call_arguments] ")"
```

> TODO: should optional arguments be allowed at any position? If so would that be confusing?

#### Array

```abnf
Entries = Expr {"," Expr}
Array = "[" {Entries} "]"
```

#### Dictionary

```abnf
Entry = Expr ":" Expr
Entries = Entry {"," Entry}
Dict = "{" [Entries] "}"
```

#### Function

The expression `CODE_BLOCK` will be defined later.

```abnf
Body = Expr / Code_block
Args = Ident {"," Ident}
Optinal_args = Ident "=" Expr {"," Ident "=" Expr}
Var_args = Ident "..."
Arguments =  Args ["," Optinal_args] ["," Var_args]
Arguments /= Optinal_args ["," Var_args]
Arguments /= Var_args
Func = "(" [Arguments] ")" "=>" Body
```

## Statemants

### General Statement

```abnf
Statement_end = CRLF / Line_End_Comment
Stmt = Assignment / Func_call / Loop / If_branches / Return
Statement = Stmt Statement_end
```

> NOTE: Work in Progress! Currently thinking about changing `STATEMENT_END` to be\
> a different symbol like `;` to simplify parsing a little bit if not much.

### Code block

```abnf
Code_block = "{" {Statement} "}"
```

### Condition

```abnf
Condition = "(" Expr ")"
```

### Assignment

```abnf
Assignment = Ident "=" Expr
```

### Loops

```abnf
While_loop = "while" Condition Code_block
Loop = While_loop
```

### If-branches

```abnf
Initial_branch = "if" Condition Code_block
Middle_branch = "elif" Condition Code_block
Closing_branch = "else" Code_block
If_branches = initial_branch {middle_branch} [closing_branch]
```

### Return

```abnf
Return = "return" Expr
```

# Behavior

> TODO: Specify 
