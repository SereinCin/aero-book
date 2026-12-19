# Appendix A: Builtin Function Reference

> Corresponds to Aero 1.2.7. Only implemented and verified interfaces are listed.

## Output

| Function | Description |
| --- | --- |
| `print(x)` | Print one value (integers print directly, no newline) |
| `print("fmt", a, b, ...)` | Formatted print: `%d` integer, `%s` string, `%c` char, `%f` float |

Prefer `%lld` for 64-bit integers. Since 1.2.6 `print` rewrites `%d/%i/%u/%x/%X/%o` to the 64-bit length modifier automatically, but writing it explicitly is clearer.

## Assertions and Tests

| Function | Description |
| --- | --- |
| `assert(cond)` | Abort with a diagnostic if the condition is false (nonzero exit code) |
| `assert_eq(a, b)` | Abort if the two values differ |

## Strings

| Function | Description |
| --- | --- |
| `len(s)` | Byte length of a string |
| `s1 + s2` | Concatenation (literal-literal is zero-cost; otherwise a runtime allocation, free with `str_free`) |
| `s1 == s2` / `!=` / `<` / `>` / `<=` / `>=` | Lexicographic comparison |
| `s[i]` | Numeric value of byte i (`i64`) |
| `int_to_str(n)` | Integer → string (**runtime allocation, free with `str_free`**) |
| `str_to_int(s)` | String → integer (0 if parsing fails) |
| `substr(s, start, end)` | Substring `[start, end)`; `end` is an index, not a length; bounds are clamped (**free with `str_free`**) |
| `str_contains(hay, needle)` | Whether hay contains needle (`bool`) |
| `str_find(hay, needle)` | First position of needle, -1 if absent |
| `str_cmp(a, b)` | C-style comparison: negative / 0 / positive |
| `str_free(s)` | Free a runtime-allocated string |
| `format(fmt, ...)` | printf-style formatting returning a new `str` (free with `str_free`) |

## UTF-8

| Function | Description |
| --- | --- |
| `utf8_len(s)` | Number of code points, not bytes |
| `utf8_at(s, i)` | The i-th code point; -1 if out of range |

## Numeric Conversion

| Function | Description |
| --- | --- |
| `int_to_f64(n)` | Integer → `f64` |

`as` is only for `expr as dyn Trait` boxing in Aero — **not** a general numeric cast. There is no `f64 -> i64` builtin.

## Tensor Operations

| Function | Description |
| --- | --- |
| `matmul(a, b)` | 2-D matrix multiplication (left columns = right rows, checked at compile time) |
| `tensor_add(a, b)` | Element-wise add, returns a new tensor |
| `tensor_sub(a, b)` | Element-wise subtract |
| `tensor_mul(a, b)` | Element-wise multiply |
| `tensor_div(a, b)` | Element-wise divide |
| `tensor_neg(a)` | Element-wise negation |
| `sum(t)` | Sum of all elements |
| `mean(t)` | Arithmetic mean (integer division for integer tensors) |
| `max(t)` | Largest element |
| `min(t)` | Smallest element |
| `blas_dot(x, y)` | Dot product |
| `blas_nrm2(x)` | `sqrt(sum(x*x))` |
| `blas_asum(x)` | `sum(abs(x))` |
| `blas_amax(x)` | **Index** (0-based) of the largest absolute element |
| `blas_scal(alpha, x)` | Returns a new `alpha*x` tensor; `x` is unchanged |
| `blas_axpy(alpha, x, y)` | Returns a new `alpha*x + y` tensor; inputs are unchanged |

Reductions return the tensor's element type: `tensor(2, 3)` is an integer tensor, so `sum/mean` are integers; only `tensor<f64>(2, 3)` yields floats.

## Files, Arguments, Environment, Time

| Function | Description |
| --- | --- |
| `read_file(path)` | Read an entire file into a string; empty string on failure |
| `write_file(path, contents)` | Write a file, returning bytes written, -1 on failure |
| `file_exists(path)` | Whether the file exists |
| `arg_count()` | Total number of arguments |
| `arg(i)` | The i-th argument; empty string if out of range |
| `get_env(name)` | Environment variable; empty string if unset |
| `set_env(name, value)` | Set an environment variable; returns success |
| `has_env(name)` | Whether the environment variable exists |
| `time()` | Unix seconds |
| `rand()` | Random integer |

