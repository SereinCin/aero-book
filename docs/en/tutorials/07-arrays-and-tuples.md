# 07 Arrays and Tuples

## Arrays: A Sequence of Values of One Type

```aero
let arr = [1, 2, 3];
print(arr[0]);   // 1
print(arr[2]);   // 3
```

Arrays use brackets `[1, 2, 3]`; elements are accessed as `arr[0]`, zero-based.

An array's type is `[element_type; length]`. `arr` above has type `[i64; 3]`. **The length is part of the type** — `[i64; 3]` and `[i64; 4]` are different types and cannot be assigned to each other.

## Elements Must Share a Type

```aero
// let bad = [1, true];   // error: array elements have inconsistent types
```

## Modifying Elements

```aero
let arr = [1, 2, 3];
arr[0] = 100;
print(arr[0]);   // 100
```

## Indexing an Array Literal Directly

```aero
print([10, 20, 30][1]);   // 20
```

## Empty Arrays

`[]` cannot infer its element type, so it needs an annotation:

```aero
let empty: [i64; 0] = [];
```

The length lives in the type, and there is no runtime length builtin — `len()` accepts only `str`. When you need the length, use the constant you already know, or use `Vec`, whose length can change at runtime.

## Array Pitfall: No Bounds Checking

Aero's **native arrays** (`[T; N]`) perform **no bounds checks** at access time (only constant literal cases are checked at compile time; out-of-range at runtime is undefined behavior). Don't write:

```aero
let arr = [1, 2, 3];
// print(arr[5]);   // out-of-bounds at runtime, unpredictable — never do this
```

Guarantee `0 <= i < length` yourself. That is normal for systems languages — fast, but the responsibility is yours.

> **Dynamic arrays (Vec) behave differently**: `Vec::get(i)` and `set(i, v)` are bounds-checked. Out of range, `get` returns 0 and `set` is ignored — no crash. See the [builtin function reference](../api/builtin-functions-reference.md) for the full Vec method table.

## Tuples: Packing Different Types

```aero
let t = (10, true);
print(t[0]);   // 10
print(t[1]);   // true
```

Tuples use parentheses `(a, b)`; elements may have different types. The type is `(i64, bool)`.

Tuple indexes **must be integer constants**, checked for range at compile time:

```aero
let t = (10, true);
print(t[0]);   // 10
// print(t[2]);   // compile error: tuple index out of range
// print(t[i]);   // compile error: tuple index must be an integer constant
```

Two syntaxes that do not exist — don't try them:

- There is no `t.0` — `t.0` is a parse error; use `t[0]`.
- There is no destructuring — `let (a, b) = t;` is unsupported; read elements one by one.

Tuples are good for "temporarily packing a few related values", for example returning multiple results:

```aero
fn divmod(a: i64, b: i64) -> (i64, i64) {
    return (a / b, a % b);
}

let r = divmod(17, 5);
print(r[0]);   // 3
print(r[1]);   // 2
```

## Array vs Tuple

- Same element type and logical looping → array.
- A few values of different types packed together → tuple.

Note that Aero's native arrays **cannot change length at runtime** (no push/pop), and the length cannot be a variable (`[i64; n]` requires a compile-time constant). Use `Vec` when you need dynamic length.

## New in Aero 1.2.7: struct and union

A `struct` packs a few fields into one type. Define it once, then build values with `Name { field: value }`:

```aero
struct Point { x: i64, y: i64 }

let p = Point { x: 3, y: 4 };
print("%lld\n", p.x);   // 3
p.y = 7;
print("%lld\n", p.y);   // 7
```

Fields are read and written with a dot. This book stops there. Generic structs, `impl` and `Drop` are advanced material and stay out of scope.

Chapter 4 said a struct literal in a condition needs parentheses. This is that:

```aero
struct P { x: i64 }
if (P { x: 2 }).x > 0 {
    print("ok\n");
}
```

Without them, `P {` reads as the start of a block and parsing goes wrong.

A `union` is spelled like a struct, but all fields share one chunk of memory:

```aero
union Value { i: i64, f: f64 }
```

A union literal must set exactly one field:

```aero
let u = Value { i: 42 };
print("%lld\n", u.i);   // 42
let v = Value { f: 2.5 };
print("%f\n", v.f);     // 2.500000
```

Two fields do not compile:

```
error[type checking]: union `Value` literal must set exactly one field, but 2 were given
```

An unknown field reports too:

```
error[type checking]: union `Value` has no field `nope`
```

A union is as large as its biggest field. Every field starts at byte 0, so reading through another field shows the same bytes:

```aero
union U { a: i64, b: i64 }
let u = U { a: 100 };
print("%lld\n", u.b);   // 100, the same memory
u.b = 200;
print("%lld\n", u.a);   // 200
```

A union is POD. Assignment copies the bits, so no `impl Copy` is needed:

```aero
union U { a: i64, b: i64 }
let p = U { a: 5 };
let q = p;
let r = p;      // p is still there, nothing moved
print("%lld %lld\n", q.a, r.a);   // 5 5
```

What you get back through another field depends on the byte layout. Do not use it as a cast.

## New in Aero 1.2.5: Tuple Pattern Matching

> The following was added in Aero 1.2.5.

A tuple can go straight into `match`, with one sub-pattern per position:

```aero
let point = (3, 4);
match (point) {
    (0, 0) => { print("origin\n"); }
    (x, 0) => { print("on x-axis\n"); }
    (0, y) => { print("on y-axis\n"); }
    (x, y) => { print("(%d, %d)\n", x, y); }
}
// prints (3, 4)
```

In `(x, 0)`, the `0` is a literal match and `x` is a binding.

A tuple pattern made entirely of bindings or `_` (such as `(x, y)`) matches any tuple and is exhaustive — it can serve as a function's only return path:

```aero
fn sum2(p: (i64, i64)) -> i64 {
    match (p) {
        (x, y) => { return x + y; }
    }
}
```

### With guards

```aero
let t = (3, 4);
match (t) {
    (a, b) if a > b => { print("first > second\n"); }
    (a, b) if a < b => { print("first < second\n"); }
    _ => { print("equal\n"); }
}
// prints first < second
```

## Exercises

1. Write `sum3(arr: [i64; 3]) -> i64` returning the sum of the three elements; verify with `[5, 6, 7]`.
2. Write a function returning `(quotient, remainder)`; test with negative numbers and observe whether `-17 / 5` is `-3` or `-4`.
3. Sum the elements of `[1, 2, 3, 4, 5]` with a loop (hint: use a variable index into `arr[i]`).
4. Rewrite the result handling of exercise 2 with tuple pattern matching: write `match (divmod(17, 5))` and print the quotient and remainder separately.
5. Define `union Bits { i: i64, f: f64 }`, write 0 through `i`, then read it back through `f` and print it. Try a nonzero value and see how the two results relate.
