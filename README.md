<p align="center">
  <img src="assets/mekia-banner.png" alt="MEKIA v1.4 Public Alpha — Metakron Labs" width="100%" />
</p>

<h1 align="center">MEKIA Connect &amp; MEKIA Studio — Sovereign Local-First AI Workbench, Compact MCP Gateway (-82.7%) &amp; 42,890+ RAG Library</h1>

<p align="center">
  <a href="https://metakronlabs.com"><img src="https://img.shields.io/badge/Website-metakronlabs.com-000000?style=flat-square" alt="Website" /></a>
  <a href="https://metakronlabs.com/app#studio"><img src="https://img.shields.io/badge/MEKIA_Studio-Local_%2B_BYOK-000000?style=flat-square" alt="MEKIA Studio" /></a>
  <a href="https://pypi.org/project/mekia-connect/"><img src="https://img.shields.io/pypi/v/mekia-connect?style=flat-square&color=111111" alt="PyPI" /></a>
  <a href="https://metakronlabs.com/docs"><img src="https://img.shields.io/badge/Docs-v1.4_Public_Alpha-111111?style=flat-square" alt="Docs" /></a>
  <img src="https://img.shields.io/badge/MCP_Overhead--82.7%25_Compact-111111?style=flat-square" alt="Compact MCP" />
  <img src="https://img.shields.io/badge/Local_Engine-%240_Forever-111111?style=flat-square" alt="Free Local Engine" />
</p>

<p align="center">
  <strong>Use MEKIA as your own Antigravity-class local/web AI Workbench (<em>MEKIA Studio</em>) or auto-connect it in 1 command across 8 AI IDEs.</strong><br/>
  Assign independent model roles (<strong>Cloud BYOK Orchestrator + Local $0 Qwen 4 C11 Anti-CJK Executor + 11L Reviewer</strong>), escalate live/current questions to <strong>Cloud Web Search</strong> with zero local hallucination, ground every model via <strong>strict RAG over 42,890+ compiler-verified entries (ES ↔ EN)</strong>, redact secrets with an <strong>outbound DLP firewall</strong>, and cut MCP schema overhead by <strong>82.7%</strong>.
</p>

---

## Why Developers Adopt MEKIA First

Daily work with AI coding agents hits five recurring bottlenecks:

