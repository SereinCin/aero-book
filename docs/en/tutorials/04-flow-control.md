# 04 Flow Control

## if / else

```aero
let x = 10;
if (x > 0) {
    print("positive\n");
} else {
    print("non-positive\n");
}
```

Conditions go inside parentheses and must be `bool` expressions. The `else` branch is optional:

```aero
let x = 10;
if (x > 100) {
    print("big\n");
}
// when x is not greater than 100, nothing happens
```

A number cannot be used as a condition directly. `if (x)` is legal in C (nonzero means true) but a compile error in Aero — write `if (x != 0)`. This is deliberate: strict types, no implicit conversions.

## if / else if Chains

```aero
let score = 85;
if (score >= 90) {
    print("A\n");
} else if (score >= 80) {
    print("B\n");
} else if (score >= 70) {
    print("C\n");
} else {
    print("D\n");
}
```

The first true branch runs; the rest are skipped.

## New in Aero 1.2.7: optional parentheses, and elif

Since 1.2.7, `if` and `while` conditions no longer need parentheses. The parenthesized examples above still run; the two spellings are the same thing:

```aero
let x = 10;
if x > 0 {
    print("positive\n");
}

let i = 0;
while i < 5 {
    print("%d\n", i);
    i = i + 1;
}
```

Dropping the parentheses does not loosen the condition. It still has to be a bool, so `if x` is still a compile error.

`elif` is another spelling of `else if` and compiles to the same if tree:

```aero
let score = 85;
if score >= 90 {
    print("A\n");
} elif score >= 80 {
    print("B\n");
} elif score >= 70 {
    print("C\n");
} else {
    print("D\n");
}
// prints B
```

An `elif` must follow an `if`. A bare one reports:

```
error[parsing]: `elif` must follow an `if` block (write `if cond { } elif cond { }`)
```

An `elif` condition is checked for bool too. `elif 1` fails exactly like `if 1`.

When the condition is a struct literal the parentheses cannot be dropped. Without them, `Name {` reads as the start of a block. Chapter 7 covers structs.

## while Loops

```aero
let i = 0;
while (i < 5) {
    print("%d\n", i);
    i = i + 1;
}
// prints 0 1 2 3 4
```

Remember to update the loop variable, or the loop never ends. `Ctrl+C` interrupts an infinite loop.

Like `if`, a `while` condition must be a bool:

```aero
let i = 10;
while (i > 0) {
    i = i - 1;
}
print("done\n");
```

## for Loops

`for` walks over something. The shape is `for name in thing { }`, and the parentheses are optional here too:

```aero
let v: Vec<i64> = Vec::new();
v.push(10);
v.push(20);
v.push(30);
for x in v {
    print("%lld\n", x);
}
// prints 10 20 30
```

A `Vec` is an array that can grow. `Vec::new()` makes an empty one and `push` appends. It iterates directly. `break` and `continue` work the same as in a `while` loop:

```aero
let v: Vec<i64> = Vec::new();
v.push(1);
v.push(2);
v.push(3);
v.push(4);
let sum = 0;
for x in v {
    if x == 3 { continue; }
    if x > 3 { break; }
    sum = sum + x;
}
print("%lld\n", sum);   // 3
```

There is no `0..10` range syntax. To walk by index, write a `while` loop with an index variable.

A `str` does not iterate either. To look at a string byte by byte, index it (Chapter 8). Getting this wrong reports a missing `into_iter`:

```
error[type checking]: type `str` has no method `into_iter` (iteration requires a type implementing `IntoIterator`)
```

Your own types can go into a `for`, but they need `IntoIterator` and `Iterator` first. That pulls in `impl`, associated types and `Option`, which this book does not cover. Just know it exists.

## Combining Them

```aero
// print every number from 1 to 100 divisible by 3
let i = 1;
while (i <= 100) {
    if (i % 3 == 0) {
        print("%d\n", i);
    }
    i = i + 1;
}
```

`%` is modulo (remainder). `i % 3 == 0` means i is divisible by 3.

## break and continue

`break` ends the whole loop immediately; `continue` skips the rest of the current iteration and starts the next one:

```aero
// break: the first multiple of 7 up to 100, then stop
let i = 1;
while (i <= 100) {
    if (i % 7 == 0) {
        print("%d\n", i);   // 7
        break;
    }
    i = i + 1;
}
```

```aero
// continue: skip multiples of 3 and sum the rest
let i = 0;
let sum = 0;
while (i < 10) {
    i = i + 1;
    if (i % 3 == 0) { continue; }
    sum = sum + i;   // 1+2+4+5+7+8+10 = 37
}
print("%d\n", sum);
```

Both may only appear inside a loop body; outside is a compile error.

## A Scope Reminder

The `{ }` of an `if` or `while` is also a block; variables declared inside die when the block ends (Chapter 2). Watch the cost of declaring variables inside loops:

```aero
let total = 0;
let i = 0;
while (i < 10) {
    let square = i * i;   // re-declared on every iteration
    total = total + square;
    i = i + 1;
}
print(total);   // 285
```

`square` is created and discarded each iteration — fine. But if you declare a variable that should survive across iterations inside the loop, it resets every time — a classic beginner trap:

```aero
let i = 0;
while (i < 5) {
    let sum = 0;          // wrong! sum resets to 0 on every iteration
    sum = sum + i;
    i = i + 1;
}
```

`sum` belongs outside the loop.

## New in Aero 1.2.5: match

> `match` arrived in Aero 1.2.5. 1.2.6 refined the binding semantics for bare identifiers.

`match` is pattern matching, more compact than an `if / else if` chain. Three hard syntax rules:

1. The value is written in **parentheses**: `match (x)`.
2. Each arm's **body must be a brace block**.
3. Arms need no commas.

```aero
let x = 3;
match (x) {
    1 => { print("one\n"); }
    2 => { print("two\n"); }
    3 => { print("three\n"); }
    _ => { print("other\n"); }
}
// prints three
```

`_` is the wildcard, matching everything else.

**Note: Aero's `match` does not check exhaustiveness.** If the value falls outside every arm (for example the `match (x)` above with only `1` / `2` and no `_`), nothing runs and the compiler stays silent. Add `_` yourself when you want a catch-all.

### Binding patterns: bare lowercase identifiers

A **bare lowercase identifier** in an arm is a binding pattern: it binds the matched value to a new name:

```aero
let score = 85;
match (score) {
    s if s >= 90 => { print("A\n"); }
    s if s >= 80 => { print("B\n"); }
    s if s >= 70 => { print("C\n"); }
    _ => { print("D/F\n"); }
}
// prints B
```

`s` binds `score`'s value for the body, and the following `if` condition can use it.

Uppercase identifiers are not treated as bindings; they name enum variants. Use `Enum::Variant` for enum matches:

```aero
enum Color { Red, Green, Blue }

let c = Color::Green;
match (c) {
    Color::Red => { print("red\n"); }
    Color::Green => { print("green\n"); }
    Color::Blue => { print("blue\n"); }
}
```

## Exercises

1. Print every odd number from 1 to 20.
2. Sum 1 through 100 with a while loop; print 5050.
3. Starting at 1, multiply by 2 each time and print until the value exceeds 1000. Count how many numbers appear.
4. Map percentage scores to letter grades (A/B/C/D/E) with if/else if and print the result.
5. Rewrite exercise 4 with `match` and compare the two styles.
6. Build a `Vec<i64>` with five numbers and sum it with `for`; then do the same with `while` and an index, and compare the results.
7. Rewrite exercise 4 with `elif` and drop the parentheses around the conditions.
