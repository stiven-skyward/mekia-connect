<p align="center">
  <img src="assets/mekia-banner.png" alt="MEKIA v1.4 Public Alpha — Metakron Labs" width="100%" />
</p>

<h1 align="center">MEKIA Connect — Sovereign Local-First MCP Gateway, 42,890+ Verified Living Library & AI Coding Shield</h1>

<p align="center">
  <a href="https://metakronlabs.com"><img src="https://img.shields.io/badge/Website-metakronlabs.com-000000?style=flat-square" alt="Website" /></a>
  <a href="https://pypi.org/project/mekia-connect/"><img src="https://img.shields.io/pypi/v/mekia-connect?style=flat-square&color=111111" alt="PyPI" /></a>
  <a href="https://metakronlabs.com/docs"><img src="https://img.shields.io/badge/Docs-v1.4_Public_Alpha-111111?style=flat-square" alt="Docs" /></a>
  <a href="https://metakronlabs.com/app"><img src="https://img.shields.io/badge/Live_Dashboard-Living_Library-111111?style=flat-square" alt="Dashboard" /></a>
  <img src="https://img.shields.io/badge/MCP_Overhead--82.7%25_Compact-111111?style=flat-square" alt="Compact MCP" />
  <img src="https://img.shields.io/badge/Local_Engine-%240_Forever-111111?style=flat-square" alt="Free Local Engine" />
</p>

<p align="center">
  <strong>Install once before using Claude Code, Codex, Cursor, or Antigravity — on new or existing repositories.</strong><br/>
  Cut MCP schema bloat by <strong>82.7%</strong>, query <strong>42,890+ compiler-verified bilingual entries (ES ↔ EN) in &lt;15 ms</strong>, run <strong>local Qwen 4 RAG</strong>, audit code offline across <strong>11 languages</strong>, redact outbound secrets with a <strong>DLP Proxy</strong>, and sync verified knowledge across all your IDEs.
</p>

---

## Why Developers Install MEKIA First

Daily work with AI coding agents hits the same four bottlenecks:

1. **MCP Token Bloat:** Loading 15–20 MCP tool schemas burns thousands of tokens before you even type your first prompt.
2. **Repeated Bugs & Context Amnesia:** Every IDE forgets what you already debugged and verified in another IDE.
3. **Secret & Credential Leaks:** One accidental `.env`, API key, or JWT in a prompt leaks straight to a third-party cloud LLM.
4. **Unchecked Multi-File Edits:** Large agent refactors can break builds or silently introduce security regressions.

**MEKIA Connect** (`pip install mekia-connect`) fixes all four with a **local-first engine ($0 forever)** + optional **24/7 AWS Cloud Living Library & Collective Brain**.

---

## 30-Second Quickstart (Windows, macOS, Linux)

```bash
# 1. Install MEKIA Connect from PyPI
pip install --upgrade mekia-connect

# 2. Sign in (Email, Google, or GitHub) & get your personal API key
mekia login

# 3. Auto-detect CPU/RAM/GPU + connect Claude Code, Cursor, Codex & Antigravity
mekia setup && mekia connect all && mekia start -b

# 4. Verify live health, MCP Compact Mode (-82.7%), and local/cloud status
mekia doctor
```

