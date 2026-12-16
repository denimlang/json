# json (0.1)

Strict RFC 8259 JSON parser package for [Denim](https://github.com/denimlang).

- **Importable anywhere:** zero capabilities (`allow` not needed), 32/64-bit portable, passes `[checks] oom = "error"`, and supports `with Alloc = mem.none`.
- **Four layers:**
  1. `validate` / `validate_with_depth` — zero-alloc iterative RFC 8259 + UTF-8 + surrogate validator.
  2. `Reader` — zero-alloc streaming pull cursor (`begin_object`, `next_key`, `begin_array`, `next_element`, `read_*`, `skip_value`, `finish`).
  3. `parse` / `parse_into` — compact 16-byte flat-tape parser with O(1) subtree skips, `Value` navigation (`.field`, `.elem`, `.get`, `.at`, `.elements`, `.fields`), zero-alloc RFC 6901 JSON Pointer (`.pointer`), and on-demand O(1) `ObjectIndex` (`.index()`, `.index_unique()`).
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
    src := `{
        "service": "edge-gateway",
        "port": 8080,
        "regions": ["us-west", "eu-central"]
    }`

    doc := json.parse(src)?
    root := doc.root(src)
    svc := root.field("service")
    port := root.field("port").as_i64()?
    primary := root.field("regions").elem(0)
    print("{svc} listening on :{port} ({primary})")
    return
}
```

Output:

```text
edge-gateway listening on :8080 (us-west)
```

## Notes

See [gaps.md](./gaps.md) for current language, prover, codegen, and stdlib gaps noted while building this package.
