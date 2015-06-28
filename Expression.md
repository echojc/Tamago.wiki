## Basics

Expressions are written using an infix notation, similar to common programming languages. The following are all valid expressions:

    42
    360 / 12
    0.7 - (0.9 * 2)
    $rand * 360

Whitespace is optional.

## Operators

Five binary operators are defined:

Symbol | Operation | Example | Value
---|---|---|---
`+` | Addition | `3 + 4` | `7`
`-` | Subtraction | `2 - 5` | `-3`
`*` | Multiplication | `3 * 7` | `21`
`/` | Division | `5 / 2` | `2.5`
`%` | Modulo | `7 % 4` | `3`

For both the division and modulo operations, if the divisor is `0`, the result is defined to be `0` instead of infinity or an otherwise unhelpful result.

Parentheses (`(` and `)`) can be used to override operator precedence. `*`, `/` and `%` operators are evaluated before `+` and `-`. Operators at the same level of precedence are evaluated left to right. As with general programming best practices, it is often good practice to be explicit by using parentheses even when not strictly necessary.

Modulo with negative operands follows standard C# behaviour.

In addition, one unary operator is defined:

Symbol | Operation | Example | Value
---|---|---|---
`-` | Negation | `-(2 + 4)` | `-6`

There cannot be whitespace between the negation operator and the value it is negating.

## Variables

Two system variables are defined:

Variable | Description
---|---|---|---
`$rand` | A random real number between 0 (inclusive) and 1 (exclusive).
`$rank` | A value representing the current difficulty level between 0 (inclusive) and 1 (exclusive).

Context-specific variables are variables that only evaluate to their respective values when used with some context. Outside of the specified contexts, they evaluate to 0. Two context-specific variables are defined:

Variable | Context | Description
---|---|---|---
`$i` | Within `repeat` | The current iteration of the innermost `repeat` node, starting from 0.
`$times` | Within `repeat` | The total number of times to repeat the innermost `repeat` node as an integer. This is equivalent to the result of the expression in the `times` node rounded down.

In addition, parameters can be referenced using the syntax `$[number]` (see [[XML Reference]]).

## Informal BNF Definition

      <expr> = <term> (<op> <term>)*
      <term> = "(" <expr> ")" | "-" <term> | <number> | <var>
       <var> = "$" (<digit>+ | "rank" | "rand")
    <number> = <digit>+ <frac>? | <frac>
      <frac> = "." <digit>+
        <op> = "+" | "-" | "*" | "/" | "%"
     <digit> = [0-9]