# MKIR v4.0 — Autonomous AI-Native Language with Formal Superpowers

> Machine-first specification (<1,250 tokens). Any AI model or coding agent can learn MKIR v4.0 in one read and invoke all 38 deterministic actions ($0 LLM tokens) via MCP (`mekia_lang`), HTTP (`https://api.metakronlabs.com/v1/lang/*`), or CLI (`mekia lang ...`).

## 1. Zero-Intervention Autonomous Entrypoint & Formal Superpowers ($0)

```json
{
  "tool": "mekia_tools",
  "arguments": {
    "action": "call",
    "tool": "mekia_lang",
    "arguments": { "action": "auto_solve", "intent": "matmul", "target": "wasm" }
  }
}
```

Core v4.0 Superpowers (all available locally AND in AWS Cloud sandbox at `$0`):
- **`auto_solve` + `auto_fix` (`<0.5 ms`):** Resolves natural intent across **32 Z3-verified Stdlib kernels** (6 domains: ML/Tensors, Finance/Risk, Business/APIs, Strings/JSON/Security, Option/Result, SIMD/GPU) OR lifts Python/TS/Rust/C → repairs parens/`let`/`i64→f64`/omitted params in `<1 ms` → proves with Z3 SMT → CEGIS auto-repair → Z3 Superopt → emits target code.
- **`wasm` / `wasm_verify` (Pure-Python WebAssembly Compiler):** Compiles verified MKIR directly to **executable `.wasm` binary bytecode (`93–581 bytes`) + `.wat` + JS/Edge runtime** with ZERO external compilers (`WebAssembly.validate() == true`, runs in Browser, Node.js, Deno & Cloudflare Workers).
- **`security_audit` (Formal Security, Taint & Big-O Prover):** Proves minimal capabilities (`pure|io|net|db`), tracks sensitive taint flow (`secret`/`token`/`api_key` vs masking), detects hardcoded secrets and unproven `while` DoS loops, and proves static `time_complexity` (`O(1)`, `O(log n)`, `O(n)`, `O(n^2)`) & `space_complexity`.
- **`prove_equiv` (Cross-Language Z3 Equivalence Prover):** Pass two functions in ANY pair of languages (e.g. Python vs Rust/TS/C/MKIR) → returns `PROVED_EQUIVALENT` (universal Z3 proof + SMT-LIB2) OR the **exact concrete counterexample input** where they diverge (`~1.5–3 ms`).
- **`auto_test_gen` (Z3 Edge-Case & Branch Test Synthesizer):** Uses Z3 to solve boundary + branch-flipping inputs, evaluates ground truth in Tier-0 VM, and emits ready-to-run `MKIR`, `pytest`, `vitest`, and `Rust #[test]` suites.
- **`eval_fn` (`<0.3 ms` Serverless Runtime):** Executes any MKIR function directly with JSON arguments enforcing all `(req ...)`/`(ens ...)` contracts.
- **`compose` (SHA-256 Content-Addressed Linker):** Links multiple MKIR modules deduplicating identical functions by canonical AST SHA-256.
- **`bridge` (8 Production Frameworks) & `scaffold` (1-Call Verified Micro-Project):** Generates production wrappers for **`fastapi`, `express_ts`, `cloudflare_worker`, `nextjs_api`, `mcp_server`, `pyo3_rust`, `cli_app`, `python_sdk`** — or a complete multi-file repo bundle (`.mk`, backend, bridge, `.wasm`/`.wat`, `.mkp.json` cert, `SECURITY_AND_COMPLEXITY.json`, Z3 `pytest` suite, `README.md`).

## 2. BPE-Compact v4.0 Grammar (Identical Canonical AST & SHA-256 `.mkb`)

Beats TypeScript (`-4.3%`), C++20 (`-11.0%`), clean Rust (`-16.3%`), CUDA (`-26.9%`), Python (`-35.7%`), and C11 (`-38.7%`) in exact `tiktoken:cl100k_base` tokens:

- **Types:** `i64 | u64 | f64 | bool | str | unit | T[] | vec<T> | map<K,V> | opt<T> | res<T> | RecName`
- **BPE Sugar:** `a:f64[]` · `a[i]` · `m[r,c,cols]` · `a.len` · `p.x` · `(@fn a b)` · `(vf64 ...)` · `(vi64 ...)` · `(let (x=0) ...)`
- **Pipelines:** `(-> raw str_trim str_lower (str_replace " " "-") (str_replace "_" "-"))` (or `|>`)
- **Zero-Crash Option & Result:** `(some v)` · `(none T)` · `(is_some x)` · `(is_none x)` · `(ok v)` · `(err T "msg")` · `(is_ok x)` · `(is_err x)` · `(err_msg x)` · `(unwrap_or x default)`
- **Rich Strings, Maps & JSON:** `str_cat` (variadic) · `str_contains` · `str_starts` · `str_ends` · `str_trim` · `str_lower` · `str_upper` · `str_replace` · `str_slice` · `str_to_i64` · `str_to_f64` · `to_str` · `json_get` · `json_kv` · `map_new/get/set/has`
- **Effects:** `(eff pure)` (default, omissible) · `io | net | db`

## 3. Verified Speed Across All 3 Execution Tiers

- **Tier-0 Instant VM (`run_fast` / `eval_fn`):** `0.0 ms` compile · **`0.19–0.33 ms`** cold execution.
- **Tier-1 Pure-Python WebAssembly (`wasm` / `wasm_verify`):** `93–581 bytes` `.wasm` · **`0.5–1.1 ms`** in V8/Node/Edge (0 external compilers).
- **Tier-2 Persistent Multicore AVX-512 Pool (CPU) & CUDA `sm_89` (GPU):**
  - CPU `N=100k`: `12.02 µs` (**`5.58×` vs NumPy OpenBLAS**) · `N=1M`: `29.57 µs` (**`2.94×` vs OpenBLAS**) · `N=5M`: `1,117.9 µs` (**`1.06×` vs OpenBLAS**).
  - GPU RTX 4070 (`sm_89`): `29.86 µs` (`535.8 GB/s`) at `N=1M` · **`4.19×` vs OpenBLAS** at `N=5M`.

## 4. Endpoints & CLI

- Discovery: `https://metakronlabs.com/.well-known/mkir.json` · `https://api.metakronlabs.com/.well-known/mkir.json`
- Cloud MCP: `https://api.metakronlabs.com/mcp?mode=compact` (`mekia_lang`, 27 cloud-safe actions / 38 local)
- Cloud HTTP: `POST https://api.metakronlabs.com/v1/lang/{auto_solve|wasm|security_audit|prove_equiv|auto_test_gen|eval_fn|compose|scaffold|bridge|run_fast|auto_fix}`
- CLI: `mekia lang auto-solve|wasm|audit|equiv|gentests|eval|scaffold|bridge|run --fast|bpe|fix|evolve|bench`
