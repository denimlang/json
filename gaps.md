# Language, Prover, and Stdlib Gaps

Observed while building `pkgs/json` on Denim `0.2.4` (`denim report`: **1,488 / 1,511 checks proved**, only **17** unproved checks in library code + 6 test-helper panics, and **0** unproved checks in hot parsing/scanning/query loops).

---

## 1. Performance & Codegen Gaps

To push beyond scalar C speed (~1.2–1.5 GB/s) into simdjson/yyjson territory (3–6+ GB/s), the language needs:

- **Portable SIMD / SWAR unaligned loads + bit-scan intrinsics:**
  `scan_string` (`src/utf8.den`) and `skip_ws` (`src/utf8.den`) scan 1 byte per iteration via 256-byte LUTs. Multi-byte scanning requires either portable 16/32-byte vector ops (NEON / SSE2 / AVX2) or safe unaligned `u64` loads (`read_u64_le` on `[]u8`) plus `ctz`/`clz` intrinsics.
- **Uninitialized scratch buffers / prover-tracked initialized prefixes:**
  Every `[N]T{}` zero-initializes the entire array on stack entry. `open_idx: [1024]i32` (4 KiB) is always written at `open_idx[depth]` before being read, yet Denim forces a 4 KiB `memset` unless we manually split into a `[64]i32` fast path (`src/tape.den`). A `MaybeUninit`-style scratch buffer or prover-tracked initialized prefix `[N]T` (valid in `0..len`) would eliminate this overhead cleanly.
- **Inlining and cold-path hints (`@inline`, `@cold`):**
  We manually split `scan_string` into an 8-line ASCII fast path and `scan_string_slow` (`src/utf8.den`) so clang `-O2` inlines plain-ASCII scanning and eliminates the 24-byte `Result[StringScan, Error]` return aggregate via SROA. Explicit inline/cold annotations would keep hot code clean and predictable.
- **Compact `Result[T, E]` ABI layout:**
  `Result[StringScan, Error]` is 24+ bytes (two 16-byte payloads + tag), overflowing two-register return ABIs whenever a function stays out of line (same issue noted in `lang/tests/ports/jsmn/notes.md`). Smaller enum/result layouts (e.g., compact error tags or niche optimization) would reduce stack traffic on fallible scanners.
- **Guaranteed `memchr` / `memcmp` intrinsics:**
  `bytes_eq` and the unescaped-run scan in `unescape` (`src/utf8.den`) are manual byte loops relying on C compiler idiom recognition instead of guaranteed libc/SIMD `memcmp`/`memchr`.

---

## 2. Prover Gaps

17 checks remain at runtime across library code (all outside the hot parse/validate loops):

- **Slice-element struct copies drop field type rules (8 checks):**
  `Node.start` is declared `i32 >= 0` (`src/tape.den`), yet reading `n := self.nodes[self.idx]` and passing `int(n.start)` to `Error.at` drops `>= 0` in `Value.as_bool`, `as_i64`, `as_u64`, `as_f64`, `as_raw_str` (`src/tape.den:754–803`), `Value.build_index` (`src/index.den:52,58`), and `node_to_dom` (`src/dom.den:86`). The same drop required a redundant `ks >= 0` guard in `ObjectIter.next`.
- **`Map.len >= 0` is not known to the prover (2 checks):**
  Unlike `[..]T.len`, reading `self.entries.len` in `ObjectIndex.len` (`src/index.den:12`) and `fields.len` in `Dom.len` (`src/dom.den:177`) does not prove `result >= 0`, even though `Map.len` is documented as `int >= 0`.
- **Field-disjoint `mut` writes wipe unrelated struct invariants (4 checks, K2):**
  In `Reader.begin_object` and `Reader.begin_array` (`src/reader.den`), mutating `self.seen[word]` invalidates prover facts on `self.max_depth in 1..=1024`, re-checking the `max_depth` invariant on exit. Similarly, calling `self.skip_space()` (which only updates `self.pos`) wiped `self.stack.depth > 0` in `next_key`/`next_element` until `d` was bound before skipping whitespace.
- **Loop-coupled monotonic counter bounds (2 checks):**
  In `Error.line_col` (`src/error.den:49,52`), `line += 1` and `col += 1` execute at most `limit <= src.len` times, so `line <= i + 1` cannot overflow `int`, but the prover does not infer inductive counter bounds.
- **Loop-exit upper bound after multi-step jumps (1 check):**
  In `unescape` (`src/utf8.den:387`), `raw[run_start..i]` cannot prove `i <= raw.len` after earlier `i += 6` steps in the outer loop, despite `raw.len - i < 6` guards.
