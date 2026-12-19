# 附录 A：内建函数速查

> 对应 Aero 1.2.7。只列已实装、验证过的接口。

## 输出

| 函数 | 说明 |
| --- | --- |
| `print(x)` | 打印一个值（整数直接打印，不带换行） |
| `print("格式串", a, b, ...)` | 按格式串打印：`%d` 整数、`%s` 字符串、`%c` 字符、`%f` 浮点 |

打印 64 位整数建议写 `%lld`。1.2.6 起 `print` 会自动把 `%d/%i/%u/%x/%X/%o` 重写成 64 位长度修饰符，但显式写更清楚。

## 断言与测试

| 函数 | 说明 |
| --- | --- |
| `assert(cond)` | 条件为假则打印诊断并终止程序（非零退出码） |
| `assert_eq(a, b)` | 两个值不等则失败终止 |

## 字符串

| 函数 | 说明 |
| --- | --- |
| `len(s)` | 字符串长度（字节数） |
| `s1 + s2` | 拼接（字面量拼接零开销；含变量时为运行时分配，结果需 `str_free`） |
| `s1 == s2` / `!=` / `<` / `>` / `<=` / `>=` | 字典序比较 |
| `s[i]` | 第 i 个字节的数值（`i64`） |
| `int_to_str(n)` | 整数 → 字符串（**运行时分配，需 `str_free`**） |
| `str_to_int(s)` | 字符串 → 整数（解析失败返回 0） |
| `substr(s, start, end)` | 取 `[start, end)` 子串，`end` 是下标不是长度，边界自动截断（**需 `str_free`**） |
| `str_contains(hay, needle)` | hay 中是否包含 needle（`bool`） |
| `str_find(hay, needle)` | needle 首次出现的位置，找不到返回 -1 |
| `str_cmp(a, b)` | C 风格比较，返回负数 / 0 / 正数 |
| `str_free(s)` | 释放运行时分配的字符串 |
| `format(fmt, ...)` | printf 风格格式化，返回新分配的 `str`（需 `str_free`） |

## UTF-8

| 函数 | 说明 |
| --- | --- |
| `utf8_len(s)` | 码位数量，不是字节数 |
| `utf8_at(s, i)` | 第 i 个码位；越界返回 -1 |

## 数值转换

| 函数 | 说明 |
| --- | --- |
| `int_to_f64(n)` | 整数 → `f64` |

`as` 在 Aero 里只用于 `expr as dyn Trait` 装箱，**不是**通用数值转换。`f64 -> i64` 目前没有内置函数。

## 张量运算

| 函数 | 说明 |
| --- | --- |
| `matmul(a, b)` | 二维张量矩阵乘法（左列 = 右行，编译期检查） |
| `tensor_add(a, b)` | 逐元素加，返回新张量 |
| `tensor_sub(a, b)` | 逐元素减 |
| `tensor_mul(a, b)` | 逐元素乘 |
| `tensor_div(a, b)` | 逐元素除 |
| `tensor_neg(a)` | 逐元素取负 |
| `sum(t)` | 所有元素之和 |
| `mean(t)` | 算术平均（整数张量走整数除法） |
| `max(t)` | 最大元素 |
| `min(t)` | 最小元素 |
| `blas_dot(x, y)` | 点积 |
| `blas_nrm2(x)` | `sqrt(sum(x*x))` |
| `blas_asum(x)` | `sum(abs(x))` |
| `blas_amax(x)` | 绝对值最大元素的**下标**（0 基） |
| `blas_scal(alpha, x)` | 返回 `alpha*x` 的新张量，不改 `x` |
| `blas_axpy(alpha, x, y)` | 返回 `alpha*x + y` 的新张量，不改入参 |

归约返回张量的元素类型：`tensor(2, 3)` 是整数张量，`sum/mean` 都是整数；`tensor<f64>(2, 3)` 才是浮点。

## 文件、参数、环境、时间

| 函数 | 说明 |
| --- | --- |
| `read_file(path)` | 读整个文件为字符串，失败返回空串 |
| `write_file(path, contents)` | 写文件，返回字节数，失败返回 -1 |
| `file_exists(path)` | 文件是否存在 |
| `arg_count()` | 参数总个数 |
| `arg(i)` | 第 i 个参数，越界返回空串 |
| `get_env(name)` | 环境变量，未设置返回空串 |
| `set_env(name, value)` | 设置环境变量，返回是否成功 |
| `has_env(name)` | 环境变量是否存在 |
| `time()` | Unix 秒 |
| `rand()` | 随机整数 |

