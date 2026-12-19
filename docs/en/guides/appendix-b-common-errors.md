# Appendix B: Common Errors and Fixes

A collection of the errors beginners hit most often: what each one looks like, why it happens, and how to fix it.

Aero's error format is consistent:

```
error[stage]: message
   --> file:line:col
```

The stage names are `parsing` (syntax), `lowering` (name resolution, return paths), `type checking` (types), `borrow checking` (borrows), and `codegen` (code generation).

## Reading Columns on Chinese Lines

The column counts **characters**, not bytes. On a line with Chinese text it points at the Nth character, not the Nth byte, and the caret drawn in the terminal follows the characters, landing on the failing symbol.

Editors are a different story. LSP diagnostics report positions in UTF-16 code units, as the protocol requires. One Chinese character is one unit, an emoji is two.

## Missing Semicolon

```
error[parsing]: expected `;`, found ...
   --> file.aero:1:9
```

**Cause**: a statement is missing its trailing `;`. **Fix**: add the semicolon at the end of the previous line. Aero statements (`let`, assignment, `print`, `return`) all need semicolons.

## Type Mismatch (Implicit Narrowing)

```
error[type checking]: type mismatch: assignment expected `i32`, got `i64`
```

**Cause**: assigning an `i64` value to an `i32` variable. Aero refuses implicit narrowing. **Fix**: use `i64` on both sides, or declare the variable as `i64`. Integer literals can adapt to any integer type; variables cannot:

```aero
let x = 10000000000;      // i64
// let y: i32 = x;        // error
let y: i32 = 5;           // literal is fine
```

## Undefined Variable / Function

```
error[lowering]: undefined variable `x`
error[lowering]: undefined function `foo`
```

**Cause**: a misspelled name, or a variable used outside its block (a scope problem). **Fix**: check spelling; make sure the variable is declared in the block that uses it (or an outer one).

## Duplicate Declaration

```
error[lowering]: variable `x` is already declared in this scope
```

**Cause**: two `let`s with the same name in one scope. **Fix**: rename one, or move the declaration outward. Aero has no shadowing.

## Borrow Conflicts

```
error[borrow checking]: cannot mutably borrow: the variable is already borrowed (mutable borrows must be exclusive)
error[borrow checking]: cannot immutably borrow: the variable is already mutably borrowed
error[borrow checking]: variable cannot be assigned while borrowed (end the borrow first)
```

**Cause**: violating the borrow rules from Chapter 9 — a mutable borrow that is not exclusive, or writing the source while borrowed. **Fix**: let the conflicting borrow end earlier (NLL ends a borrow after its last use), or reorder the code.

## Non-boolean if / while Condition

```
error[type checking]: if condition requires a boolean type, got `i64`
```

**Cause**: `if (x)` treats an integer as a condition, which Aero forbids. **Fix**: write `if (x != 0)`.

## Nested Function Definitions

```
error[lowering]: function definitions cannot be nested inside function bodies
```

**Cause**: an `fn` inside a function body. **Fix**: define all functions at the top level.

## Missing Return on Some Path

```
error[lowering]: function `bad` has return type `I64` but a path through its body reaches the end without returning a value; every branch must return or end with an expression
```

**Cause**: returning in only one branch, leaving another path falling off the end. **Fix**: return from every path, or end with a trailing block expression.

## Closure Capturing an Outer Variable

```
error[lowering]: closures cannot capture outer-scope variables (not yet supported); `y` is bound in the enclosing scope
```

**Cause**: a closure uses an outer variable directly. **Fix**: pass the value in as a parameter.

## for Over a Non-Iterable

```
error[type checking]: type `str` has no method `into_iter` (iteration requires a type implementing `IntoIterator`)
```

**Cause**: `for` only accepts types that implement `IntoIterator`. `Vec` does, `str` does not. **Fix**: use a `Vec`, or drive a `while` loop with an index. Your own types need `impl IntoIterator` and `impl Iterator`.

## union Literal Sets Several Fields

```
error[type checking]: union `V` literal must set exactly one field, but 2 were given
```

**Cause**: union fields share one chunk of memory, so only one can be set. **Fix**: set a single field, or use a struct.

## union Has No Such Field

```
error[type checking]: union `V` has no field `nope`
```

