# Language guide

Everything the interpreter supports today, with the output each example prints. The language follows `Lox` from [*Crafting Interpreters*](https://craftinginterpreters.com/), plus the string shortcuts described [below](#string-shortcuts).

- [Programs and comments](#programs-and-comments)
- [Values and types](#values-and-types)
- [Variables and scope](#variables-and-scope)
- [Operators](#operators)
- [String shortcuts](#string-shortcuts)
- [Control flow](#control-flow)
- [Errors](#errors)
- [Grammar](#grammar)
- [Not implemented yet](#not-implemented-yet)

## Programs and comments

A program is a list of statements, each ending in `;`. `print` writes a value followed by a new line.

```js
// A comment runs to the end of the line.
print "Hello, world!";   // Hello, world!
```

There are no block comments (`/* */`).

## Values and types

| Type | Examples | Notes |
|---|---|---|
| Number | `42`, `3.14` | Every number is a 64-bit floating-point value. Whole numbers print without `.0`. |
| String | `"hello"` | Double quotes only; a string may span several lines. There are no escape sequences. |
| Boolean | `true`, `false` | |
| Nil | `nil` | The "no value" value. |

**Truthiness:** `false` and `nil` are false; **every other value is true**, including `0` and `""`.

## Variables and scope

```js
var count = 3;
var empty;            // starts as nil
count = count + 1;    // assignment
var a; var b;
a = b = 5;            // assignment is an expression and chains right to left
```

Using a variable that was never declared is a runtime error. Declaring the same name again in the same scope simply replaces it.

A `{ }` block opens a new scope. Variables declared inside shadow outer ones and disappear when the block ends:

```js
var scope = "global";
{
  var scope = "inner";
  print scope;        // inner
}
print scope;          // global
```

## Operators

From lowest to highest precedence:

| Operators | Meaning | Operands |
|---|---|---|
| `=` | assignment | variable on the left |
| `or` | logical or | any |
| `and` | logical and | any |
| `==` `!=` | equality | any |
| `<` `<=` `>` `>=` | comparison | numbers |
| `+` `-` | addition, [string shortcuts](#string-shortcuts) | numbers and strings |
| `*` `/` | multiplication, division, [string shortcuts](#string-shortcuts) | numbers (and strings for `*`) |
| `!` `-` | not, negation | any for `!`, numbers for `-` |

Parentheses group: `(2 + 3) * 4` is `20`.

**Equality** never converts types: `1 == "1"` is `false`, and `nil == nil` is `true`.

**`and` / `or` short-circuit and return one of their operands**, not just `true` or `false`:

```js
print nil or "fallback";   // fallback
print 0 or "x";            // 0   (0 is truthy)
print "" and "y";          // y
```

## String shortcuts

These are my additions on top of the book. Where the book would stop with a type error, the interpreter does something useful instead.

**`+` joins strings and numbers**, on either side. Whole numbers lose their `.0`:

```js
print "Level " + 2;        // Level 2
print 3 + " apples";       // 3 apples
print 1.5 + "x";           // 1.5x
print "Hello, " + "Ada";   // Hello, Ada
```

**`*` repeats a string**, with the count on either side:

```js
print "ha" * 3;            // hahaha
print 2 * "-=";            // -=-=
```

A count of 1 or less returns the string once.

**`-` trims a string**. The side the number is on decides which end is cut:

```js
print "Hello World" - 6;   // Hello   (drops the last 6 characters)
print 6 - "Hello World";   // World   (drops the first 6 characters)
```

A fractional count is rounded down. Trimming more characters than the string has is a runtime error.

## Control flow

**if / else**

```js
var grade = 78;
if (grade >= 85) {
  print "Excellent";
} else if (grade >= 75) {
  print "Very good";        // printed
} else {
  print "Keep going";
}
```

Braces are optional around a single statement: `if (x > 0) print "positive";`. An `else` belongs to the nearest `if`.

**while**

```js
var n = 0;
while (n < 3) n = n + 1;
print n;                    // 3
```

**for**

```js
for (var i = 1; i <= 3; i = i + 1) print i;   // 1, 2, 3
```

All three clauses are optional; `for (;;)` loops forever. The parser rewrites every `for` loop into a `while` loop inside a block, so the loop variable is local to the loop.

## Errors

**Syntax errors** are reported with their line and the token where parsing failed. The parser then skips to the next statement and keeps going, so you see every syntax error in one run, and nothing is executed:

```
[line 1] Error at '=': Expect variable name.
[line 2] Error at ';': Expect expression.
```

**Runtime errors** stop the program and show the message and line:

```
Undefined variable 'total'.
[line 4]
```

Common runtime errors: using an undeclared variable, comparing non-numbers with `<` and friends, dividing non-numbers, and trimming a string by more than its length.

## Grammar

The grammar the parser implements, in the book's notation:

```
program        → declaration* EOF ;

declaration    → varDecl | statement ;
varDecl        → "var" IDENTIFIER ( "=" expression )? ";" ;

statement      → exprStmt | forStmt | ifStmt | printStmt | whileStmt | block ;
exprStmt       → expression ";" ;
forStmt        → "for" "(" ( varDecl | exprStmt | ";" )
                           expression? ";"
                           expression? ")" statement ;
ifStmt         → "if" "(" expression ")" statement ( "else" statement )? ;
printStmt      → "print" expression ";" ;
whileStmt      → "while" "(" expression ")" statement ;
block          → "{" declaration* "}" ;

expression     → assignment ;
assignment     → IDENTIFIER "=" assignment | logic_or ;
logic_or       → logic_and ( "or" logic_and )* ;
logic_and      → equality ( "and" equality )* ;
equality       → comparison ( ( "!=" | "==" ) comparison )* ;
comparison     → term ( ( ">" | ">=" | "<" | "<=" ) term )* ;
term           → factor ( ( "-" | "+" ) factor )* ;
factor         → unary ( ( "/" | "*" ) unary )* ;
unary          → ( "!" | "-" ) unary | primary ;
primary        → NUMBER | STRING | "true" | "false" | "nil"
               | IDENTIFIER | "(" expression ")" ;
```

## Not implemented yet

- **Functions and classes.** `fun`, `return`, `class`, `this` and `super` are reserved words, but the parser doesn't accept them yet.
- **Number subtraction** currently divides (`10 - 4` prints `2.5`).
- **Negating a non-number** (`-"text"`) crashes with a Java exception instead of a language error.

## For contributors

The AST classes in `Expr.java` and `Stmt.java` are generated. To add a node, add a line to `Tools/GenerateAst.java` and run it with the output folder as its argument. The generator still writes `package LOX;` at the top of each file (the package's old name), so change that line to `package Lang;` first, or fix the generated files afterwards.