参数规则分两种运行方式：

- `aero build` 出来的独立 exe：`arg_count()` 等价于 C 的 `argc`，**包含程序自身路径**，`arg(0)` 是 exe 路径，`arg(1)` 是第一个真实参数。
- `aero run file.aero`（JIT）：不传命令行参数，`arg_count()` 为 0。

## 哈希

| 函数 | 说明 |
| --- | --- |
| `str_hash(s)` | FNV-1a |
| `hash_i64(n)` | splitmix64 |

## 裸机与并发原语

| 函数 | 说明 |
| --- | --- |
| `volatile_load_i32(p)` | 易失读 `*i32` |
| `volatile_store_i32(p, v)` | 易失写，只能作为语句 |
| `atomic_load_acquire_i32(p)` | acquire 读 |
| `atomic_store_release_i32(p, v)` | release 写，只能作为语句 |
| `atomic_cmpxchg_i32(p, expected, desired)` | 比较交换，返回旧值 |
| `atomic_fence_acqrel()` | 内存屏障，只能作为语句 |

指针来源只有两种：`extern "C"` 声明返回的指针，或者 `#[export]` 函数的 `*i32` 参数。`&x` 得到的是引用，不能直接喂给这些函数。

## 内联汇编

| 写法 | 说明 |
| --- | --- |
| `asm("nop", "")` | 汇编模板 + 约束字符串 |
| `asm("", "~{memory}")` | 编译屏障 |

注意是 `asm(...)` 调用形式，不是 `asm!(...)`。

## 运算符速查

| 类别 | 运算符 |
| --- | --- |
| 算术 | `+` `-` `*` `/` 一元负号 `-x` |
| 比较 | `<` `>` `<=` `>=` `==` `!=` |
| 逻辑 | `&&`（与）`||`（或），均短路 |
| 按位 | `&` `|` `^` `~` `<<` `>>`（`~` 仅用于整数） |
| 引用 | `&x`（不可变借用）`&mut x`（可变借用）`*r`（解引用） |
| 索引 | `a[i]` 读写；元组索引必须是常量 |

## Vec 动态数组

| 函数 | 说明 |
| --- | --- |
| `Vec::new()` | 创建空 Vec（不写元素类型参数） |
| `Vec::with_cap(n)` | 创建预分配容量为 n 的 Vec |
| `v.push(x)` | 末尾追加元素 |
| `v.pop()` | 弹出末尾元素，空 Vec 返回 0 |
| `v.len()` | 返回元素个数 |
| `v.is_empty()` | 是否为空 |
| `v.get(i)` | 读第 i 个元素（越界返回 0） |
| `v.set(i, x)` | 写第 i 个元素（越界忽略写入） |

## 集合类型

| 函数 | 说明 |
| --- | --- |
| `hash_map_new()` | 创建 HashMap（不写元素类型参数） |
| `m.insert(k, v)` | 插入键值对 |
| `m.get(k, def)` | 取键对应的值，不存在返回 `def` |
| `m.contains(k)` | 是否包含键 |
| `m.remove(k)` | 移除键值对 |
| `m.len()` | 返回条目数 |
| `btree_map_new()` | 创建 BTreeMap（有序） |
| `bm.keys()` | 获取键列表（`Vec`） |
| `btree_set_new()` | 创建 BTreeSet |
| `bs.contains(x)` | 是否包含元素 |
| `linked_list_new()` | 创建 LinkedList（不是 `LinkedList::new()`） |
| `ll.push_front(x)` | 头部插入 |
| `ll.push_back(x)` | 尾部插入 |
| `ll.front()` | 返回头部元素（`Option<T>`，空返回 `None`） |
| `ll.back()` | 返回尾部元素（`Option<T>`，空返回 `None`） |

## 算法

| 函数 | 说明 |
| --- | --- |
| `sort(v)` | 对 Vec 原地排序（升序） |
| `reverse(v)` | 对 Vec 原地反转 |
| `binary_search(v, x)` | 二分查找，返回索引；未找到返回 -1 |

## 生态库（core 包）

这些不是内建函数。要先 `aero install <包名>`，再在 `Aero.toml` 的 `[dependencies]` 里写上版本。用法和第 14 章的例子配套看。

### aero-json