- **Bitwise & arithmetic bounds (worked around cleanly, but worth fixing in the prover):**
  - `d & 63` did not prove shift count `< 64` on `u64(1) << u64(d & 63)` (used `w64` + `d % 64`).
  - Bitwise OR (`0xC0 | (cp >> 6)`, `((u1 - 0xD800) << 10) | (u2 - 0xDC00)`) dropped upper bounds (rewrote with equivalent `+` and `* 1024`).
  - Bounded-digit accumulation (`acc * 10 + d` for `<= 15` digits in `parse_f64_valid`) cannot prove `< 10^15 < u64.MAX` (used `w64`).
  - Division-inverted overflow guard (`acc > (MAX_TAPE_INPUT - d) / 10` in `parse_pointer_index`) was not inverted (used literal `214_748_363`).
  - Callee slice-length postconditions are not back-propagated: `parse_hex4(src, pos + 2)?` implies `src.len - pos >= 6`, yet `pos += 6` needed an explicit caller-side `src.len - pos < 6` guard.

---

## 3. Language & Type-System Gaps

- **No `[]` index operator overloading on user types:**
  Callers write `root.field("regions").elem(0)` instead of `root["regions"][0]`. Adding user-defined index operators (or read-only index concepts) would make untyped JSON navigation dramatically terser.
- **No `Ptr[T]` / returning borrowed non-Copy values from `self`:**
  Owned `Dom` (`Map[string, Dom]` + `[..]Dom`) cannot expose zero-copy `dom.get("key") -> Option[Ptr[Dom]]` because `Ptr[T]` is not built yet and returning a borrowed non-Copy field from `self` is refused. That is why ergonomic zero-copy chaining (`field`/`elem`) lives on the flat-tape `Value` view (and why `Document` stays decoupled from `src`, requiring `doc.root(src)`).
- **No string literals or `?` inside `"{...}"` interpolation:**
  You cannot write `print("{root.field(\"service\")}")` or `print("{v.as_i64()?}")`, so queried fields must be bound to locals on the lines above.
- **No `Option` -> `Result` bridge on `?` (or `.ok_or(...)`):**
  Inside a `Result`-returning function, chaining `Option`-returning lookups (`root.get("a")?.at(0)?`) fails to compile, which pushed us to add null-propagating `.field()` / `.elem()` methods alongside `.get()` / `.at()`.
- **`Map` requires owned keys (no zero-copy / custom-hash lookup keys):**
  Insertion-ordered `Map[K, V]` landed and now powers `ObjectIndex` (`src/index.den`) and owned `Dom` (`src/dom.den`), both `oom = "error"` safe via `try_set`/`try_reserve`. However, `Map.try_set(own k, own v)` requires cloning each unescaped key into an owned `string`, because `Map` cannot store borrowed `[]u8` slices or take a custom hash/equality comparator over `{start, end}` tape offsets. Building a zero-copy O(1) index over a flat tape still requires either borrowed-view keys or custom hash/eq concepts.
- **User-defined structs cannot implement `for x in ...`:**
  The `start`/`next` iterable protocol only works for stdlib types (`std.utf8.Runes`, `string.lines`). Callers must iterate with the cursor form `mut it := val.elements(); for e := it.next() { ... }` instead of `for e in val.elements() { ... }`.
- **Generics cannot instantiate over `void` or view types:**
  A generic helper like `fn check[T](res: Result[T, Error])` rejects both `Result[void, Error]` and `Result[Option[Value], Error]`, forcing monomorphic duplicates (`src/tests.den`).
- **Purity checker marks stack-local `mut` scratch helpers impure:**
  `RawString.equals` has no capabilities, globals, or allocations, yet calling `encode_utf8_buf(cp, mut tmp, 0)` on a stack-local `[4]u8` marks it impure, preventing its use in `assert(...)` or ghost bindings.
- **Compiler bug — false-positive conversion hint (`src/number.den:178`):**
  `mut acc := w64(0)` (and `u64(0)`) emits `hint: w64(...) is not needed here; first use decides w64` with fix `mut acc := 0`, but applying the fix fails compilation on `acc = acc * 10 + w64(b - '0')` (`cannot mix int and w64 with +`) because `acc * 10` defaults `acc` to `int` first.
- **No `\xNN` escapes in string literals:**
  Byte char literals support `'\x7f'`, while double-quoted strings do not (`\b`, `\f`, `\x08`, `\x0c` cannot be written in string literals), forcing byte arrays for control-character tests.
- **Duplicate tape builder loop for `[..]Node` vs `[]Node`:**
  Because Denim has no trait/concept-polymorphic zero-overhead sink abstraction over owned `[..]Node` (fallible `try_push`) and borrowed `mut []Node` (fixed capacity), `parse_core` and `parse_into_core` (`src/tape.den`) duplicate the outer state machine. A zero-cost monomorphized `concept NodeSink` with `mut self` (plus guaranteed inlining) would unify them.

---

## 4. Standard Library Gaps

- **No `std.utf8.encode`:** `std.utf8` provides `decode` and `validate`, but no code-point-to-UTF-8 encoder (implemented locally as `encode_utf8_buf` in `src/utf8.den`).
- **No fast float parser in stdlib / `[]u8` overload:** `std.strings.parse_f64` requires `string` (via `.raw_str()`) and delegates to libc `strtod`. An Eisel-Lemire fast float parser operating on `[]u8` would significantly speed up float-heavy JSON workloads.
- **No `std.time` monotonic clock:** Required to write self-contained Denim microbenchmarks without an external timer harness.
