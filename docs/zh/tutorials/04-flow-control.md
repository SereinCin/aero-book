# 04 流程控制

## if / else

```aero
let x = 10;
if (x > 0) {
    print("positive\n");
} else {
    print("non-positive\n");
}
```

条件写在括号里，必须是 `bool` 表达式。`else` 可以省略：

```aero
let x = 10;
if (x > 100) {
    print("big\n");
}
// x 不大于 100 时什么也不做
```

条件里 `x` 这种数字不能直接当条件用。`if (x)` 在 C 里合法（非零即真），在 Aero 里是编译错误——你必须写 `if (x != 0)`。这是刻意设计：类型严格，不搞隐式转换。

## if / else if 链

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

从上往下找第一个条件为真的分支执行，其余跳过。

## Aero 1.2.7 新增：括号可省，elif 也能用

1.2.7 起 if 和 while 的条件不用非套括号。前面那些带括号的例子照旧能跑，两种写法是一回事：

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

括号省了，条件还是得 bool。`if x` 照样编译不过，这条没松。

`elif` 是 `else if` 的另一个写法，编译出来是同一棵 if 树：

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
// 打印 B
```

`elif` 前面必须有个 `if`。光秃秃写一个会报：

```
error[parsing]: `elif` must follow an `if` block (write `if cond { } elif cond { }`)
```

elif 的条件一样查 bool。`elif 1` 这种写法和 `if 1` 一样编译不过。

条件是结构体字面量时括号不能省。不带括号，`名字 {` 会被当成块的开始，第 7 章讲 struct 时再细说。

## while 循环

```aero
let i = 0;
while (i < 5) {
    print("%d\n", i);
    i = i + 1;
}
// 输出 0 1 2 3 4
```

循环体里记得改条件变量，否则死循环。按 `Ctrl+C` 能中断一个死循环程序。

while 的条件和 if 一样必须是 bool：

```aero
let i = 10;
while (i > 0) {
    i = i - 1;
}
print("done\n");
```

## for 循环

`for` 用来遍历。写法 `for 变量 in 东西 { }`，括号同样可省：

```aero
let v: Vec<i64> = Vec::new();
v.push(10);
v.push(20);
v.push(30);
for x in v {
    print("%lld\n", x);
}
// 打印 10 20 30
```

`Vec` 是能改长度的数组。`Vec::new()` 造一个空的，`push` 往末尾塞。它能直接 for。`break` 和 `continue` 在 for 里跟 while 一样：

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

没有 `0..10` 这种区间写法。要按下标走，自己写 while 加下标变量。

`str` 也不能直接 for。想逐字节看字符串，用下标（第 8 章）。写错了编译器会说缺 `into_iter`：

```
error[type checking]: type `str` has no method `into_iter` (iteration requires a type implementing `IntoIterator`)
```

自己写的类型也能进 for，但得先实现 `IntoIterator` 和 `Iterator`。这要 `impl`、关联类型和 `Option`，本书不展开。知道有这回事就行。

## 组合使用

```aero
// 打印 1 到 100 之间所有能被 3 整除的数
let i = 1;
while (i <= 100) {
    if (i % 3 == 0) {
        print("%d\n", i);
    }
    i = i + 1;
}
```

`%` 是取模（余数）。`i % 3 == 0` 表示 i 能被 3 整除。

## break 和 continue

`break` 立刻结束整个循环，`continue` 跳过本轮剩下的部分、直接进入下一轮：

```aero
// break：100 以内第一个 7 的倍数，找到就停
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
// continue：跳过 3 的倍数，把其余的数加起来
let i = 0;
let sum = 0;
while (i < 10) {
    i = i + 1;
    if (i % 3 == 0) { continue; }
    sum = sum + i;   // 1+2+4+5+7+8+10 = 37
}
print("%d\n", sum);
```

两者都只能写在循环体里，写在循环外会编译报错。

## 作用域提醒

if 和 while 的 `{ }` 也是块，块内声明的变量出块即失效（第 2 章讲过）。注意循环里声明变量的代价：

```aero
let total = 0;
let i = 0;
while (i < 10) {
    let square = i * i;   // 每次循环都重新声明
    total = total + square;
    i = i + 1;
}
print(total);   // 285
```

`square` 每次循环新建，用完即弃，没问题。但如果你在循环里声明一个"要跨循环保存"的变量，它会被反复重置——这是新手最容易踩的坑之一：

```aero
let i = 0;
while (i < 5) {
    let sum = 0;          // 错！每次循环 sum 都归零
    sum = sum + i;
    i = i + 1;
}
```

`sum` 应该声明在循环外面。

## Aero 1.2.5 新增：match 表达式

> `match` 是 Aero 1.2.5 引入的。1.2.6 起补充了裸标识符的绑定语义。

`match` 是模式匹配，比 `if / else if` 链更简洁。语法有三条硬要求：

1. 被匹配的值写在**括号**里：`match (x)`。
2. 每个 arm 的**分支体必须是花括号块**。
3. arm 之间不需要逗号。

```aero
let x = 3;
match (x) {
    1 => { print("one\n"); }
    2 => { print("two\n"); }
    3 => { print("three\n"); }
    _ => { print("other\n"); }
}
// 打印 three
```

`_` 是通配符，匹配其他所有情况。

**注意：Aero 的 `match` 不做穷尽性检查。** 真值可能落到所有 arm 之外（比如上面的 `match (x)` 只写 `1` / `2` 且没有 `_`），这时什么都不执行，编译器不报错。想要"兜底"就自己写 `_`。

### 绑定模式：小写裸标识符

arm 里出现的**小写开头裸标识符**是绑定模式，它把被匹配的值绑到一个新名字上：

```aero
let score = 85;
match (score) {
    s if s >= 90 => { print("A\n"); }
    s if s >= 80 => { print("B\n"); }
    s if s >= 70 => { print("C\n"); }
    _ => { print("D/F\n"); }
}
// 打印 B
```

`s` 把 `score` 的值绑定给分支体，后面的 `if` 条件可以引用它。

大写开头的标识符不会被当成绑定，而是当作枚举变体的名字。写枚举匹配时用 `Enum::Variant` 最清楚：

```aero
enum Color { Red, Green, Blue }

let c = Color::Green;
match (c) {
    Color::Red => { print("red\n"); }
    Color::Green => { print("green\n"); }
    Color::Blue => { print("blue\n"); }
}
```

## 练习

1. 打印 1 到 20 之间所有奇数。
2. 用 while 计算 1 到 100 的和，输出 5050。
3. 写一个程序：从 1 开始，每次乘 2，打印，直到超过 1000。看它打印几个数。
4. 用 if/else if 把百分制成绩映射成等级（A/B/C/D/E），打印出来。
5. 用 `match` 重写第 4 题，体会两种写法的差别。
6. 造一个 `Vec<i64>` 装五个数，用 for 求和；再用 while 加下标写一遍，对一下结果。
7. 把第 4 题的 if/else if 链改成 `elif`，条件外面的括号去掉。
