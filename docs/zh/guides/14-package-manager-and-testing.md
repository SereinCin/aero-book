# 14 包管理器与测试

## 什么是包

从第 1 章到现在，你写的都是**单文件程序**。真实项目要拆文件、组织目录、跑测试。Aero 的包（package）就是干这个的。

一个包就是一个目录，结构固定：

```
mytool/
├── Aero.toml        # 包描述文件
└── src/
    └── main.aero    # 主程序
```

## 创建包

```bash
aero new mytool
```

自动生成：

- `Aero.toml`：包名、版本、edition；
- `src/main.aero`：一个打印 `Hello, Aero!` 的骨架。

生成的 `Aero.toml`：

```toml
[package]
name = "mytool"
version = "0.1.0"
edition = "2024"
```

## 运行和构建

在包目录里：

```bash
aero run          # 编译并运行 src/main.aero
aero build        # 编译成独立可执行文件
```

`aero build` 的输出在 `target/aero/mytool.exe`。整个构建流程和单文件一样，只是多了包的概念。

## 依赖：拆代码库

项目大了，把公共代码抽成**库包**（只有函数定义、没有 main），主包引用它。

假设 `libs/mathlib` 目录：

```toml
# libs/mathlib/Aero.toml
[package]
name = "mathlib"
version = "0.1.0"
```

```aero
// libs/mathlib/src/main.aero —— 库包，提供函数
fn square(x: i64) -> i64 {
    return x * x;
}
```

主包在 `Aero.toml` 里声明依赖：

```toml
[package]
name = "mytool"
version = "0.1.0"

[dependencies]
mathlib = { path = "../libs/mathlib" }
```

主程序的 `src/main.aero` 直接调用库里的函数：

```aero
print(square(9));   // 81
```

编译时，Aero 会把依赖库的代码和主程序**合并成一份源码**再编译。规则：

- 库包提供函数，主包调用；
- 库包的顶层**不能有可执行语句**（`print(...)` 之类的语句会被拒绝）——库只提供定义；
- 函数名不能重复。

## pub：现在只是个标记

`pub` 能写在顶层条目前面：

```aero
pub fn square(x: i64) -> i64 {
    return x * x;
}
```

它现在不影响可见性。Aero 还没有访问控制，库包里的函数写不写 `pub`，主包都能调。`pub(crate)`、`pub(super)` 这种带括号的写法也能解析，括号里的内容直接忽略。

位置只能放顶层。写进函数体里报：

```
error[lowering]: `pub` is only allowed at the top level of a module
```

写进 `impl` 里报的是解析错误：

```
error[parsing]: expected `fn` in impl body, found `pub`
```

## 断言：assert

```aero
assert(1 + 1 == 2);        // 条件为真，无事发生
// assert(1 + 1 == 3);     // 失败：打印诊断信息并终止程序
```

`assert(条件)` 条件为假时打印诊断并让程序以非零退出码终止。`assert_eq(a, b)` 专门比相等：

```aero
assert_eq(add(2, 3), 5);   // add 的结果必须是 5
```

断言失败长这样（程序退出码非 0）：

```
[assert] assertion failed
```

这行诊断走的是 stdout。Linux 上断言失败直接 abort，stdout 来不及刷新，这行可能看不到，退出码照样非零。判断测试过没过看退出码，别只盯这一行。

## 测试框架：test_ 前缀

Aero 的测试约定：**函数名以 `test_` 开头**，就会被 `aero test` 收集并逐个运行。测试文件要放在包的 **`tests/` 目录**下（`src/main.aero` 里的 `test_` 函数不会被收集）。每个测试文件是独立编译的，用到什么函数就在文件里写清楚：

```aero
// tests/calc_test.aero
fn square(x: i64) -> i64 { return x * x; }
fn add(a: i64, b: i64) -> i64 { return a + b; }

fn test_square() {
    assert_eq(square(4), 16);
    assert_eq(square(-3), 9);
}

fn test_add() {
    assert_eq(add(1, 2), 3);
}
```

运行：

```bash
aero test
```

输出：

```
=== tests\calc_test.aero ===

2 tests: 2 passed, 0 failed
```

