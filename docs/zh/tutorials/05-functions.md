# 05 函数

## 定义一个函数

```aero
fn add(a: i64, b: i64) -> i64 {
    return a + b;
}

print(add(1, 2));   // 3
```

结构拆开看：

- `fn` 关键字声明函数；
- `add` 是函数名；
- `(a: i64, b: i64)` 是参数列表，每个参数 `名字: 类型`；
- `-> i64` 是返回类型；
- `{ ... }` 是函数体；
- `return` 返回值。

## 块尾表达式就是返回值

函数体最后一行如果是一个**不带分号的表达式**，它就是这个函数的返回值，等价于写 `return`：

```aero
fn add(a: i64, b: i64) -> i64 {
    a + b
}

print(add(1, 2));   // 3
```

两种写法完全等价。短的函数用尾表达式，逻辑分支多的时候用 `return`。

## 没有返回值的函数

返回类型可以省略，这样的函数"做事情但不给结果"：

```aero
fn greet(name: i64) {
    print("hello %d\n", name);
}

greet(7);   // hello 7
```

## 参数是拷贝的

Aero 的函数参数按值传递：函数里改参数，不影响调用者的变量。

```aero
fn bump(n: i64) {
    n = n + 1;
    print("inside: %d\n", n);   // inside: 11
}

let x = 10;
bump(x);
print("outside: %d\n", x);      // outside: 10，没变
```

想改调用者的变量，用引用（第 9 章）或让它返回新值。

## 递归

函数可以调用自己：

```aero
fn fact(n: i64) -> i64 {
    if (n <= 1) { return 1; }
    return n * fact(n - 1);
}

print(fact(5));   // 120
```

这是最标准的递归例子。递归函数必须有一个"终止条件"（`n <= 1`），否则无限递归直到栈溢出。

Aero 为递归程序分配了 64MB 的栈空间（相比默认的 ~1MB 大幅提升），可以安全地递归数万层。但"无限递归"仍然会栈溢出——终止条件永远是必须的。

## 前向调用：函数可以定义在后面

Aero 编译时分两遍扫描：第一遍收集所有函数签名，第二遍才生成代码。所以函数**可以互相调用、可以调用定义在后面的函数**：

```aero
fn is_even(n: i64) -> i64 {
    if (n == 0) { return 1; }
    return is_odd(n - 1);
}

fn is_odd(n: i64) -> i64 {
    if (n == 0) { return 0; }
    return is_even(n - 1);
}

print(is_even(10));   // 1（真）
print(is_odd(7));     // 1（真）
```

`is_even` 调用 `is_odd` 时，`is_odd` 还没定义——没关系，编译器已经知道它的签名了。

## 作用域规则

- 函数体是独立的块：函数里的变量、参数，外面都看不见。
- 函数参数在函数内可以重新赋值（上面 `bump` 里的 `n = n + 1`）。
- **函数定义不能嵌套**：函数体里不能再写 `fn`。所有函数都是顶层定义。

```aero
fn outer() {
    // fn inner() {}   // 错误：函数定义不允许嵌套在函数体内
}
```

## 返回值和返回路径的规则

`return` 的写法有讲究：

- 声明了 `-> i64`，函数里 `return` 必须带值。
- 没声明返回类型，`return` 不能带值。

```aero
fn f() -> i64 {
    return 1;   // 必须带值
}

fn g() {
    return;     // 空 return，提前结束
    // return 1;  // 错误
}
```

从 1.2.6 起，编译器还会检查**每一条路径**是否都返回了值。非 `void` 函数的任意一条执行路径都不能"走到函数末尾还没返回"：

```aero
fn bad(x: i64) -> i64 {
    if (x > 0) { return 1; }
    // 错误：x <= 0 时走到函数末尾，没有返回值
}
```

错误原文：

```
error[lowering]: function `bad` has return type `I64` but a path through its body reaches the end without returning a value; every branch must return or end with an expression
```

三条配套规则：

- `if` 如果要用作返回路径，**两个分支都得返回**（或者写尾表达式）。
- `match` 要覆盖全部枚举变体、有一个兜底 arm，或者使用一个覆盖所有位置的元组绑定模式（如 `(x, y)`）。
- `loop` 没有 `break` 时被视为"不会正常结束"，不需要返回。

## Aero 1.2.7 新增：const fn

函数前面加 `const` 就是编译期函数。参数全是编译期常量时，编译器直接把结果算出来，不生成运行时调用：

```aero
const fn triple(x: i64) -> i64 {
    return x * 3;
}

const LIMIT: i64 = triple(10);   // 30
print("%lld\n", LIMIT);
print("%lld\n", triple(4));      // 12
```

能算的东西不少：字面量、算术、比较、布尔运算、`let`、`if`、`while`、`match`，还有对其他 `const fn` 的调用，递归也行：

```aero
const fn fact(n: i64) -> i64 {
    if (n <= 1) { return 1; }
    return n * fact(n - 1);
}
print("%lld\n", fact(5));   // 120
```

参数不是常量时它退回普通函数调用，结果一样：

```aero
const fn double(n: i64) -> i64 { return n * 2; }
let x = 21;
print("%lld\n", double(x));     // 42，运行时算
print("%lld\n", double(100));   // 200，编译期算
```

算不出来的构造不会硬算。它退回运行时调用，不会给你一个错的值。`extern "C"` 声明和标了 `#[export]` 的函数不参与折叠。

## Aero 1.2.5 新增：闭包

> 以下为 Aero 1.2.5 新增内容。

闭包就是匿名函数，用 `|参数| -> 返回类型 { 体 }` 内联声明：

```aero
let square = |x: i64| -> i64 { x * x };
print(square(5));   // 25
```

### 多语句 block body

```aero
let f = |x: i64| -> i64 {
    let y = x * 2;
    let z = y + 1;
    z
};
print(f(5));   // 11
```

block body 最后一个表达式就是返回值，不需要写 `return`。

### 闭包与普通函数的区别

- 闭包必须显式标注参数和返回类型，编译器不从闭包体推断返回类型。
- **闭包不能捕获外部变量**，这是硬限制（1.2.6 仍然如此）。捕获会直接编译失败：

```aero
let y = 2;
// let f = |x: i64| -> i64 { x + y };
// error[lowering]: closures cannot capture outer-scope variables (not yet supported); `y` is bound in the enclosing scope
```

需要用的值，请通过参数传进去：

```aero
let y = 2;
let add_y = |x: i64, y: i64| -> i64 { x + y };
print(add_y(3, y));   // 5
```

- 调用方式和普通函数完全一样：`closure(args)`。

## 练习

1. 写一个 `max2(a, b) -> i64` 返回较大的数；再写 `max3(a, b, c)` 用两次 `max2`。
2. 写斐波那契函数 `fib(n) -> i64`（fib(0)=0, fib(1)=1, fib(n)=fib(n-1)+fib(n-2)），打印 fib(10)。
3. 写一个函数 `is_prime(n) -> i64`（返回 1 表示质数、0 表示不是），打印 2 到 30 之间所有质数。
4. 验证一下：函数里改参数，外面变量不变。
5. 把练习 1 的 `max2` 改成尾表达式写法，去掉 `return`，确认结果不变。
6. 写一个 `const fn square(n: i64) -> i64`，用它初始化一个顶层 `const`，再打印出来。