Argument behavior depends on how the program runs:

- A standalone exe from `aero build`: `arg_count()` behaves like C `argc` and **includes the program path**; `arg(0)` is the exe path and `arg(1)` is the first real argument.
- `aero run file.aero` (JIT): no command-line arguments are passed, so `arg_count()` is 0.

## Hashing

| Function | Description |
| --- | --- |
| `str_hash(s)` | FNV-1a |
| `hash_i64(n)` | splitmix64 |

## Bare-metal and Concurrency Primitives

| Function | Description |
| --- | --- |
| `volatile_load_i32(p)` | Volatile read of `*i32` |
| `volatile_store_i32(p, v)` | Volatile write; statement only |
| `atomic_load_acquire_i32(p)` | Acquire load |
| `atomic_store_release_i32(p, v)` | Release store; statement only |
| `atomic_cmpxchg_i32(p, expected, desired)` | Compare-and-swap, returns the old value |
| `atomic_fence_acqrel()` | Memory fence; statement only |

Pointers come from only two sources: pointers returned by `extern "C"` declarations, or `*i32` parameters of `#[export]` functions. `&x` yields a reference, not a raw pointer, and cannot be fed to these functions directly.

## Inline Assembly

| Form | Description |
| --- | --- |
| `asm("nop", "")` | Assembly template + constraint string |
| `asm("", "~{memory}")` | Compiler barrier |

Note the call form `asm(...)`, not `asm!(...)`.

## Operator Quick Reference

| Category | Operators |
| --- | --- |
| Arithmetic | `+` `-` `*` `/` unary `-x` |
| Comparison | `<` `>` `<=` `>=` `==` `!=` |
| Logical | `&&` (and), `||` (or), both short-circuit |
| Bitwise | `&` `|` `^` `~` `<<` `>>` (`~` for integers only) |
| References | `&x` (immutable borrow), `&mut x` (mutable borrow), `*r` (deref) |
| Indexing | `a[i]` read/write; tuple indexes must be constants |

## Vec

| Function | Description |
| --- | --- |
| `Vec::new()` | Create an empty Vec (no element type parameter) |
| `Vec::with_cap(n)` | Create a Vec with capacity n |
| `v.push(x)` | Append an element |
| `v.pop()` | Remove and return the last element; 0 on empty |
| `v.len()` | Number of elements |
| `v.is_empty()` | Whether it is empty |
| `v.get(i)` | Read element i (0 if out of range) |
| `v.set(i, x)` | Write element i (ignored if out of range) |

## Collections

| Function | Description |
| --- | --- |
| `hash_map_new()` | Create a HashMap (no element type parameter) |
| `m.insert(k, v)` | Insert a key-value pair |
| `m.get(k, def)` | Value for k, or `def` if absent |
| `m.contains(k)` | Whether k exists |
| `m.remove(k)` | Remove a key-value pair |
| `m.len()` | Number of entries |
| `btree_map_new()` | Create a BTreeMap (ordered) |
| `bm.keys()` | Get the key list (a `Vec`) |
| `btree_set_new()` | Create a BTreeSet |
| `bs.contains(x)` | Whether the set contains x |
| `linked_list_new()` | Create a LinkedList (not `LinkedList::new()`) |
| `ll.push_front(x)` | Insert at the front |
| `ll.push_back(x)` | Insert at the back |
| `ll.front()` | Front element (`Option<T>`, `None` if empty) |
| `ll.back()` | Back element (`Option<T>`, `None` if empty) |

## Algorithms

| Function | Description |
| --- | --- |
| `sort(v)` | Sort a Vec in place (ascending) |
| `reverse(v)` | Reverse a Vec in place |
| `binary_search(v, x)` | Binary search, returns the index; -1 if absent |

## Ecosystem Packages

These are not built-ins. Run `aero install <package>` first, then declare the version under `[dependencies]` in `Aero.toml`. Chapter 14 has worked examples.

### aero-json

