# 03 Operators and Expressions

## Arithmetic Operations

```aero
print(1 + 2);    // 3
print(10 - 3);   // 7
print(7 * 6);    // 42
print(8 / 2);    // 4
print(-5 + 10);  // 5
```

Operators: `+` addition, `-` subtraction, `*` multiplication, `/` division, `-x` unary negation.

A few things to note:

- **Integer division truncates**. `7 / 2` evaluates to `3`, not `3.5`. When you want a fractional result, use a floating-point type (`f32`/`f64`): `7.0 / 2.0` gives `3.5`.
- **Division by zero terminates the program**. Aero checks the divisor at runtime; when it is 0 it prints a diagnostic and exits with code 3:

  ```
  aero: division by zero (line 2)
  ```

  So make sure your divisor is nonzero — don't rely on "division by zero returns 0".
- **Precedence is the same as C**: `* /` bind tighter than `+ -`, and parentheses `( )` have the highest precedence.

```aero
print(2 + 3 * 4);    // 14, not 20
print((2 + 3) * 4);  // 20
```

## Comparison Operations

```aero
print(3 < 5);     // true
print(3 > 5);     // false
print(3 <= 3);    // true
print(3 >= 4);    // false
print(3 == 3);    // true
print(3 != 4);    // true
```

Six comparison operators: `<` `>` `<=` `>=` `==` `!=`. All results are `bool`.

Both sides of a comparison must have the same type. Comparing an `i64` value with an `f64` value is a compile-time error (`type mismatch: the two comparison operands expected i64, got f64`). Compare `3` with `4`, or `3.0` with `4.5` — don't mix integers and floats.

## Logical Operations: Short-Circuiting

```aero
let x = 5;
print(x > 0 && x < 10);   // true
print(x < 0 || x > 100);  // false
print(true && false);     // false
print(true || false);     // true
```

`&&` AND, `||` OR — operands must be `bool`.

**Short-circuiting** means: when `&&`'s left side is `false`, the right side is never evaluated; when `||`'s left side is `true`, the right side is never evaluated. This is important because it allows you to safely write:

```aero
let i = 10;
if (i != 0 && 100 / i > 5) { print("ok\n"); }
```

When `i != 0` is false, `100 / i` is never actually computed, so no division by zero occurs.

## print Format Strings

If the first argument to `print` is a string, it is treated as a C-style format string, and subsequent arguments fill in the format specifiers:

```aero
print("%d + %d = %d\n", 6, 7, 6 * 7);   // 6 + 7 = 42
print("value is %d\n", 100);            // value is 100
print("%s is %d years old\n", "Aero", 1);  // Aero is 1 years old
```

- `%d` fills in an integer
- `%s` fills in a string

You can also print a single number without a format string:

```aero
print(42);   // outputs 42 (no newline)
```

## The Difference Between Expressions and Statements

An expression is something that "has a value": `1 + 2`, `x > 0`, `"abc"` are all expressions. A statement is something that "does something": `print(x);`, `let y = 5;` are statements.

In Aero, `print(expression);` must always end with a semicolon. Missing a semicolon is the most common compilation error:

```
error[parsing]: expected `;`, found ...
   --> file.aero:1:9
```

When you see this, check the previous line for a missing semicolon.

## Exercises

1. Use `print` with a format string to output `5 + 3 = 8`.
2. Write an expression that verifies `&&` short-circuiting: `false && (1 / 0 > 0)`, confirm it compiles, runs, and doesn't crash.
3. Calculate `(1 + 2) * (3 + 4) - 5`, compute the answer mentally first, then verify with the program.