# 附录 B：常见错误与解决

这里收集初学者最常撞上的错误，每条给：错误长什么样、为什么会发生、怎么改。

Aero 的错误格式统一是：

```
error[阶段]: 具体消息
   --> 文件:行:列
```

阶段名有 `parsing`（语法）、`lowering`（名称解析、返回路径）、`type checking`（类型）、`borrow checking`（借用）、`codegen`（代码生成）。

## 中文行列怎么读

报错里的列按**字符**算。一行里有中文时，报的是第几个字符，不是第几个字节。终端里画出来的 caret 也跟着字符走，压在出错的那个符号上。

编辑器里是另一套。LSP 诊断按 UTF-16 码元报位置，这是协议规定的。中文一个字一个码元，emoji 占两个。

## 漏分号

```
error[parsing]: expected `;`, found ...
   --> file.aero:1:9
```

**原因**：语句结尾没写 `;`。**解决**：去上一行结尾补分号。Aero 的语句（`let`、赋值、`print`、`return`）都需要分号。

## 类型不匹配（隐式窄化）

```
error[type checking]: type mismatch: assignment expected `i32`, got `i64`
```

**原因**：把 `i64` 的值塞给 `i32` 的变量。Aero 拒绝隐式窄化。**解决**：要么两边都用 `i64`，要么声明时用 `i64`。整数字面量可以适配任意整数类型，但变量不行：

```aero
let x = 10000000000;      // i64
// let y: i32 = x;        // 错误
let y: i32 = 5;           // 字面量可以
```

## 未定义变量 / 未定义函数

```
error[lowering]: undefined variable `x`
error[lowering]: undefined function `foo`
```

**原因**：名字拼错了，或者变量在块外使用（作用域问题）。**解决**：检查拼写；确认变量声明在使用它的块里（或更外层）。

## 变量重复声明

```
error[lowering]: variable `x` is already declared in this scope
```

**原因**：同一个作用域里 `let` 了两次同名变量。**解决**：换个名字，或把声明放外层。注意 Aero 不允许遮蔽（shadowing）。

## 借用冲突

```
error[borrow checking]: cannot mutably borrow: the variable is already borrowed (mutable borrows must be exclusive)
error[borrow checking]: cannot immutably borrow: the variable is already mutably borrowed
error[borrow checking]: variable cannot be assigned while borrowed (end the borrow first)
```

**原因**：违反了第 9 章的借用规则——可变借用不排他、借用期间写源变量。**解决**：让冲突的借用提前结束（利用 NLL：最后使用后借用自动结束），或调整代码顺序。

## if / while 条件不是布尔

```
error[type checking]: if condition requires a boolean type, got `i64`
```

**原因**：写了 `if (x)`，Aero 不允许整数当条件。**解决**：写 `if (x != 0)`。

## 函数定义嵌套

```
error[lowering]: function definitions cannot be nested inside function bodies
```

**原因**：在函数体里写了 `fn`。**解决**：函数都放顶层。

## 非 void 函数有路径没返回

```
error[lowering]: function `bad` has return type `I64` but a path through its body reaches the end without returning a value; every branch must return or end with an expression
```

**原因**：只在一个分支里 `return`，其他路径走到函数末尾。**解决**：每条路径都返回，或者用花括号块尾表达式当返回值。

## 闭包捕获外部变量

```
error[lowering]: closures cannot capture outer-scope variables (not yet supported); `y` is bound in the enclosing scope
```

**原因**：闭包里直接用了外层变量。**解决**：把需要的值作为参数传进闭包。

## for 的迭代对象不支持

```
error[type checking]: type `str` has no method `into_iter` (iteration requires a type implementing `IntoIterator`)
```

**原因**：`for` 只认实现了 `IntoIterator` 的类型，`Vec` 就是一个，`str` 不是。**解决**：换成 `Vec`，或者用 while 加下标。自己写的类型要补 `impl IntoIterator` 和 `impl Iterator`。

## union 字面量写了多个字段

```
error[type checking]: union `V` literal must set exactly one field, but 2 were given
```

**原因**：union 的字段共用一块内存，一次只能写一个。**解决**：只写一个字段，或者换成 struct。

## union 没有这个字段

```
error[type checking]: union `V` has no field `nope`
```

**原因**：字段名拼错，或者这个字段不在这个 union 里。**解决**：对着定义改名字。

