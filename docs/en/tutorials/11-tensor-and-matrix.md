# 11 Tensor and Matrices

## Why Tensor

One of Aero's stated goals is "native support for AI computation". AI computation is built on matrix operations. Aero ships a Tensor type, matrix multiplication, element-wise operators, BLAS Level-1, and four reductions — that is what separates it from an ordinary systems language.

A Tensor is a **compile-time fixed-shape** multi-dimensional array. `tensor(2, 3)` is a matrix with 2 rows and 3 columns.

## Creating and Reading/Writing

```aero
let a = tensor(2, 3);   // 2 rows, 3 columns, zero-initialized, element type defaults to i64
print(a[0][0]);   // 0
print(a[1][2]);   // 0
```

All elements start at 0. Use `[row][col]` to read and write:

```aero
let a = tensor(2, 2);
a[0][1] = 5;
print(a[0][1]);   // 5
print(a[1][1]);   // 0, untouched
```

The element type can only be chosen at creation time:

```aero
let a = tensor(3, 4);        // i64
let b = tensor<f64>(3, 4);   // f64
b[0][0] = 1.5;
print("%f\n", b[0][0]);
```

## One-Dimensional Tensors: Vectors

```aero
let v = tensor(4);   // a vector of length 4
v[2] = 7;
print(v[2]);   // 7
print(v[0]);   // 0
```

Indexing a 1-D tensor once yields a scalar.

## Sub-tensors

Indexing a multi-dimensional tensor **once** yields a sub-tensor (one dimension fewer), which can be indexed again:

```aero
let a = tensor(2, 3);
a[1][2] = 9;
let row = a[1];        // row 1, type is a 1-D tensor of 3 elements
print(row[2]);         // 9
```

## Matrix Multiplication: matmul

```aero
let a = tensor(2, 2);
let b = tensor(2, 2);
a[0][0] = 1; a[0][1] = 2;
a[1][0] = 3; a[1][1] = 4;
b[0][0] = 5; b[0][1] = 6;
b[1][0] = 7; b[1][1] = 8;

let c = matmul(a, b);
print(c[0][0]);   // 19 = 1*5 + 2*7
print(c[0][1]);   // 22 = 1*6 + 2*8
print(c[1][1]);   // 50 = 3*6 + 4*8
```

## Dimension Rules

Matrix multiplication requires **left columns = right rows**. The result has the left matrix's row count and the right matrix's column count:

```aero
let a = tensor(1, 3);   // 1 row, 3 columns
let b = tensor(3, 2);   // 3 rows, 2 columns
let c = matmul(a, b);   // OK: 3 == 3
// c is 1 row, 2 columns
print(c[0][1]);
```

A dimension mismatch is a **compile-time error**:

```aero
let a = tensor(2, 3);
let b = tensor(2, 3);
// let c = matmul(a, b);   // compile error
```

The exact message:

```
error[type checking]: matmul dimension mismatch: 2x3 and 2x3 cannot be multiplied (left columns must equal right rows)
```

Mismatched element types also fail:

```
error[type checking]: type mismatch: element types of the two `matmul` tensors expected `i64`, got `f64`
```

Both arguments to `matmul` must be 2-D tensors; passing a scalar is rejected by type checking.

## Element-wise Operations

Tensors with the same shape support element-wise arithmetic. The result is a **new tensor**; the inputs are unchanged:

```aero
let a = tensor(2, 2);
let b = tensor(2, 2);
a[0][0] = 1; a[0][1] = 2;
a[1][0] = 3; a[1][1] = 4;
b[0][0] = 5; b[0][1] = 6;
b[1][0] = 7; b[1][1] = 8;

print(tensor_add(a, b)[1][1]);   // 12
print(tensor_sub(a, b)[0][0]);   // -4
print(tensor_mul(a, b)[1][1]);   // 32
let n = tensor_neg(a);
print(n[1][1]);                  // -4
```

Available: `tensor_add`, `tensor_sub`, `tensor_mul`, `tensor_div`, `tensor_neg`.
Both inputs must have the same shape and element type, or compilation fails.

## Reductions: sum / mean / max / min

```aero
let a = tensor(2, 3);
a[0][0] = 1; a[0][1] = 2; a[0][2] = 3;
a[1][0] = 4; a[1][1] = 5; a[1][2] = 6;

print("%d\n", sum(a));    // 21
print("%d\n", mean(a));   // 3
print("%d\n", max(a));    // 6
print("%d\n", min(a));    // 1
```

**Watch the return type**: reductions return the tensor's element type, not a fixed `f64`. `tensor(2, 3)` is an integer tensor, so `sum` / `mean` are integers — `mean` uses integer division, so the mean of `[1, 2]` is `1`, not `1.5`. Use `tensor<f64>` when you need fractional results.

## BLAS Level-1

```aero
let x = tensor<f64>(3);
x[0] = 1.0; x[1] = 2.0; x[2] = 3.0;
let y = tensor<f64>(3);
y[0] = 4.0; y[1] = 5.0; y[2] = 6.0;

print("%f\n", blas_dot(x, y));   // 32.000000
print("%f\n", blas_nrm2(x));     // 3.741657
print("%f\n", blas_asum(x));     // 6.000000
print("%d\n", blas_amax(x));     // 2, the index of the largest |x|
```

- `blas_dot`: dot product.
- `blas_nrm2`: `sqrt(sum(x*x))`.
- `blas_asum`: `sum(|x|)`.
- `blas_amax`: returns the **index**, not the value. To get the value, write `x[blas_amax(x)]`.

`blas_scal` and `blas_axpy` **do not modify their inputs**; the result is the return value:

```aero
let x = tensor<f64>(3);
x[0] = 1.0; x[1] = 2.0; x[2] = 3.0;
let scaled = blas_scal(2.0, x);
print("%f %f\n", scaled[2], x[2]);   // 6.000000 3.000000, x is unchanged
```

Writing `blas_scal(2.0, x);` as a bare statement, the way BLAS is usually called, has **no effect** — you must use the returned value.

## What Is Not There Yet

The following are not implemented — check before relying on them:

- `transpose`
- slicing and broadcasting
- tensor-level automatic differentiation (autograd)

Autograd is a separate scalar-graph API and has nothing to do with Tensor; this version does not provide copy-paste examples for it.

## GPU Kernels: A Hook for the Future

Aero can declare GPU kernels:

```aero
extern "gpu" fn add_kernel(a: i64) {}
```

`extern "gpu"` declares a function that lives on the GPU. In the current version it is merely "valid syntax, does not execute, cannot be called from CPU code" — the real NVPTX backend is on the roadmap. Just know it exists; you won't use it yet.

## Exercises

1. Create `tensor(3, 3)`, set the diagonal to 1 (identity matrix), and print `m[2][2]`.
2. Build a 2×3 and a 3×2 matrix, run `matmul`, and verify every element by hand.
3. Try `matmul` on mismatched dimensions and read the compile error.
4. Do an element-wise addition with `tensor_add`, then sum the result with `sum`, and confirm the two agree.
5. Create `tensor<f64>(2, 2)`, compute `mean`, and compare it with the integer-tensor result.