包模式下每个测试文件单独汇总，只打印文件头和统计。想看到每个测试函数逐条的 `PASS` 行，测单个文件：

```bash
aero test tests/calc_test.aero
```

```
PASS  test_square
PASS  test_add
2 tests: 2 passed, 0 failed
```

任何一个测试失败（断言失败），退出码非 0。CI 里靠这个判断构建是否通过。

## 装好的生态库

生态里有一批包。`aero install` 把包装进本地 registry，然后在 `Aero.toml` 里按版本声明：

```bash
aero install aero-json
```

```toml
[dependencies]
aero-json = "1.2.0"
```

装好之后函数直接用，不用 import。下面几个最常用。

### json

`parse_json` 解出来是一张扁平节点表，拿到的都是下标，找不到是 `-1`：

```aero
let doc = parse_json(read_file("data.json"));
if (json_ok(&doc)) {
    let root = json_root(&doc);
    let id = json_get(&doc, root, "id");
    print("%lld\n", json_as_int(&doc, id));   // 42
    let tags = json_get(&doc, root, "tags");
    print("%lld 个标签\n", json_len(&doc, tags));
    print("%s\n", json_as_str(&doc, json_child(&doc, tags, 0)));
}
```

### csv

引号、字段里的 `""` 转义、字段里的换行都认。以前是按逗号硬切，`"a,b"` 会被切成两个字段。

```aero
let d = parse_csv(read_file("data.csv"));
print("%lld 行\n", csv_rows(&d));
print("%lld 列\n", csv_cols(&d, 0));
print("%s\n", csv_cell(&d, 0, 1));
```

### toml

`[section]` 和值的类型都解释。坏行让 `toml_ok` 变成 false，已经解出来的条目照样留着：

```aero
let d = parse_toml(read_file("Cargo.toml"));
print("%s\n", toml_get(&d, "package", "name"));
print("%s\n", toml_get(&d, "package", "version"));
let ports = toml_get(&d, "server", "ports");
print("%lld 个端口\n", toml_array_len(ports));
```

### regex

POSIX 扩展正则，最多抓 10 组，第 0 组是整体：

```aero
let re = regex_compile("(\\d+)-(\\d+)");
let g = regex_find_groups(&re, "on 2024-12 ok");
print("%lld 组\n", regex_group_count(&g));                  // 3
print("%s\n", regex_group_text("on 2024-12 ok", &g, 1));     // 2024
regex_free(&re);
```

不支持 `(?:...)`、`*?`、`\1` 和前后瞻。**Windows 上跑不了**，那边的 CRT 没有 `regcomp`。

### http

```aero
let resp = http_get("https://api.example.com/v1/status");
if (http_ok(&resp)) {
    print("%s\n", http_body(&resp));
} else {
    print("request failed: %s\n", http_error(&resp));
}
```

`http_ok` 只表示请求跑完了，不表示状态码是 2xx。404 的 body 一样能取到。三个取值函数都收 `&HttpResponse`，同一个响应可以连着取几次。要有 libcurl，`Aero.toml` 里得写：

```toml
[link]
libs = ["curl"]
```

入口函数的速查表在[附录 A](../api/builtin-functions-reference.md)。签名细节看包自己的源码。

## 一个完整流程

```bash
aero new calculator
cd calculator
# 编辑 src/main.aero，测试写在 tests/ 目录
aero test        # 先跑测试
aero run         # 再运行
aero build       # 最后出 exe
```

写代码的顺序建议：函数 → 测试 → 运行 → 构建。

## 练习

1. `aero new` 建一个包，改 `main.aero` 实现一个 `is_leap_year(y) -> i64`（闰年判断），写两个 `test_` 函数测 2024（是）和 2023（不是），跑 `aero test`。
2. 建一个库包和一个主包，库提供 `fact`，主包调用并打印 `fact(6)`。
3. 在库包里放一行 `print(1);`，跑 `aero build`，读错误信息，理解"库包顶层不能有语句"。
4. 建一个包，`aero install aero-json` 之后在 `Aero.toml` 里声明依赖，解析一段自己写的 json，把某个整数字段打印出来。
