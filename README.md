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
[deps]
json = { path = "../json" }
```

```denim
use json
use std.mem

// Owned tape + on-demand O(1) index (oom = "error" safe)
doc := json.parse(src)?
root := doc.root(src) or { return Err(json.Error.at(.UnexpectedEof, 0)) }
idx := root.index_unique()?
score := (root.pointer("/nested/score")? or { ... }).as_f64()?

// Self-contained owned Dom tree (insertion-ordered Map + list)
dom := json.parse_dom(src)?

// Zero-allocation tape under Alloc.none
with Alloc = mem.none {
    mut buf := [64]json.Node{}
    n := json.parse_into(src, mut buf)?
    v := json.tape_root(src, buf[0..n]) or { ... }
    name := (v.get("name") or { ... }).as_str_view()?
}

// Zero-allocation streaming cursor
with Alloc = mem.none {
    mut r := json.Reader.new(src)
    r.begin_object()?
    for {
        key := r.next_key()? or { break }
        if key.equals("id") { id = r.read_i64()? } else { r.skip_value()? }
    }
    r.finish()?
}
```

## Notes

See [gaps.md](./gaps.md) for current language, prover, codegen, and stdlib gaps noted while building this package.
