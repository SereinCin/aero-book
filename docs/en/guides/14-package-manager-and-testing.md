# 14 Package Manager and Testing

## What is a Package

From Chapter 1 until now, you've been writing **single-file programs**. Real projects need to split files, organize directories, and run tests. Aero's package system is what handles this.

A package is a directory with a fixed structure:

```
mytool/
├── Aero.toml        # Package descriptor file
└── src/
    └── main.aero    # Main program
```

## Creating a Package

```bash
aero new mytool
```

Automatically generated:

- `Aero.toml`: package name, version, edition;
- `src/main.aero`: a skeleton that prints `Hello, Aero!`.

Generated `Aero.toml`:

```toml
[package]
name = "mytool"
version = "0.1.0"
edition = "2024"
```

## Running and Building

Inside the package directory:

```bash
aero run          # Compile and run src/main.aero
aero build        # Compile into a standalone executable
```

`aero build` outputs to `target/aero/mytool.exe`. The build process is the same as a single file, just with the added concept of a package.

## Dependencies: Splitting Codebases

When a project grows, extract common code into a **library package** (function definitions only, no main), and reference it from the main package.

Suppose the `libs/mathlib` directory:

```toml
# libs/mathlib/Aero.toml
[package]
name = "mathlib"
version = "0.1.0"
```

```aero
// libs/mathlib/src/main.aero —— Library package, provides functions
fn square(x: i64) -> i64 {
    return x * x;
}
```

The main package declares the dependency in `Aero.toml`:

```toml
[package]
name = "mytool"
version = "0.1.0"

[dependencies]
mathlib = { path = "../libs/mathlib" }
```

The main program's `src/main.aero` directly calls the library's functions:

```aero
print(square(9));   // 81
```

During compilation, Aero **merges** the library code and the main program into a single source before compiling. Rules:

- Library packages provide functions, the main package calls them;
- Library packages **cannot have executable statements** at the top level (`print(...)` and similar statements will be rejected) — libraries only provide definitions;
- Function names must not conflict.

## pub: just a marker for now

`pub` goes in front of a top-level item:

```aero
pub fn square(x: i64) -> i64 {
    return x * x;
}
```

It does not change visibility yet. Aero has no access control, so a library package's functions are callable from the main package whether or not they carry `pub`. The parenthesized spellings `pub(crate)` and `pub(super)` parse too, and whatever is inside the parentheses is ignored.

Position is the only rule: top level. Inside a function body it reports:

```
error[lowering]: `pub` is only allowed at the top level of a module
```

Inside an `impl` it is a parse error:

```
error[parsing]: expected `fn` in impl body, found `pub`
```

## Assertions: assert

```aero
assert(1 + 1 == 2);        // Condition is true, nothing happens
// assert(1 + 1 == 3);     // Fails: prints diagnostic info and terminates the program
```

When `assert(condition)` evaluates to false, it prints a diagnostic and terminates the program with a non-zero exit code. `assert_eq(a, b)` specifically checks equality:

```aero
assert_eq(add(2, 3), 5);   // The result of add must be 5
```

A failed assertion looks like this (program exits with non-zero code):

```
[assert] assertion failed
```

That diagnostic goes through stdout. On Linux a failed assertion aborts before stdout is flushed, so the line may never show up — the exit code is still non-zero. Trust the exit code, not the line.

## Test Framework: test_ Prefix

Aero's testing convention: **functions whose names start with `test_`** are collected by `aero test` and run one by one. Test files must live in the package's **`tests/` directory** (`test_` functions in `src/main.aero` are not collected). Each test file is compiled independently, so define whatever it uses in the file itself:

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

Run:

```bash
aero test
```

Output:

```
=== tests\calc_test.aero ===

2 tests: 2 passed, 0 failed
```

In package mode, each test file is summarized separately — only the file header and the totals are printed. To see a per-test `PASS` line for every function, run a single file:

```bash
aero test tests/calc_test.aero
```

```
PASS  test_square
PASS  test_add
2 tests: 2 passed, 0 failed
```

If any test fails (assertion failure), the exit code is non-zero. CI pipelines rely on this to determine whether the build passes.

## The Ecosystem Packages

The ecosystem ships a set of packages. `aero install` puts one in the local registry, then you declare it by version in `Aero.toml`:

```bash
aero install aero-json
```

```toml
[dependencies]
aero-json = "1.2.0"
```

After that the functions are just there; there is no import. These are the ones you reach for first.

### json

`parse_json` returns a flat node table. What you get back are indices, and a missing member is `-1`:

```aero
let doc = parse_json(read_file("data.json"));
if (json_ok(&doc)) {
    let root = json_root(&doc);
    let id = json_get(&doc, root, "id");
    print("%lld\n", json_as_int(&doc, id));   // 42
    let tags = json_get(&doc, root, "tags");
    print("%lld tags\n", json_len(&doc, tags));
    print("%s\n", json_as_str(&doc, json_child(&doc, tags, 0)));
}
```

### csv

Quoted fields, `""` escapes inside them and newlines inside a field all work. It used to split on commas, so `"a,b"` came back as two fields.

```aero
let d = parse_csv(read_file("data.csv"));
print("%lld rows\n", csv_rows(&d));
print("%lld cols\n", csv_cols(&d, 0));
print("%s\n", csv_cell(&d, 0, 1));
```

### toml

`[section]` headers and value types are interpreted. A bad line flips `toml_ok` to false, while the entries already parsed stay:

```aero
let d = parse_toml(read_file("Cargo.toml"));
print("%s\n", toml_get(&d, "package", "name"));
print("%s\n", toml_get(&d, "package", "version"));
let ports = toml_get(&d, "server", "ports");
print("%lld ports\n", toml_array_len(ports));
```

### regex

POSIX extended regex, up to 10 groups, group 0 is the whole match:

```aero
let re = regex_compile("(\\d+)-(\\d+)");
let g = regex_find_groups(&re, "on 2024-12 ok");
print("%lld groups\n", regex_group_count(&g));                // 3
print("%s\n", regex_group_text("on 2024-12 ok", &g, 1));      // 2024
regex_free(&re);
```

No `(?:...)`, no `*?`, no `\1`, no lookaround. It **does not run on Windows** — the CRT there has no `regcomp`.

### http

```aero
let resp = http_get("https://api.example.com/v1/status");
if (http_ok(&resp)) {
    print("%s\n", http_body(&resp));
} else {
    print("request failed: %s\n", http_error(&resp));
}
```

`http_ok` only means the request finished, not that the status was 2xx. A 404 body comes back just the same. All three accessors take `&HttpResponse`, so one response can be read several times. It needs libcurl, so `Aero.toml` carries:

```toml
[link]
libs = ["curl"]
```

The quick reference for the entry points is in [Appendix A](../api/builtin-functions-reference.md). For exact signatures, read the package source.

## A Complete Workflow

```bash
aero new calculator
cd calculator
# Edit src/main.aero, put test_ tests in tests/
aero test        # Run tests first
aero run         # Then run
aero build       # Finally produce the exe
```

Suggested order for writing code: functions → tests → run → build.

## Exercises

1. Create a package with `aero new`, modify `main.aero` to implement `is_leap_year(y) -> i64` (leap year check), write two `test_` functions testing 2024 (yes) and 2023 (no), and run `aero test`.
2. Create a library package and a main package. The library provides `fact`, and the main package calls and prints `fact(6)`.
3. Put a `print(1);` statement in the library package, run `aero build`, read the error message, and understand that "library packages cannot have top-level statements."
4. Create a package, run `aero install aero-json`, declare the dependency in `Aero.toml`, parse a small JSON string of your own, and print one integer field.