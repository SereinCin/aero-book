# 05 Functions

## Defining a Function

```aero
fn add(a: i64, b: i64) -> i64 {
    return a + b;
}

print(add(1, 2));   // 3
```

Breaking it down:

- `fn` declares a function;
- `add` is the function name;
- `(a: i64, b: i64)` is the parameter list, each parameter written `name: type`;
- `-> i64` is the return type;
- `{ ... }` is the function body;
- `return` hands back the value.

## The Trailing Expression Is the Return Value

If the last line of a function body is an **expression without a semicolon**, it becomes the return value — exactly equivalent to `return`:

```aero
fn add(a: i64, b: i64) -> i64 {
    a + b
}

print(add(1, 2));   // 3
```

Both forms are equivalent. Use a trailing expression for short functions and `return` when there are several branches.

## Functions Without a Return Value

The return type can be omitted; such a function "does something but gives no result":

```aero
fn greet(name: i64) {
    print("hello %d\n", name);
}

greet(7);   // hello 7
```

## Arguments Are Copied

Aero passes arguments by value: changing a parameter inside the function does not affect the caller's variable.

```aero
fn bump(n: i64) {
    n = n + 1;
    print("inside: %d\n", n);   // inside: 11
}

let x = 10;
bump(x);
print("outside: %d\n", x);      // outside: 10, unchanged
```

To change the caller's variable, use a reference (Chapter 9) or return a new value.

## Recursion

A function can call itself:

```aero
fn fact(n: i64) -> i64 {
    if (n <= 1) { return 1; }
    return n * fact(n - 1);
}

print(fact(5));   // 120
```

This is the standard recursion example. A recursive function must have a base case (`n <= 1`); otherwise it recurses until the stack overflows.

Aero gives recursive programs a 64 MB stack (versus the usual ~1 MB), so tens of thousands of frames are safe. Infinite recursion still overflows — the base case is always mandatory.

## Forward Calls: Functions May Be Defined Later

Aero scans in two passes: the first collects every function signature, the second generates code. So functions **can call each other and can call functions defined later**:

```aero
fn is_even(n: i64) -> i64 {
    if (n == 0) { return 1; }
    return is_odd(n - 1);
}

fn is_odd(n: i64) -> i64 {
    if (n == 0) { return 0; }
    return is_even(n - 1);
}

print(is_even(10));   // 1 (true)
print(is_odd(7));     // 1 (true)
```

When `is_even` calls `is_odd`, `is_odd` has not been defined yet — that's fine, the compiler already knows its signature.

## Scope Rules

- A function body is its own block: variables and parameters inside are invisible outside.
- Parameters can be reassigned inside the function (the `n = n + 1` in `bump` above).
- **Function definitions cannot be nested**: you cannot write `fn` inside a function body. All functions are top-level.

```aero
fn outer() {
    // fn inner() {}   // error: function definitions cannot be nested
}
```

## Return Values and Return Paths

The rules for `return`:

- With `-> i64`, `return` must carry a value.
- Without a return type, `return` must not carry a value.

```aero
fn f() -> i64 {
    return 1;   // must carry a value
}

fn g() {
    return;     // bare return, exits early
    // return 1;  // error
}
```

Since 1.2.6, the compiler also checks **every path**. No path through a non-`void` function may "reach the end without returning":

```aero
fn bad(x: i64) -> i64 {
    if (x > 0) { return 1; }
    // error: when x <= 0, execution reaches the end without a value
}
```

The exact message:

```
error[lowering]: function `bad` has return type `I64` but a path through its body reaches the end without returning a value; every branch must return or end with an expression
```

Three companion rules:

- An `if` used as a return path must return from **both** branches (or use trailing expressions).
- `match` must cover all enum variants, include a catch-all arm, or use a tuple binding pattern that covers every position (such as `(x, y)`).
- A `loop` without `break` is treated as never returning normally, so no return is required.

## New in Aero 1.2.7: const fn

Put `const` in front of a function and it becomes a compile-time function. When every argument is a compile-time constant, the compiler computes the result and emits no runtime call:

```aero
const fn triple(x: i64) -> i64 {
    return x * 3;
}

const LIMIT: i64 = triple(10);   // 30
print("%lld\n", LIMIT);
print("%lld\n", triple(4));      // 12
```

A fair amount folds: literals, arithmetic, comparisons, boolean logic, `let`, `if`, `while`, `match`, and calls to other `const fn`s, recursion included:

```aero
const fn fact(n: i64) -> i64 {
    if (n <= 1) { return 1; }
    return n * fact(n - 1);
}
print("%lld\n", fact(5));   // 120
```

When an argument is not constant it falls back to an ordinary call and the result is the same:

```aero
const fn double(n: i64) -> i64 { return n * 2; }
let x = 21;
print("%lld\n", double(x));     // 42, computed at runtime
print("%lld\n", double(100));   // 200, computed at compile time
```

Anything the evaluator cannot handle is not forced. It falls back to a runtime call rather than handing you a wrong value. `extern "C"` declarations and `#[export]` functions never fold.

## New in Aero 1.2.5: Closures

> The following was added in Aero 1.2.5.

A closure is an anonymous function, declared inline as `|params| -> return_type { body }`:

```aero
let square = |x: i64| -> i64 { x * x };
print(square(5));   // 25
```

### Multi-statement block body

```aero
let f = |x: i64| -> i64 {
    let y = x * 2;
    let z = y + 1;
    z
};
print(f(5));   // 11
```

The last expression of a block body is the return value; no `return` needed.

### How Closures Differ from Functions

- Closures must annotate both parameters and return type; the compiler does not infer the return type from the body.
- **Closures cannot capture outer variables.** This is a hard limit (still true in 1.2.6). Capturing fails at compile time:

```aero
let y = 2;
// let f = |x: i64| -> i64 { x + y };
// error[lowering]: closures cannot capture outer-scope variables (not yet supported); `y` is bound in the enclosing scope
```

Pass the values you need as parameters instead:

```aero
let y = 2;
let add_y = |x: i64, y: i64| -> i64 { x + y };
print(add_y(3, y));   // 5
```

- Calling works exactly like a normal function: `closure(args)`.

## Exercises

1. Write `max2(a, b) -> i64` returning the larger value, then `max3(a, b, c)` using `max2` twice.
2. Write a Fibonacci function `fib(n) -> i64` (fib(0)=0, fib(1)=1, fib(n)=fib(n-1)+fib(n-2)) and print fib(10).
3. Write `is_prime(n) -> i64` (1 for prime, 0 otherwise) and print every prime between 2 and 30.
4. Verify that changing a parameter inside a function leaves the caller's variable unchanged.
5. Rewrite `max2` from exercise 1 with a trailing expression instead of `return`, and confirm the result is unchanged.
6. Write `const fn square(n: i64) -> i64`, use it to initialize a top-level `const`, and print it.