## pub 位置不对

```
error[lowering]: `pub` is only allowed at the top level of a module
error[parsing]: expected `fn` in impl body, found `pub`
```

**原因**：`pub` 只能写在顶层条目前面，函数体和 `impl` 里都不行。**解决**：挪到顶层，或者干脆去掉，现在它不影响可见性。

## elif 前面没有 if

```
error[parsing]: `elif` must follow an `if` block (write `if cond { } elif cond { }`)
```

**原因**：`elif` 只能出现在 if 链里。**解决**：前面补一个 `if`，或者把这个分支改成独立的 `if`。

## const fn 没在编译期算

这不是错误。参数不是常量、或者函数体里有算不了的构造时，`const fn` 就当普通函数用，运行时算。结果一样，别指望它一定在编译期展开。

## 元组索引问题

```
error[type checking]: tuple index must be an integer constant within range
error[parsing]: expected identifier, found integer
```

**原因**：元组索引用了变量、超出范围，或者写成了 `t.0`。**解决**：元组索引必须写死常量，且只能用 `t[0]`（没有 `t.0`）。要动态索引，用数组。

## 字符串忘了释放

不是编译错误，是运行时内存慢慢涨。**症状**：程序跑得越久内存越高。

**原因**：`int_to_str`、`substr`、运行时拼接的结果没 `str_free`。**解决**：用完释放（见第 8 章"谁负责释放"）。

## Arena 越界

```
arena overflow: alloc() needs 2 slot(s) = 16 bytes, capacity is 8 bytes
```

**症状**：程序运行时打印上面这行信息并终止，退出码是 3。

**原因**：`alloc` 要的内存超出 `arena(N)` 的容量。**解决**：把 `N` 调大，或检查分配逻辑。

## 库包顶层有语句

```
error: library mathlib may only contain declarations; non-declaration statement at line 1
```

**原因**：依赖库的 `main.aero` 里写了 `print(...)` 这类可执行语句。**解决**：库包只放函数定义。

## extern 函数类型不允许

```
error[lowering]: extern "C" parameter `x` type `bool` is not C ABI compatible (only i32/i64/f32/f64/*T/str)
```

**原因**：`bool`（或数组、元组）不能穿过 C ABI。**解决**：参数用 `i32`/`i64`/`f32`/`f64`/`str`/`*T`，返回用 `i32`/`i64`/`f32`/`f64`/`*T`/void。

## matmul 维度不匹配

```
error[type checking]: matmul dimension mismatch: 2x3 and 2x3 cannot be multiplied (left columns must equal right rows)
```

**原因**：左矩阵列数 ≠ 右矩阵行数。**解决**：检查两个矩阵的形状（`tensor(行, 列)`）。

## 泛型参数名冲突

```
error[lowering]: generic type parameter `i64` collides with a builtin type name
```

**原因**：用 `i64`/`i32`/`bool`/`str` 当泛型参数名。**解决**：换 `T`、`U` 这类名字。

## 原生数组越界

编译期不一定能查到（字面量长度的常量情况会查），运行时越界是未定义行为。**解决**：自己保证下标在 `[0, len)` 内。

> **Vec 动态数组**：`get(i)` 越界返回 0，`set(i, v)` 越界忽略写入，不会崩溃或损坏内存。

## 除零

Aero 在运行时检查除数，除数为 0 时打印 `aero: division by zero (line N)` 并以退出码 3 终止。写逻辑时自己确保除数不为 0。

## 编辑器里不画红线

VS Code 装了 Aero 扩展（`aero-lang`），但代码写错时编辑器没提示。

**原因**：语法高亮开箱就有，编译错误要靠扩展连上编译器的语言服务。**解决**：把扩展更新到最新版，并在设置里把 `aero.lsp.executablePath` 指向 `aero.exe` 的完整路径。旧版扩展对诊断消息格式的处理不稳定，即使路径配对也可能把诊断整个丢掉。新版按 UTF-16 列报位置，中文行也能对准。

## 记不住怎么办

- 看错误第一行：`error[阶段]`。
- 阶段名告诉你去哪找：`parsing` 看语法、`lowering` 看名字和返回路径、`type checking` 看类型、`borrow checking` 看借用、`codegen` 少见。
- 消息是英文的，但格式固定。翻到本章对应条目对照。