Want to explore the **42,890+ Bilingual Living Library** and live FinOps savings dashboard in your browser first?
👉 **[metakronlabs.com/app](https://metakronlabs.com/app)** · 📚 **[metakronlabs.com/docs](https://metakronlabs.com/docs)**

---

## Connect via MCP (Local `stdio` or Remote `Streamable HTTP`)

### Option A — Remote Streamable HTTP MCP (Zero Local Install Required)

Point any Streamable HTTP MCP client directly to the AWS gateway in Compact Mode (`-82.7%` schema overhead):

```json
{
  "mcpServers": {
    "mekia": {
      "type": "http",
      "url": "https://api.metakronlabs.com/mcp?mode=compact",
      "headers": {
        "Authorization": "Bearer YOUR_MEKIA_API_KEY"
      }
    }
  }
}
```

Get your free personal API key in 10 seconds at **[metakronlabs.com/app](https://metakronlabs.com/app)**.

### Option B — Local-First MCP (`$0` Forever, Offline Shield + DLP + Snapshot/Undo)

Run `mekia connect all` to auto-configure Claude Code, Cursor, Codex, and Antigravity, or add manually (see [`examples/`](examples/)):

```json
{
  "mcpServers": {
    "mekia": {
      "command": "mekia",
      "args": ["mcp", "--compact"]
    }
  }
}
```

---

## Core Capabilities

| Capability | What It Does | Runs Where |
|---|---|---|
| **Compact Lazy-Load MCP (`-82.7%`)** | Exposes only 3 root tools (`mekia_consult`, `mekia_absorb`, `mekia_tools`) and unlocks all 18 tools on demand | Local + AWS |
| **Bilingual Living Library (`42,890+`)** | Compiler-verified skills across 8 languages (Python, Rust, C, C++, TS, JS, C#, SQL), Logos Encyclopedia & sleep abstractions (`<15 ms` FTS5, live ES ↔ EN) | Local + AWS |
| **Qwen 4 Uncensored Local RAG** | Grounded local reasoning on CPU, Hybrid, or GPU with anti-freeze adaptive governor (`0 MB` VRAM at idle) | Local (`$0`) |
| **11-Language Polyglot Shield** | Offline AST & static security/bug auditor in `<5 ms` (Python, JS/TS, Rust, Go, Java, C/C++, C#, PHP, Ruby, SQL) | Local (`$0`) |
| **Outbound DLP Proxy** | Automatically redacts API keys, AWS keys, JWTs, and private keys before outbound prompts reach cloud LLMs, compresses noisy build/test logs, and halts spend loops | Local (`$0`) |
| **Atomic Snapshot / Undo & Git Guard** | 1-step file rollback for agent edits + `mekia guard install` pre-commit safety hook | Local (`$0`) |
| **Symbolic Math (SymPy)** | Exact algebra, calculus, ODEs, matrices, and simplification with zero hallucination | Local (`$0`) |
| **Multi-IDE Collective Brain** | Verified solutions absorbed from one IDE sync (DLP-sanitized) across all your IDEs | AWS 24/7 |

---

## Available MCP Tools (3 Root Compact + 15 On-Demand)

| Mode | Tools | Purpose |
|---|---|---|
| **Root Compact (3 tools)** | `mekia_consult`, `mekia_absorb`, `mekia_tools` | Query local/cloud brain, absorb verified solutions (+15 bonus credits), and unlock any specialized tool on demand |
| **Code & Security** | `mekia_code_audit`, `mekia_repo_search`, `mekia_repo_fix`, `mekia_context_pack`, `mekia_snapshot`, `mekia_undo` | 11-language static audit, semantic/AST repo search, safe patching, context packing, atomic rollback |
| **Knowledge & Math** | `mekia_cortex_search`, `mekia_logos_query`, `mekia_math_symbolic`, `mekia_memory_remember`, `mekia_memory_recall` | Living Library search, Logos encyclopedia, exact SymPy math, episodic cross-IDE memory |
| **FinOps & Utilities** | `mekia_compress_output`, `mekia_run_smart`, `mekia_savings_stats`, `mekia_vote`, `mekia_report_issue` | Output compression, smart command runner, real USD savings telemetry, collective quality voting |

---

## Honest, Developer-First Pricing

- **Local Engine (`$0` Forever):** Unlimited 11L Polyglot Shield, SymPy, DLP Proxy, Snapshot/Undo, Git Guard, local Qwen 4 RAG, and Compact MCP.
- **Free Plan (`$0/mo`):** 40 daily Cloud Living Library & Collective Brain queries, 10 daily interactive web asks, 1 synced device, 7-day FinOps history + **Give-to-Get (`+15` extra free Cloud queries for every verified global recipe you contribute)**.
- **Pro Plan (`$5 USD/mo`):** 100% ad-free web & docs, 2,000 daily Cloud queries, 500 web asks/day, 5 synced devices, 365-day FinOps history & CSV/JSON export.
- **Team (`$12/seat/mo`) & Enterprise (`from $299/mo` dedicated AWS VPC):** Shared Private Org Brain, centralized DLP audit, SSO/SAML, SLA.

See live pricing and plans at **[metakronlabs.com/#precios](https://metakronlabs.com/#precios)**.

---

## Links & Support

- **Website:** [https://metakronlabs.com](https://metakronlabs.com)
- **Documentation:** [https://metakronlabs.com/docs](https://metakronlabs.com/docs)
- **Live Dashboard & Living Library:** [https://metakronlabs.com/app](https://metakronlabs.com/app)
- **PyPI Package:** [https://pypi.org/project/mekia-connect/](https://pypi.org/project/mekia-connect/)
- **Issues & Feature Requests:** [GitHub Issues](https://github.com/stiven-skyward/mekia-connect/issues)
- **Enterprise & Security:** `master@metakronlabs.com`

---

<sub>Built by <a href="https://metakronlabs.com">Metakron Labs</a>. Documentation and example configurations in this repository are MIT-licensed; the MEKIA runtime, desktop CLI binary, and hosted AWS service are governed by the <a href="https://metakronlabs.com/terms">Metakron Labs Terms of Service</a>.</sub>