| 函数 | 说明 |
| --- | --- |
| `parse_json(s)` | 解析成 `JsonDoc`，内部是扁平节点表 |
| `json_ok(&doc)` | 解析成功 |
| `json_root(&doc)` | 根节点下标 |
| `json_get(&doc, idx, key)` | 对象成员下标，没有是 `-1` |
| `json_has(&doc, idx, key)` | 有没有这个键 |
| `json_len(&doc, idx)` | 数组元素个数或对象成员个数 |
| `json_child(&doc, idx, i)` | 第 i 个子节点下标 |
| `json_key(&doc, idx, i)` | 第 i 个成员的键 |
| `json_kind(&doc, idx)` | `JSON_NULL` / `JSON_BOOL` / `JSON_INT` / `JSON_FLOAT` / `JSON_STRING` / `JSON_ARRAY` / `JSON_OBJECT` / `JSON_INVALID` |
| `json_is_null(&doc, idx)` | 是不是 null |
| `json_as_int` / `json_as_float` / `json_as_str` / `json_as_bool` | 按类型取值，类型不对返回该类型的零值 |
| `json_raw(&doc, idx)` | 这个节点的原文 |
| `json_get_int(s, key)` / `json_get_str(s, key)` | 旧接口，只认顶层成员 |

### aero-csv

| 函数 | 说明 |
| --- | --- |
| `parse_csv(s)` | 解析成 `CsvDoc` |
| `csv_ok(&d)` | 引号都闭合、没有坏行 |
| `csv_rows(&d)` | 行数 |
| `csv_cols(&d, row)` | 这一行的字段数，越界返回 0 |
| `csv_cell(&d, row, col)` | 取字段，越界返回空串 |
| `csv_cell_count(&d)` | 字段总数 |
| `csv_record(&d, row)` | 这一行的原文，引号原样保留 |
| `csv_count_lines` / `csv_get_record` / `csv_count_fields` / `csv_get_field` | 旧接口，签名没变 |

### aero-toml

| 函数 | 说明 |
| --- | --- |
| `parse_toml(s)` | 解析成 `TomlDoc`，每条是 `(section, key, value, kind)` |
| `toml_ok(&d)` | 没有坏行 |
| `toml_len(&d)` | 条目数 |
| `toml_section(&d, i)` / `toml_key(&d, i)` / `toml_value(&d, i)` | 按条目下标取 |
| `toml_kind(&d, i)` | `TOML_STRING` / `TOML_INT` / `TOML_FLOAT` / `TOML_BOOL` / `TOML_ARRAY` / `TOML_UNKNOWN` |
| `toml_get(&d, section, key)` | 取字符串值，缺的返回空串 |
| `toml_get_int` / `toml_get_float` / `toml_get_bool` | 带类型取值，缺的返回零值 |
| `toml_has(&d, section, key)` | 有没有这个键 |
| `toml_get_any(&d, key)` | 不看分段，按 key 找第一条 |
| `toml_array_len(s)` / `toml_array_at(s, i)` / `toml_array_str(s, i)` | 数组值 |
| `toml_value_kind(raw)` / `toml_value_str(raw)` | 单独判一个值的类型和内容 |

### aero-regex

| 函数 | 说明 |
| --- | --- |
| `regex_compile(p)` / `regex_compile_icase(p)` / `regex_compile_flags(p, cflags)` | 编译，失败时打印 `regex compile error: ...`，`Regex.valid` 是 false |
| `regex_is_match(&re, text)` | 是否匹配 |
| `regex_find(&re, text)` | 第一个匹配 |
| `regex_find_groups(&re, text)` | 带分组，最多 10 组 |
| `regex_group_count(&g)` | 有效下标的上界 |
| `regex_group_start(&g, i)` / `regex_group_end(&g, i)` | 分组的起止，没参与匹配是 `-1` |
| `regex_group_text(text, &g, i)` | 分组文本 |
| `regex_group(text, m)` | 整体匹配文本 |
| `regex_free(&re)` | 释放 |

Windows 上不可用，那边的 CRT 没有 `regcomp`。

### aero-http

| 函数 | 说明 |
| --- | --- |
| `http_get(url)` / `http_post(url, body)` | 发请求，回 `HttpResponse` |
| `http_ok(&resp)` | 请求跑完了，不代表状态码是 2xx |
| `http_body(&resp)` | 响应体 |
| `http_error(&resp)` | 出错描述，成功是空串 |

要 libcurl，`Aero.toml` 里写 `[link] libs = ["curl"]`。
