# json (0.1)

Strict RFC 8259 JSON parser package for [Denim](https://github.com/denimlang).

- **Importable anywhere:** zero capabilities (`allow` not needed), 32/64-bit portable, passes `[checks] oom = "error"`, and supports `with Alloc = mem.none`.
- **Four layers:**
  1. `validate` / `validate_with_depth` — zero-alloc iterative RFC 8259 + UTF-8 + surrogate validator.
  2. `Reader` — zero-alloc streaming pull cursor (`begin_object`, `next_key`, `begin_array`, `next_element`, `read_*`, `skip_value`, `finish`).
  3. `parse` / `parse_into` — compact 16-byte flat-tape parser with O(1) subtree skips, `Value` navigation (`.get`, `.at`, `.elements`, `.fields`), zero-alloc RFC 6901 JSON Pointer (`.pointer`), and on-demand O(1) `ObjectIndex` (`.index()`, `.index_unique()`).
  4. `parse_dom` / `val.to_dom()` — owned `Dom` tree backed by `[..]Dom` and insertion-ordered `Map[string, Dom]`.

## Usage

```toml
# package.toml
[package]
name = "example"
version = "0.1.0"

[deps]
json = { path = "../json" }
```

```rust
// src/main.den
use json

fn main() -> Result[void, json.Error] {
    src := `{"name":"denim","version":1,"tags":["fast","safe"]}`

    // Flat-tape parse + JSON Pointer lookup
    doc := json.parse(src)?
    if root := doc.root(src) {
        if v := root.get("name") {
            name := v.as_str()?
            print("name: {name}")
        }
        if v := root.pointer("/tags/0")? {
            tag := v.as_str()?
            print("tag: {tag}")
        }
    }

    // Self-contained owned DOM (insertion-ordered Map + list)
    dom := json.parse_dom(src)?
    print("fields: {dom.len()}")
    return
}
```

Output:

```text
name: denim
tag: fast
fields: 3
```

## Notes

See [gaps.md](./gaps.md) for current language, prover, codegen, and stdlib gaps noted while building this package.