| Function | Description |
| --- | --- |
| `parse_json(s)` | Parse into a `JsonDoc`, a flat node table |
| `json_ok(&doc)` | Parse succeeded |
| `json_root(&doc)` | Root node index |
| `json_get(&doc, idx, key)` | Member index, `-1` when absent |
| `json_has(&doc, idx, key)` | Whether the key exists |
| `json_len(&doc, idx)` | Array length or member count |
| `json_child(&doc, idx, i)` | Index of the i-th child |
| `json_key(&doc, idx, i)` | Key of the i-th member |
| `json_kind(&doc, idx)` | `JSON_NULL` / `JSON_BOOL` / `JSON_INT` / `JSON_FLOAT` / `JSON_STRING` / `JSON_ARRAY` / `JSON_OBJECT` / `JSON_INVALID` |
| `json_is_null(&doc, idx)` | Whether the node is null |
| `json_as_int` / `json_as_float` / `json_as_str` / `json_as_bool` | Typed access, zero value on a kind mismatch |
| `json_raw(&doc, idx)` | Raw text of the node |
| `json_get_int(s, key)` / `json_get_str(s, key)` | Old API, top-level members only |

### aero-csv

| Function | Description |
| --- | --- |
| `parse_csv(s)` | Parse into a `CsvDoc` |
| `csv_ok(&d)` | Every quote closed, no bad line |
| `csv_rows(&d)` | Row count |
| `csv_cols(&d, row)` | Field count of that row, 0 when out of range |
| `csv_cell(&d, row, col)` | Field text, empty string when out of range |
| `csv_cell_count(&d)` | Total field count |
| `csv_record(&d, row)` | Raw text of the row, quotes kept |
| `csv_count_lines` / `csv_get_record` / `csv_count_fields` / `csv_get_field` | Old API, signatures unchanged |

### aero-toml

| Function | Description |
| --- | --- |
| `parse_toml(s)` | Parse into a `TomlDoc`; each entry is `(section, key, value, kind)` |
| `toml_ok(&d)` | No bad line |
| `toml_len(&d)` | Entry count |
| `toml_section(&d, i)` / `toml_key(&d, i)` / `toml_value(&d, i)` | Read by entry index |
| `toml_kind(&d, i)` | `TOML_STRING` / `TOML_INT` / `TOML_FLOAT` / `TOML_BOOL` / `TOML_ARRAY` / `TOML_UNKNOWN` |
| `toml_get(&d, section, key)` | String value, empty when absent |
| `toml_get_int` / `toml_get_float` / `toml_get_bool` | Typed values, zero when absent |
| `toml_has(&d, section, key)` | Whether the key exists |
| `toml_get_any(&d, key)` | Ignore sections, first match wins |
| `toml_array_len(s)` / `toml_array_at(s, i)` / `toml_array_str(s, i)` | Array values |
| `toml_value_kind(raw)` / `toml_value_str(raw)` | Classify and read a single raw value |

### aero-regex

| Function | Description |
| --- | --- |
| `regex_compile(p)` / `regex_compile_icase(p)` / `regex_compile_flags(p, cflags)` | Compile; on failure it prints `regex compile error: ...` and `Regex.valid` is false |
| `regex_is_match(&re, text)` | Whether it matches |
| `regex_find(&re, text)` | First match |
| `regex_find_groups(&re, text)` | Match with groups, up to 10 |
| `regex_group_count(&g)` | Upper bound for valid indices |
| `regex_group_start(&g, i)` / `regex_group_end(&g, i)` | Group bounds, `-1` when the group did not participate |
| `regex_group_text(text, &g, i)` | Group text |
| `regex_group(text, m)` | Whole-match text |
| `regex_free(&re)` | Release |

Not available on Windows; the CRT there has no `regcomp`.

### aero-http

| Function | Description |
| --- | --- |
| `http_get(url)` / `http_post(url, body)` | Send a request, returns an `HttpResponse` |
| `http_ok(&resp)` | The request finished, not that the status is 2xx |
| `http_body(&resp)` | Response body |
| `http_error(&resp)` | Error text, empty on success |

Needs libcurl: `[link] libs = ["curl"]` in `Aero.toml`.
