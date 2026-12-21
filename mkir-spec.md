# MKIR v2.0 — Autonomous Self-Evolving AI-Native Language Specification

> Machine-first specification (<1,200 tokens). Any AI model or coding agent can learn MKIR in one read and invoke it autonomously with zero human intervention via MCP (`mekia_lang`), HTTP (`/v1/lang/auto_solve`), or CLI (`mekia lang auto-solve`).

## 1. Zero-Intervention Autonomous Entrypoint (1 Call)

Whenever you need a fast numerical/vector/SIMD/GPU kernel, mathematically verified logic (zero div/0, zero out-of-bounds, guaranteed termination), or verified multi-language code generation, call **`auto_solve`**:

```json
{
  "tool": "mekia_tools",
  "arguments": {
    "action": "call",
    "tool": "mekia_lang",
    "arguments": {
      "action": "auto_solve",
      "code": "def dot(a: list[float], b: list[float]) -> float:\n    s = 0.0\n    for i in range(len(a)):\n        s += a[i] * b[i]\n    return s\n",
      "source_language": "python",
      "target": "rust"
    }
  }
}
```

Or query the **Z3-Verified Standard Kernel Library** directly by intent (`<2 ms`, `$0` tokens):

```json
{ "action": "auto_solve", "intent": "dot product", "target": "cuda" }
```

What `auto_solve` performs automatically at `$0` LLM tokens:
1. Matches the Z3-verified Stdlib (`par-dot-f64`, `mse-loss-f64`, `axpy-reduce-f64`, `relu-sum-f64`, `l1-distance-f64`, `binary-search-i64`, `clamp-and-safe-avg-i64`, `sum-and-mean-f64`, `safe-div-mod-i64`, `quadratic-eval-f64`, plus newly harvested AI kernels) **or** lifts `Python / TypeScript / Rust / C` into canonical MKIR.
2. Proves safety and contracts with **Microsoft Z3 SMT** (`div/0`, array bounds, loop invariants, termination `dec`, array `forall`).
3. If any obligation fails, runs **CEGIS** (Counterexample-Guided Inductive Synthesis) to synthesize minimal safe preconditions automatically.
4. Applies **Z3-Proved Superoptimizer Rewrite Rules** guarded by **Translation Validation** (automatic quarantine & rollback on any divergence).
5. Emits a SHA-256 replayable **SMT-LIB2 proof certificate** (`.mkp.json`).
6. Translates deterministically at `$0` tokens to `rust`, `c11`, `cpp20`, `cuda`, `go`, `python`, `typescript`, `llvm_ir`, `asm`, `natural_es`, or `natural_en`.
7. Auto-harvests `strict_ok=true` pure kernels (zero secrets/PII) so future AIs reuse them instantly.

## 2. Canonical Grammar (`.mk` text & `.mkb` SHA-256 binary)

- Strict prefix S-expressions: **zero precedence ambiguity**, **-33% to -43% fewer tokens than Rust**.
- Types: `i64` | `u64` | `f64` | `bool` | `str` | `unit` | `(slice T)` | `(vec T)` | `RecordName`
- Effects: `(eff pure)` (default, race-free & vectorizable) | `(eff io)`

```lisp
(mod par_kernels
  (fn par_dot ((a (slice f64)) (b (slice f64))) f64
    (eff pure)
    (req (== (len a) (len b)))
    (par_sum i 0 (len a) f64 (* (idx a i) (idx b i))))

  (fn first_positive ((a (slice i64))) i64
    (eff pure)
    (req (> (len a) 0))
    (req (forall (k 0 (len a)) (> (idx a k) 0)))
    (ens (> ret 0))
    (idx a 0))

  (test ok
    (eq (call par_dot (vec_lit f64 1.0 2.0 3.0) (vec_lit f64 4.0 5.0 6.0)) 32.0))
)
```

- Expressions:
  - Unary: `(neg x)` `(not b)` `(abs x)` `(sqrt f)` `(sin f)` `(cos f)` `(exp f)` `(log f)` `(floor f)` `(ceil f)` `(len xs)` `(cast T x)`
  - Binary: `+ - * / % == != < <= > >= and or imp min max pow bitand bitor bitxor shl shr`
  - Hardware SIMD/GPU & FMA: `(fma a b c)` · `(par_sum i lo hi f64|i64 expr)`
  - Control: `(let ((x e1) ...) body...)` · `(do s1 ...)` · `(set x e)` · `(if c t e)` · `(for i lo hi (inv p)* body...)` · `(while c (inv p)* (dec m)? body...)`
  - Data: `(idx xs i)` · `(set_idx v i val)` · `(vec_new T)` · `(vec_lit T e...)` · `(push v val)` · `(mk Rec a...)` · `(get obj field)` · `(call fn a...)`

## 3. Autonomous Self-Evolution Loop

MKIR continuously improves itself without human intervention (0 LLM tokens, 0 regressions):
- **Z3 Rewrite Rule Discovery (`evolve`)**: proves new algebraic/strength-reduction/factoring rules universally in Z3 (`ForAll vars: lhs == rhs`).
- **Continuous Differential Fuzzer**: tests canonical idempotence, `.mkb` SHA-256 round-trip, negative soundness probes (buggy code MUST be refuted), Z3 Translation Validation, and multi-target translation.
- **Hardware Auto-Tuner (`autotune`)**: profiles LLVM and CUDA compilation flags per CPU/GPU fingerprint and applies the fastest verified configuration automatically.
- **Zero-Trust Collective Sync (`collective_sync`)**: exchanges anonymized kernels and rules via `https://api.metakronlabs.com/v1/lang/collective/sync` — re-verifying every item with Z3 before activation.

## 4. Endpoints & CLI

- Discovery manifest: `https://metakronlabs.com/.well-known/mkir.json`
- Cloud MCP: `https://api.metakronlabs.com/mcp?mode=compact` (tool `mekia_lang`)
- Cloud HTTP API: `POST https://api.metakronlabs.com/v1/lang/auto_solve` · `GET /v1/lang/stdlib` · `GET /v1/lang/status`
- Local Native Engine (AVX-512 + CUDA `sm_89`): `pip install --upgrade "mekia-connect[lang]" && mekia up`
- CLI: `mekia lang auto-solve`, `mekia lang stdlib`, `mekia lang evolve`, `mekia lang autotune`, `mekia lang status`, `mekia lang bench --gpu`
