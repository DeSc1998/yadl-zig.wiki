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
Ident-Char = Initial-Ident-Char / Digit / "_"
Ident = Initial-Ident-Char {Ident-Char}
```

### Operators

```abnf
Arith-op = "+" / "-" / "*" / "^" / "/" / "%"
Cmp-op = "<" / ">" / "<=" / ">=" / "==" / "!="
Bool-op = "and" / "or" / "not"
Op = Arith-op / Cmp-op / Bool-op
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
Number /= "0x" (Hex-Digits / "." Hex-Digits / Hex-Digits "." Hex-Digits)
Number /= "0o" (Oct-Digits / "." Oct-Digits / Oct-Digits "." Oct-Digits)
Number /= "0b" (Bin-Digits / "." Bin-Digits / Bin-Digits "." Bin-Digits)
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
Value = Ident / Number / Array / Dict / String / Bool / Func / Func-call / Struct-access
Expr = Value Op Expr / "(" Expr ")" / Value
```

#### Structured Access

```abnf
Strct = Ident / "(" Expr ")"
Struct-access = Strct "[" Expr "]"
```

#### Function call

```abnf
Call-args = Expr {"," Expr}
Func-call = Expr "(" [call-args] ")"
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
Body = Expr / Code-block
Args = Ident {"," Ident}
Optinal-args = Ident "=" Expr {"," Ident "=" Expr}
Var-args = Ident "..."
Arguments =  Args ["," Optinal-args] ["," Var-args]
Arguments /= Optinal-args ["," Var-args]
Arguments /= Var-args
Func = "(" [Arguments] ")" "=>" Body
```

## Statemants

### General Statement

```abnf
Statement-end = CRLF / Line-End-Comment
Stmt = Assignment / Func-call / Loop / If-branches / Return
Statement = Stmt Statement-end
```

> NOTE: Work in Progress! Currently thinking about changing `STATEMENT_END` to be\
> a different symbol like `;` to simplify parsing a little bit if not much.

### Code block

```abnf
Code-block = "{" {Statement} "}"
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
While-loop = "while" Condition Code-block
Loop = While-loop
```

### If-branches

```abnf
Initial-branch = "if" Condition Code-block
Middle-branch = "elif" Condition Code-block
Closing-branch = "else" Code-block
If-branches = Initial-branch {Middle-branch} [Closing-branch]
```

### Return

```abnf
Return = "return" Expr
```

# Behavior

> TODO: Specify 
