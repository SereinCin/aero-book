# 07 数组与元组

## 数组：同一类型的一串值

```aero
let arr = [1, 2, 3];
print(arr[0]);   // 1
print(arr[2]);   // 3
```

数组用方括号 `[1, 2, 3]`，元素用 `arr[0]` 访问，下标从 0 开始。

数组的类型是 `[元素类型; 长度]`。上面 `arr` 的类型是 `[i64; 3]`。**长度是类型的一部分**——`[i64; 3]` 和 `[i64; 4]` 是两个不同的类型，不能互相赋值。

## 数组元素必须同类型

```aero
// let bad = [1, true];   // 错误：数组元素类型不一致
```

## 修改元素

```aero
let arr = [1, 2, 3];
arr[0] = 100;
print(arr[0]);   // 100
```

## 数组字面量直接索引

```aero
print([10, 20, 30][1]);   // 20
```

## 空数组

`[]` 推不出元素类型，必须注解：

```aero
let empty: [i64; 0] = [];
```

数组长度写在类型里，没有运行时求长度的内建函数——`len()` 只接受 `str`。需要长度时直接用你知道的常量，或者用 `Vec`（长度可运行时变化）。

## 数组的坑：越界不检查

Aero 的**原生数组**（`[T; N]`）访问**不做越界检查**（编译期只检查字面量长度的常量情况，运行时越界是未定义行为）。别写：

```aero
let arr = [1, 2, 3];
// print(arr[5]);   // 运行时越界，结果不可预测，别这么干
```

自己保证下标在 `0 <= i < 长度` 范围内。这是系统级语言的常见风格——快，但把责任交给你。

> **动态数组（Vec）的越界行为不同**：`Vec` 的 `get(i)` 和 `set(i, v)` 带有边界检查，越界时 `get` 返回 0，`set` 被忽略，不会崩溃。`Vec` 的完整方法表见[内建函数速查](../api/builtin-functions-reference.md)。

## 元组：不同类型打包

```aero
let t = (10, true);
print(t[0]);   // 10
print(t[1]);   // true
```

元组用圆括号 `(a, b)`，元素可以不同类型。类型写作 `(i64, bool)`。

元组索引**必须是整数常量**，而且**编译期检查范围**：

```aero
let t = (10, true);
print(t[0]);   // 10
// print(t[2]);   // 编译错误：元组索引越界
// print(t[i]);   // 编译错误：元组索引必须是整数常量
```

两个写不出来的语法，记住别试：

- 没有 `t.0` 写法——`t.0` 会报解析错误，只能用 `t[0]`。
- 没有解构——`let (a, b) = t;` 不支持，只能逐个取值。

元组适合"临时打包几个相关值"，比如函数返回多个结果：

```aero
fn divmod(a: i64, b: i64) -> (i64, i64) {
    return (a / b, a % b);
}

let r = divmod(17, 5);
print(r[0]);   // 3
print(r[1]);   // 2
```

## 数组 vs 元组，怎么选

- 元素同类型、数量可变逻辑（循环遍历）→ 数组。
- 少量不同类的值打包 → 元组。

注意 Aero 的原生数组**不支持在运行时改变长度**（没有 push/pop），也没法用变量做数组长度（`[i64; n]` 的 n 必须是编译期常量）。需要动态长度就用 `Vec`。

## Aero 1.2.7 新增：struct 和 union

`struct` 把几个字段打成一个类型。定义一次，之后用 `名字 { 字段: 值 }` 造值：

```aero
struct Point { x: i64, y: i64 }

let p = Point { x: 3, y: 4 };
print("%lld\n", p.x);   // 3
p.y = 7;
print("%lld\n", p.y);   // 7
```

字段用点号读和写。本书只用到这一步。struct 的泛型、`impl`、`Drop` 属于进阶内容，不展开。

第 4 章说条件里的结构体字面量要加括号，就是这件事：

```aero
struct P { x: i64 }
if (P { x: 2 }).x > 0 {
    print("ok\n");
}
```

不带括号时 `P {` 会被当成块的开头，解析就错了。

`union` 的写法跟 struct 一样，区别是所有字段共用一块内存：

```aero
union Value { i: i64, f: f64 }
```

造值时必须正好写一个字段：

```aero
let u = Value { i: 42 };
print("%lld\n", u.i);   // 42
let v = Value { f: 2.5 };
print("%f\n", v.f);     // 2.500000
```

写两个字段编译不过：

```
error[type checking]: union `Value` literal must set exactly one field, but 2 were given
```

字段名写错也报：

```
error[type checking]: union `Value` has no field `nope`
```

union 的大小等于最大那个字段。所有字段都从第 0 个字节开始，所以换个字段读，读到的是同一块字节：

```aero
union U { a: i64, b: i64 }
let u = U { a: 100 };
print("%lld\n", u.b);   // 100，同一块内存
u.b = 200;
print("%lld\n", u.a);   // 200
```

union 是 POD。赋值就是按位拷贝，不用写 `impl Copy`：

```aero
union U { a: i64, b: i64 }
let p = U { a: 5 };
let q = p;
let r = p;      // p 还在，没被移走
print("%lld %lld\n", q.a, r.a);   // 5 5
```

换个字段读出来的值取决于字节布局。别拿它当类型转换用。

## Aero 1.2.5 新增：元组模式匹配

> 以下为 Aero 1.2.5 新增内容。

元组可以直接放进 `match`，每个位置写一个子 pattern：

```aero
let point = (3, 4);
match (point) {
    (0, 0) => { print("origin\n"); }
    (x, 0) => { print("on x-axis\n"); }
    (0, y) => { print("on y-axis\n"); }
    (x, y) => { print("(%d, %d)\n", x, y); }
}
// 打印 (3, 4)
```

`(x, 0)` 里 `0` 是字面量匹配，`x` 是绑定。

全由绑定或 `_` 组成的元组模式（如 `(x, y)`）能匹配任何元组，属于穷尽模式——可以直接作为函数的唯一返回路径：

```aero
fn sum2(p: (i64, i64)) -> i64 {
    match (p) {
        (x, y) => { return x + y; }
    }
}
```

### 带 guard

```aero
let t = (3, 4);
match (t) {
    (a, b) if a > b => { print("first > second\n"); }
    (a, b) if a < b => { print("first < second\n"); }
    _ => { print("equal\n"); }
}
// 打印 first < second
```

## 练习

1. 写一个函数 `sum3(arr: [i64; 3]) -> i64` 返回三个元素之和，用 `[5, 6, 7]` 验证。
2. 写一个函数返回 `(商, 余数)`，用负数测试一次，观察结果（想想 `-17 / 5` 是 `-3` 还是 `-4`）。
3. 用循环累加 `[1, 2, 3, 4, 5]` 的元素，打印总和（提示：循环里用变量下标访问 `arr[i]`）。
4. 用元组模式匹配改写练习 2 的返回值处理：写一个 `match (divmod(17, 5))`，把商和余数分别打印。
5. 定义一个 `union Bits { i: i64, f: f64 }`，按 `i` 写 0，再按 `f` 读出来打印；换一个非零值再试一次，看看两次的结果有什么关系。
