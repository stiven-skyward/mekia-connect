# MKIR v3.0 — Autonomous BPE-Compact Self-Evolving AI-Native Language Specification

> Machine-first specification (<1,100 tokens). Any AI model or coding agent can learn MKIR v3.0 in one read and invoke it autonomously with zero human intervention via MCP (`mekia_lang`), HTTP (`https://api.metakronlabs.com/v1/lang/auto_solve`), or CLI (`mekia lang auto-solve`).

## 1. Zero-Intervention Autonomous Entrypoint (1 Call)

```json
{
  "tool": "mekia_tools",
  "arguments": {
    "action": "call",
    "tool": "mekia_lang",
    "arguments": { "action": "auto_solve", "intent": "matmul", "target": "rust" }
  }
}
```

What `auto_solve` runs automatically at `$0` LLM tokens:
1. Resolves natural `intent` from the **17+ kernel Z3-Verified Stdlib** (`par-dot-f64`, `matmul-2d-f64`, `conv1d-f64`, `softmax-f64`, `prefix-sum-i64`, `mse-loss-f64`, `axpy-reduce-f64`, `relu-sum-f64`, `l1-distance-f64`, `binary-search-i64`, `rate-table-map-str`, plus AI-harvested kernels) OR lifts `Python / TypeScript / Rust / C` into MKIR.
2. Runs **`<1 ms` Syntax & Type Auto-Repair (`auto_fix`)** (balances parens, fixes `let` bindings, coerces `i64 -> f64` literals, infers omitted params, and emits structured `repair_feedback`).
3. Proves contracts with **Microsoft Z3 SMT** (`div/0`, bounds incl. 2D `r*k+t < m*k`, termination `dec`, `forall`) and auto-repairs missing preconditions via **CEGIS**.
4. Superoptimizes with **30+ Z3-proved rewrite rules** guarded by Translation Validation, emits replayable **SMT-LIB2** proof certificates (`.mkp.json`), translates at `$0` to **10 targets** (or **FastAPI / Express TS / PyO3 / Python SDK** bridges via `action="bridge"`), and harvests verified kernels globally.

## 2. BPE-Compact v3.0 Syntax (Identical Canonical AST & SHA-256 `.mkb`)

Beats TypeScript (`-4.3%`), C++20 (`-11.0%`), clean Rust (`-16.3%`, `-87.7%` vs SIMD-expanded Rust), CUDA (`-26.9%`), Python (`-35.7%`), and C11 (`-38.7%`) in exact `tiktoken:cl100k_base` tokens across all 6 suites while carrying formal Z3 proofs:

- Types: `i64 | u64 | f64 | bool | str | unit | T[] | vec<T> | map<K,V> | RecName`
- Params/Fields: `a:f64[] b:f64[]` (or long form `(a (slice f64))`)
- Indexing & Fields: `a[i]` · `m[r,c,cols]` (2D row-major) · `a.len` · `p.x`
- Calls & Vectors: `(@fn a b)` · `(vf64 1.0 2.0)` · `(vi64 1 2)` · `(let (acc=0 n=a.len) ...)`
- HashMap & Strings: `(map_new K V)` · `(map_get m k def)` · `(map_set m k v)` · `(map_has m k)` · `(str_cat a b)` · `(str_contains s sub)`
- Default effect is `(eff pure)` (omissible); also supports `io | net | db`.

```lisp
(mod ml_kernels
  (fn matmul_cell (a:f64[] b:f64[] m:i64 k:i64 n:i64 r:i64 c:i64) f64
    (req (>= m 0)) (req (>= k 0)) (req (>= n 0))
    (req (== a.len (* m k))) (req (== b.len (* k n)))
    (req (and (<= 0 r) (< r m))) (req (and (<= 0 c) (< c n)))
    (par_sum t 0 k f64 (* a[r,t,k] b[t,c,n])))

  (test ok (eq (@matmul_cell (vf64 1.0 2.0 3.0 4.0) (vf64 5.0 6.0 7.0 8.0) 2 2 2 0 1) 22.0))
)
```

## 3. Adaptive 2-Tier Speed & Verified Benchmarks

- **Tier-0 Instant Evaluator (`run_fast`):** `<1.0 ms` cold start, `0.0 ms` compile time for micro-scripts & cloud sandbox tests.
- **Tier-2 Persistent Lock-Free Multicore AVX-512 Pool (CPU, 0 external crates):**
  - `N = 100k`: `12.02 µs/op` (**`5.58×` vs NumPy OpenBLAS**, `376×` vs Python)
  - `N = 1M`: `29.57 µs/op` (**`2.94×` vs NumPy OpenBLAS**, `1,500×` vs Python)
  - `N = 5M`: `1,117.9 µs/op` (**`1.06×` vs NumPy OpenBLAS**, `204×` vs Python)
- **Tier-2 NVIDIA CUDA `sm_89` (RTX 4070):** `29.86 µs/op` (`535.8 GB/s`) at `N=1M`, `324.8 µs/op` (**`4.19×` vs OpenBLAS**) at `N=5M`.

## 4. Endpoints & CLI

- Discovery: `https://metakronlabs.com/.well-known/mkir.json` · `https://api.metakronlabs.com/.well-known/mkir.json`
- Cloud MCP: `https://api.metakronlabs.com/mcp?mode=compact` (`mekia_lang`, 20 cloud-safe actions)
- Cloud HTTP: `POST https://api.metakronlabs.com/v1/lang/auto_solve` · `/v1/lang/run_fast` · `/v1/lang/bridge` · `/v1/lang/auto_fix` · `/v1/lang/collective/sync`
- CLI: `mekia lang auto-solve`, `mekia lang run --fast`, `mekia lang bridge <src> --to fastapi`, `mekia lang bpe`, `mekia lang fix`, `mekia lang evolve`, `mekia lang bench --gpu`