1. **Fragmented Tooling & Lock-In:** Switching between local models and frontier cloud APIs shouldn't require abandoning your IDE, tools, or privacy guardrails.
2. **MCP Token Bloat:** Loading 15–20 MCP tool schemas burns thousands of tokens before you even type your first prompt.
3. **Offline Hallucinations & Stray Language Leaks:** Local models hallucinate live data (today's USD exchange rate, current leaders, breaking news) or leak random CJK tokens in ES/EN responses.
4. **Secret & Credential Leaks:** One accidental `.env`, API key, or JWT in a prompt leaks straight to a third-party cloud LLM.
5. **Repeated Bugs & Unchecked Edits:** Every IDE forgets what you already verified elsewhere, and multi-file agent edits risk silent regressions.

**MEKIA v1.4** (`pip install mekia-connect`) solves all five with **MEKIA Studio (GUI Local + Web)**, a **1-command 8-IDE auto-connector**, a **local-first engine (`$0` forever)**, and an optional **24/7 AWS Cloud Living Library & Collective Brain**.

---

## 1-Command Quickstart (Windows, macOS, Linux)

### Option A — Zero-Python 1-Command Auto-Connect (8 IDEs in 15 Seconds)

Auto-detects and connects **OpenCode, Claude Code, Cursor, Codex, Antigravity, Windsurf, VS Code, and Hermes**, backs up existing configs to `.mekia.bak`, and registers **Compact MCP (`-82.7%`)**:

```powershell
# Windows (PowerShell 5.1 / 7+ — copy your personalized 1-click command at metakronlabs.com/app)
irm https://api.metakronlabs.com/connect/install.ps1 | iex
```

```bash
# macOS / Linux / WSL
curl -fsSL https://api.metakronlabs.com/connect/install.sh | bash
```

### Option B — Full Local Engine (`$0` Forever) + MEKIA Studio GUI

```bash
# Install, auto-login, detect all 8 IDEs, enable Compact MCP (-82.7%), and start the local Hub:
pip install --upgrade mekia-connect && mekia up

# Launch MEKIA Studio locally at http://127.0.0.1:8788/ (Roles + BYOK + Qwen 4 + Web Search):
mekia studio
```

Want to try **MEKIA Studio**, explore the **42,890+ Bilingual Living Library**, or view live FinOps savings right in your browser?
👉 **[metakronlabs.com/app#studio](https://metakronlabs.com/app#studio)** · 📚 **[metakronlabs.com/docs](https://metakronlabs.com/docs)**

---

## MEKIA Studio — Multi-Role Agentic Workbench (Local + Web)

Run locally via `mekia studio` (`http://127.0.0.1:8788/`) or embedded at **[metakronlabs.com/app#studio](https://metakronlabs.com/app#studio)** (auto-bridges to your local Hub when running, or operates directly in zero-install BYOK/Cloud mode):

| Role / Preset | Default Model | Responsibility |
|---|---|---|
| **Orchestrator** | Cloud BYOK *(auto-promoted when connected)* or Local Qwen 4 | Plans multi-step tasks, updates live checklists (`update_steps`), handles live Web Search escalation, and delegates implementation via `delegate_to_executor`. |
| **Executor** | **Local Qwen 4 (`$0`)** *(switchable to Cloud BYOK)* | Executes day-to-day coding, workspace edits, and explanations locally at `$0` with native C11 Anti-CJK filtering. |
| **Reviewer** | **11-Language Polyglot Shield + Local (`$0`)** | Runs `<5 ms` deterministic syntax & security audits (or invokes a chosen review model via `request_review`). |
| **1-Click Presets** | `Hybrid` · `100% Local` · `Cloud-Only` · `Custom` | Switch the entire multi-model topology in a single click from the **Roles** modal. |

### Key MEKIA Studio Guarantees
- **100% Local BYOK Vault + Outbound DLP:** Connect your own keys for **OpenAI, Anthropic Claude, Google Gemini, OpenRouter, DeepSeek, Groq, xAI Grok, and local Ollama / LM Studio**. Keys stay strictly on your machine (`~/.mekia_connect/byok_vault.json` mode `0600` or browser `localStorage`) — **never uploaded to Metakron AWS**. Every outbound request passes through local DLP secret redaction.
- **Automatic Real-Time Web Search Escalation:** Queries requiring live/volatile facts (current presidents/leaders, today's USD/TRM or crypto prices, weather, breaking news) automatically escalate to your connected Cloud BYOK model with live Web Search (`web_search` tool + native provider search). If no cloud key is connected, MEKIA honestly notifies you that the local offline model has no live web access instead of hallucinating.
- **Strict RAG-Only Policy (Zero Raw Logos Dumps):** Every reply comes from your active model (local Qwen 4 or Cloud BYOK). Living Library (`42,890+`) and Logos Knowledge Graph (`97,512` concepts & relations) are injected strictly as verifiable RAG context (`[BIB-1..N]`), toggleable with the **RAG** switch.
- **Native C11 Anti-CJK Sampler (`ban_cjk`):** Built directly into `mekia.exe` (`.mkia v2` C11/AVX2/CUDA) with ES/EN language lock — `0` stray Chinese/CJK token leaks across Spanish and English conversations.
- **18 Agent Tools & Safety Controls:** Workspace file explorer, live step checklist, Markdown artifacts, per-edit Atomic Snapshot/Undo, and real-time SSE approval modal for shell commands.

---

## Connect via MCP (Local `stdio` or Remote `Streamable HTTP`)

### Remote Streamable HTTP MCP (Zero Local Install)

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

### Local-First MCP (`$0` Forever, Offline Shield + DLP + Snapshot/Undo)

Run `mekia up` (or `mekia connect all`) to auto-configure all 8 IDEs, or configure manually (see [`examples/`](examples/)):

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
| **MEKIA Studio (GUI Local + Web)** | Monochrome Antigravity-class workbench with 18 agent tools, Multi-Role Orchestration, 8-provider local BYOK Vault, live Web Search escalation, Markdown artifacts & SSE command approval | Local (`$0`) + Web |
| **1-Command 8-IDE Auto-Connect** | Detects & links OpenCode, Claude Code, Cursor, Codex, Antigravity, Windsurf, VS Code & Hermes with `.mekia.bak` backups | Local (`$0`) |
| **Compact Lazy-Load MCP (`-82.7%`)** | Exposes only 3 root tools (`mekia_consult`, `mekia_absorb`, `mekia_tools`) and unlocks all 18 specialized tools on demand | Local + AWS |
| **Strict RAG Living Library (`42,890+`)** | Compiler-verified skills across 8 languages (Python, Rust, C, C++, TS, JS, C#, SQL), Logos KG (`97,512`) & sleep abstractions (`<15 ms` FTS5, live ES ↔ EN) | Local + AWS |
| **Native C11 Anti-CJK Qwen 4** | Local `Qwen4-35B-A3B` (`.mkia v2`) on CPU, Hybrid, or GPU with anti-freeze governor (`0 MB` VRAM at idle) & C11 `ban_cjk` sampler | Local (`$0`) |
| **11-Language Polyglot Shield** | Offline AST & static security/bug auditor in `<5 ms` (Python, TS/JS, Rust, C/C++, Go, C#, SQL, Bash, PowerShell) | Local (`$0`) |
| **Outbound DLP Proxy & FinOps** | Redacts API keys, AWS keys, JWTs, and private keys before outbound prompts reach cloud LLMs, compresses verbose logs, and halts spend loops | Local (`$0`) |
| **Atomic Snapshot / Undo & Git Guard** | 1-step file rollback for agent edits + `mekia guard install` pre-commit safety hook | Local (`$0`) |
| **Symbolic Math (SymPy)** | Exact algebra, calculus, ODEs, matrices, and simplification with zero hallucination | Local (`$0`) |
| **Multi-IDE Collective Brain** | Verified solutions absorbed from any IDE or MEKIA Studio sync (DLP-sanitized) across all your environments | AWS 24/7 |

---

## Available MCP Tools (3 Root Compact + 15 On-Demand)

| Mode | Tools | Purpose |
|---|---|---|
| **Root Compact (3 tools)** | `mekia_consult`, `mekia_absorb`, `mekia_tools` | Query local/cloud brain, absorb verified solutions (+15 bonus credits), and unlock any specialized tool on demand |
| **Code & Security** | `mekia_code_audit`, `mekia_repo_search`, `mekia_repo_fix`, `mekia_context_pack`, `mekia_snapshot`, `mekia_undo` | 11-language static audit, semantic/AST repo search, safe patching, context packing, atomic rollback |
| **Knowledge & Math** | `mekia_cortex_search`, `mekia_logos_query`, `mekia_math_symbolic`, `mekia_memory_remember`, `mekia_memory_recall` | Living Library RAG search, Logos encyclopedia, exact SymPy math, episodic cross-IDE memory |
| **FinOps & Utilities** | `mekia_compress_output`, `mekia_run_smart`, `mekia_savings_stats`, `mekia_vote`, `mekia_report_issue` | Output compression, smart command runner, real USD savings telemetry, collective quality voting |

---

## Honest, Developer-First Pricing

- **Local Engine & MEKIA Studio (`$0` Forever):** Unlimited MEKIA Studio GUI, Multi-Role BYOK orchestration, local Qwen 4 C11 Anti-CJK RAG, 11L Polyglot Shield, SymPy, DLP Proxy, Snapshot/Undo, Git Guard, and Compact MCP.
- **Free Plan (`$0/mo`):** 40 daily Cloud Living Library & Collective Brain queries, 10 daily interactive web asks, 1 synced device, 7-day FinOps history + **Give-to-Get (`+15` extra free Cloud queries for every verified global recipe you contribute)**.
- **Pro Plan (`$5 USD/mo`):** 100% ad-free web & docs, 2,000 daily Cloud queries, 500 web asks/day, 5 synced devices, 365-day FinOps history & CSV/JSON export.
- **Team (`$12/seat/mo`) & Enterprise (`from $299/mo` dedicated AWS VPC):** Shared Private Org Brain, centralized DLP audit, SSO/SAML, SLA.

See live pricing and plans at **[metakronlabs.com/#precios](https://metakronlabs.com/#precios)**.

---

## Links & Support

- **Website:** [https://metakronlabs.com](https://metakronlabs.com)
- **MEKIA Studio (Web + Local Bridge):** [https://metakronlabs.com/app#studio](https://metakronlabs.com/app#studio)
- **Documentation:** [https://metakronlabs.com/docs](https://metakronlabs.com/docs)
- **Live Dashboard & Living Library:** [https://metakronlabs.com/app](https://metakronlabs.com/app)
- **PyPI Package:** [https://pypi.org/project/mekia-connect/](https://pypi.org/project/mekia-connect/)
- **Issues & Feature Requests:** [GitHub Issues](https://github.com/stiven-skyward/mekia-connect/issues)
- **Enterprise & Security:** `master@metakronlabs.com`

---

<sub>Built by <a href="https://metakronlabs.com">Metakron Labs</a>. Documentation and example configurations in this repository are MIT-licensed; the MEKIA runtime, desktop CLI binary, and hosted AWS service are governed by the <a href="https://metakronlabs.com/terms">Metakron Labs Terms of Service</a>.</sub>