**Cause**: the field name is misspelled, or that field is not part of this union. **Fix**: match the definition.

## pub in the Wrong Place

```
error[lowering]: `pub` is only allowed at the top level of a module
error[parsing]: expected `fn` in impl body, found `pub`
```

**Cause**: `pub` only goes in front of a top-level item — not inside a function body, not inside an `impl`. **Fix**: move it to the top level, or drop it. It has no effect on visibility today.

## elif Without an if

```
error[parsing]: `elif` must follow an `if` block (write `if cond { } elif cond { }`)
```

**Cause**: `elif` is only valid inside an if chain. **Fix**: put an `if` in front of it, or make the branch a separate `if`.

## const fn Did Not Fold

Not an error. When an argument is not a constant, or the body contains something the evaluator cannot handle, a `const fn` behaves like an ordinary function and runs at runtime. The result is the same; just don't count on it being expanded at compile time.

## Tuple Index Problems

```
error[type checking]: tuple index must be an integer constant within range
error[parsing]: expected identifier, found integer
```

**Cause**: a variable index, an out-of-range index, or the `t.0` form. **Fix**: tuple indexes must be literal constants, written `t[0]` (no `t.0`). For dynamic indexing, use an array.

## Forgetting to Free Strings

Not a compile error — memory grows at runtime. **Symptom**: memory rises the longer the program runs.

**Cause**: results of `int_to_str`, `substr`, or runtime concatenation are never `str_free`d. **Fix**: free them after use (see Chapter 8, "Who frees it").

## Arena Overflow

```
arena overflow: alloc() needs 2 slot(s) = 16 bytes, capacity is 8 bytes
```

**Symptom**: the program prints that line and exits with code 3.

**Cause**: `alloc` exceeded the `arena(N)` capacity. **Fix**: raise `N`, or check the allocation logic.

## Top-level Statements in a Library Package

```
error: library mathlib may only contain declarations; non-declaration statement at line 1
```

**Cause**: a dependency's `main.aero` contains executable statements such as `print(...)`. **Fix**: library packages should contain function definitions only.

## Disallowed extern Function Types

```
error[lowering]: extern "C" parameter `x` type `bool` is not C ABI compatible (only i32/i64/f32/f64/*T/str)
```

**Cause**: `bool` (or arrays, tuples) cannot cross the C ABI. **Fix**: use `i32`/`i64`/`f32`/`f64`/`str`/`*T` for parameters and `i32`/`i64`/`f32`/`f64`/`*T`/void for returns.

## matmul Dimension Mismatch

```
error[type checking]: matmul dimension mismatch: 2x3 and 2x3 cannot be multiplied (left columns must equal right rows)
```

**Cause**: left columns ≠ right rows. **Fix**: check both shapes (`tensor(rows, cols)`).

## Generic Parameter Name Collision

```
error[lowering]: generic type parameter `i64` collides with a builtin type name
```

**Cause**: using `i64`/`i32`/`bool`/`str` as a generic parameter name. **Fix**: use names like `T` or `U`.

## Native Array Out of Bounds

The compiler checks only constant literal cases; out-of-range at runtime is undefined behavior. **Fix**: guarantee the index is in `[0, len)`.

> **Vec dynamic arrays**: `get(i)` returns 0 when out of range and `set(i, v)` ignores the write — no crash, no memory corruption.

## Division by Zero

Aero checks the divisor at runtime; when it is 0 the program prints `aero: division by zero (line N)` and exits with code 3. Make sure your divisor is nonzero.

## No Squiggles in the Editor

VS Code has the Aero extension (`aero-lang`) installed, but mistakes are not underlined.

**Cause**: syntax highlighting works out of the box, but compile diagnostics need the extension's language service. **Fix**: update the extension to the latest version, and point `aero.lsp.executablePath` at the full path of `aero.exe`. Older extensions handle the diagnostic format unreliably and may drop every diagnostic even when the path is correct. Newer ones report positions in UTF-16 columns, so lines with Chinese land in the right place.

## If You Get Stuck

- Read the first line: `error[stage]`.
- The stage tells you where to look: `parsing` for syntax, `lowering` for names and return paths, `type checking` for types, `borrow checking` for borrows, `codegen` rarely.
- Messages are in English but the format is fixed. Find the matching entry in this chapter.
