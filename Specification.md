This page is Work in Progress.

# Parsing Rules

The following Symbols will be defined as [augmented BNF](https://en.wikipedia.org/wiki/Augmented_Backus%E2%80%93Naur_form) grammar rules.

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
Ident-Char = Initial-Ident-Char / Digit / %s"_"
Ident = Initial-Ident-Char {Ident-Char}
```

### Operators

```abnf
Arith-op = %s"+" / %s"-" / %s"*" / %s"^" / %s"/" / %s"%"
Cmp-op = %s"<" / %s">" / %s"<=" / %s">=" / %s"==" / %s"!="
Bool-op = %s"and" / %s"or" / %s"not"
Op = Arith-op / Cmp-op / Bool-op
```
### Miscellaneous

```abnf
Line-End-Comment = %s"//" {VCHAR / WSP} CRLF
Inline-Comment = %s"/*" {VCHAR / WSP / CRLF} %s"*/"
```

> NOTE: A `Inline_Comment` may occur at the places where white-space is.

## Expressions

### Basic

#### Numbers

```abnf
Dec-Digits = Digit {[ %s"_" ] Digit}
Hex-Digits = Hex {[ %s"_" ] Hex}
Oct-Digits = Oct {[ %s"_" ] Oct}
Bin-Digits = Bin {[ %s"_" ] Bin}
Number = Dec-Digits / %s"." Dec-Digits / Dec-Digits %s"." Dec-Digits
Number /= %s"0x" (Hex-Digits / %s"." Hex-Digits / Hex-Digits %s"." Hex-Digits)
Number /= %s"0o" (Oct-Digits / %s"." Oct-Digits / Oct-Digits %s"." Oct-Digits)
Number /= %s"0b" (Bin-Digits / %s"." Bin-Digits / Bin-Digits %s"." Bin-Digits)
```

#### Strings

```abnf
String = [ %s"f" ] %s"'" {VCHAR / WSP} %s"'" / DQUOTE {VCHAR / WSP} DQUOTE
```

#### Booleans

```abnf
Bool = %s"true" / %s"false"
```

### "Complex"

#### General Expression

```abnf
Value = Ident / Number / Array / Dict / String / Bool / Func / Func-call / Struct-access
Expr = Value Op Expr / %s"(" Expr %s")" / Value
```

#### Structured Access

```abnf
Strct = Ident / %s"(" Expr %s")"
Struct-access = Strct %s"[" Expr %s"]"
```

#### Function call

```abnf
Named-call-args = Expr {%s"," Expr}
Optional-arg = Ident %s"," Expr
Optional-call-args = Optional-arg {%s"," Optional-arg}
Func-call = Expr %s"(" [Named-call-args] [Optional-call-args] %s")"
```

> TODO: should optional arguments be allowed at any position? If so would that be confusing?

#### Array

```abnf
Entries = Expr {%s"," Expr}
Array = %s"[" {Entries} %s"]"
```

#### Dictionary

```abnf
Entry = Expr %s":" Expr
Entries = Entry {%s"," Entry}
Dict = %s"{" [Entries] %s"}"
```

#### Function

The expression `CODE_BLOCK` will be defined later.

```abnf
Body = Expr / Code-block
Args = Ident {%s"," Ident}
Optinal-args = Ident %s"=" Expr {%s"," Ident %s"=" Expr}
Var-args = Ident "..."
Arguments =  Args [%s"," Var-args] [%s"," Optinal-args]
Arguments /= Var-args [%s"," Optinal-args]
Arguments /= Optinal-args
Func = %s"(" [Arguments] %s")" %s"=>" Body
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
Code-block = %s"{" {Statement} %s"}"
```

### Condition

```abnf
Condition = %s"(" Expr %s")"
```

### Assignment

```abnf
Var-def = Ident %s"=" Expr
Struct-insert = Struct-access %s"=" Expr
Assignment = Var-def / Struct-insert
```

### Loops

```abnf
While-loop = %s"while" Condition Code-block
Loop = While-loop
```

### If-branches

```abnf
Initial-branch = %s"if" Condition Code-block
Middle-branch = %s"elif" Condition Code-block
Closing-branch = %s"else" Code-block
If-branches = Initial-branch {Middle-branch} [Closing-branch]
```

### Return

```abnf
Return = %s"return" Expr
```

# Behavior

## Execution

Each statement is executed sequentially in the order they are written in the source file.

Example:

```js
/*1:*/ tmp = 10
/*2:*/ x = 5 + tmp
/*3:*/ tmp = 20
/*4:*/ y = 10 + tmp
/*5:*/ print(x, y) // output: 15 30
```

Line 1 is executed first then line 2 and so on.

In case of a function call the code block of the function is executed the same way.
Once the called function returned or finished execution the program continues after
the place of the function call.

## Scoping

Variables and functions are stored seperatly in a lookup table (e.g. two Hashtables).

### Function calls

At the place of invokation a new lookup table is created for the called function with
the call arguments as initial entries and the current lookup table as a parent.

#### Variadic Arguments

Any additional argument which can not fit in the non-optional arguments will be put in
the variadic argument pack if defined by the function. \
These arguments are collected in an array.

Example:

```js
f = (x, xs...) => print(x, xs)

f(1, 2, 3, 4, 5) // output: 1 [2, 3, 4, 5]
```

### Identifier lookup

#### Variables

In case of a variable lookup it is check in the current lookup table. \
If a value is present it is returned.

If no value is present in the current lookup table then the identifier is looked up in
the parent lookup table if present.

If in the parent is no value either then a function look up is performed.

> NOTE: it may be useful to only perform a function look up in the current
> lookup table to avoid unnecessary function lookups in parent tables since
> that lookup is done recursivly.

#### Functions

In case of a function lookup it is check in the current lookup table. \
If a function is present it is returned.

If no function is present in the current lookup table then the identifier is looked up in
the parent lookup table if present.

## Operator Precedence

The strength of the binding of the operators.

The following list defines the precedence. If an entry is higher on the list it has
higher precedence:

1. `^`
2. `-` (in unary context)
3. `*`, `/`, `%`
4. `-`, `+` (in binary context)
5. `<`, `<=`, `>`, `>=`, `==`, `!=`
6. `not`
7. `and`
8. `or`
9. default

If a expression enclosed in `()` is hit that expression is parsed with default precedence.

> NOTE: for the simplest parsing methode to handle this which I currently know check out
> [pratt parsing](https://duckduckgo.com/?q=pratt+parsing).

Here is what pratt parsing looks like in the old scala implementation before in was
removed. In scala the library [FastParse](https://github.com/com-lihaoyi/fastparse)
was used to handle the parsing aspect.

```scala
def binaryOpExpression[$: P](idParser: => P[Expression], prec: Int): P[Expression] =
  def precedenceFilter(op: Operator): Boolean =
    val op_prec = precedenceOf(op)
    op_prec > prec || op_prec == prec && op == ArithmaticOp(ArithmaticOps.Expo)

  def expr(op: Operator): P[(Operator, Expression)] =
    (wsAndNewline ~ expression(idParser, precedenceOf(op))).map((e) => (op, e))

  (valueP(idParser) ~/ (wsAndNewline ~ binaryOperator
    .filter(precedenceFilter)
    .flatMap(expr)).rep).map((l, rest) =>
    rest.foldLeft(l)((acc, v: (Operator, Expression)) =>
      BinaryOp(acc, v._1, v._2)
    )
  )
```

## Operator Associativity

All binary operators are left associative with `^` being the only that is right associative.

## Type Conversion

All values have to be cast into another explicitly.

### Numbers

Depending on the implementation numbers may represent either an integer or a floating point.
In such cases the resulting number of a binary operation should only be an integer if and only if
both operands integers otherwise the result should always be a floating point number.

