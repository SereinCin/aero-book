# 11 Tensor 与矩阵

## 为什么要 Tensor

Aero 的定位之一是"原生支持 AI 计算"。AI 计算的核心是矩阵运算。Aero 内置了张量（Tensor）类型、矩阵乘法、逐元素算子、BLAS Level-1 和四个归约，这是它区别于普通系统语言的地方。

Tensor 是**编译期固定形状**的多维数组。`tensor(2, 3)` 就是一个 2 行 3 列的矩阵。

## 创建与读写

```aero
let a = tensor(2, 3);   // 2 行 3 列，零初始化，元素类型默认 i64
print(a[0][0]);   // 0
print(a[1][2]);   // 0
```

所有元素初始为 0。用 `[行][列]` 读写：

```aero
let a = tensor(2, 2);
a[0][1] = 5;
print(a[0][1]);   // 5
print(a[1][1]);   // 0，没动过
```

只有在创建时才能指定元素类型：

```aero
let a = tensor(3, 4);        // i64
let b = tensor<f64>(3, 4);   // f64
b[0][0] = 1.5;
print("%f\n", b[0][0]);
```

## 一维张量：向量

```aero
let v = tensor(4);   // 长度 4 的向量
v[2] = 7;
print(v[2]);   // 7
print(v[0]);   // 0
```

一维张量索引一次就是标量。

## 子张量

多维张量索引**一次**得到的是"子张量"（少一维），还能继续索引：

```aero
let a = tensor(2, 3);
a[1][2] = 9;
let row = a[1];        // 取第 1 行，类型是 3 元素的一维张量
print(row[2]);         // 9
```

## 矩阵乘法：matmul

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

## 维度规则

矩阵乘法要求 **左矩阵的列数 = 右矩阵的行数**。结果的行数 = 左矩阵行数，列数 = 右矩阵列数：

```aero
let a = tensor(1, 3);   // 1 行 3 列
let b = tensor(3, 2);   // 3 行 2 列
let c = matmul(a, b);   // OK：3 == 3
// c 是 1 行 2 列
print(c[0][1]);
```

维度不匹配，**编译期直接报错**：

```aero
let a = tensor(2, 3);
let b = tensor(2, 3);
// let c = matmul(a, b);   // 编译错误
```

错误原文：

```
error[type checking]: matmul dimension mismatch: 2x3 and 2x3 cannot be multiplied (left columns must equal right rows)
```

两个张量的元素类型不一致也会报错：

```
error[type checking]: type mismatch: element types of the two `matmul` tensors expected `i64`, got `f64`
```

`matmul` 的参数必须是二维张量，传标量会被类型检查拦下。

## 逐元素运算

`tensor(2, 3)` 这种形状相同的张量可以逐元素做四则运算，结果是一个**新张量**，入参不变：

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

可用的函数：`tensor_add`、`tensor_sub`、`tensor_mul`、`tensor_div`、`tensor_neg`。
两个入参的形状和元素类型必须一致，否则编译期报错。

## 归约：sum / mean / max / min

```aero
let a = tensor(2, 3);
a[0][0] = 1; a[0][1] = 2; a[0][2] = 3;
a[1][0] = 4; a[1][1] = 5; a[1][2] = 6;

print("%d\n", sum(a));    // 21
print("%d\n", mean(a));   // 3
print("%d\n", max(a));    // 6
print("%d\n", min(a));    // 1
```

**注意返回类型**：归约返回的是张量的元素类型，不是固定 `f64`。`tensor(2, 3)` 是整数张量，所以 `sum` / `mean` 都是整数——`mean` 走整数除法，`[1, 2]` 的 mean 是 `1`，不是 `1.5`。要小数就创建 `tensor<f64>`。

## BLAS Level-1

```aero
let x = tensor<f64>(3);
x[0] = 1.0; x[1] = 2.0; x[2] = 3.0;
let y = tensor<f64>(3);
y[0] = 4.0; y[1] = 5.0; y[2] = 6.0;

print("%f\n", blas_dot(x, y));   // 32.000000
print("%f\n", blas_nrm2(x));     // 3.741657
print("%f\n", blas_asum(x));     // 6.000000
print("%d\n", blas_amax(x));     // 2，|x| 最大元素的下标
```

- `blas_dot`：点积。
- `blas_nrm2`：`sqrt(sum(x*x))`。
- `blas_asum`：`sum(|x|)`。
- `blas_amax`：返回 **下标**，不是数值。取最大值本身要写 `x[blas_amax(x)]`。

`blas_scal` 和 `blas_axpy` **不修改入参**，结果在返回值里：

```aero
let x = tensor<f64>(3);
x[0] = 1.0; x[1] = 2.0; x[2] = 3.0;
let scaled = blas_scal(2.0, x);
print("%f %f\n", scaled[2], x[2]);   // 6.000000 3.000000，x 没变
```

照 BLAS 习惯把 `blas_scal(2.0, x);` 当语句写，是**没有任何效果**的——必须接返回值。

## 现在没有的

以下能力尚未实装，写之前先确认：

- `transpose`（转置）
- 切片、广播
- 张量级自动微分（autograd）

自动微分是另一套独立的标量图接口，和 Tensor 没有关系，本阶段不提供可复制示例。

## GPU kernel：给未来留的口子

Aero 支持声明 GPU kernel：

```aero
extern "gpu" fn add_kernel(a: i64) {}
```

`extern "gpu"` 声明一个 GPU 上的函数。当前版本里它只是"声明合法、不执行、不能从 CPU 代码调用"，真正的 NVPTX 后端在路线图上。你知道有这个东西就行，暂时用不上。

## 练习

1. 创建 `tensor(3, 3)`，把对角线元素都设为 1（单位矩阵），打印 `m[2][2]` 验证。
2. 写两个 2×3 和 3×2 的矩阵做 `matmul`，手算验证结果的每个元素。
3. 试试 `matmul` 两个维度不匹配的矩阵，读编译错误。
4. 用 `tensor_add` 做一次逐元素加法，再用 `sum` 求和，验证两个结果一致。
5. 创建 `tensor<f64>(2, 2)`，算 `mean`，对比整数张量的 `mean` 结果。
