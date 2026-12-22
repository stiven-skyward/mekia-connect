# MEKIA Connect & MEKIA Studio (`mekia-connect` v1.4)

> **Language / Idioma:** [Español](https://github.com/stiven-skyward/mekia-connect/blob/main/README.md) · **English**

Sovereign local-first AI infrastructure, **MKIR v5.0** (AI-native language capable of building & optimizing **bare-metal Operating Systems** across 6 architectures with Z3 SMT & `#![no_std]`, Social Influencer + ElevenLabs + Higgsfield Director, and 11-Domain Pro Projects at `$0`), and **MEKIA Studio** (local & web agentic GUI) for **Windows, macOS, and Linux**: pick **`mekia-qwen-4-local` (`$0`)** directly as a local model in **OpenCode, Claude Code, Codex, Cursor, Windsurf, VS Code, Hermes, and Antigravity**, orchestrate local (`$0`) and your own Cloud API keys (**BYOK**) with independent roles (**Orchestrator**, **Executor**, **Reviewer**), **automatic Live Web Search escalation** for current facts, **strict RAG over the Bilingual Living Library (`48,909+` verified ES ↔ EN entries)**, **native Windows + Linux x86_64 CPU/CUDA binaries with C11 Anti-CJK sampler**, **Compact MCP Mode (`-80.2%`)**, **11-Language Polyglot Shield**, and **DLP Proxy**.

- **Official Website:** https://metakronlabs.com
- **MEKIA Studio (Web + Local Hub Bridge) & Dashboard:** https://metakronlabs.com/app#studio
- **Full Bilingual Documentation (ES ↔ EN):** https://metakronlabs.com/docs
- **Public Alpha API (AWS + Cloudflare):** https://api.metakronlabs.com
- **PyPI Package:** https://pypi.org/project/mekia-connect/

---

## 1-Command Installation & Setup

### Option A — Zero-Python 1-Command Auto-Connector (8 IDEs)
Auto-detects and connects **OpenCode, Claude Code, Cursor, Codex, Antigravity, Windsurf, VS Code, and Hermes** with `.mekia.bak` backups:

```powershell
# Windows (PowerShell 5.1 / 7+ — copy your 1-click -Code command from metakronlabs.com/app)
irm https://api.metakronlabs.com/connect/install.ps1 | iex
```
```bash
# macOS / Linux / WSL
curl -fsSL https://api.metakronlabs.com/connect/install.sh | bash
```

### Option B — Full Local Engine (`$0` Forever) + `mekia-qwen-4-local` + MEKIA Studio GUI
```bash
pip install --upgrade mekia-connect
mekia up
mekia local-model       # View local endpoints & guide for all 8 editors
mekia studio            # Launch MEKIA Studio GUI at http://127.0.0.1:8788/
```
- `mekia up` handles everything automatically: login (if needed), hardware & 8-IDE detection, `mekia-qwen-4-local` registration, Compact MCP (`-80.2%`), and local Hub startup on `127.0.0.1:8788`.
- `mekia studio` opens **MEKIA Studio** in your browser connected to the local Hub.

---

## Core Capabilities in v1.4

### 1. Selectable Local Model `mekia-qwen-4-local` (`$0`) in Any Editor
Choose **`mekia-qwen-4-local`** (local Qwen 4 at `$0`) directly inside your favorite editor through local **OpenAI (`/v1/chat/completions`, `/v1/models`)**, **OpenAI Responses (`/v1/responses`)**, **Anthropic (`/v1/messages`, `/v1/messages/count_tokens`)**, and Ollama (`/api/tags`) APIs:
- **OpenCode:** auto-registered by `mekia up` (`tool_call: true`) → open `/models` and pick **`MEKIA Qwen 4 Uncensored Local ($0)`** (`mekia-local/mekia-qwen-4-local`), or run `mekia use opencode`.
- **VS Code:** auto-registered in `chatLanguageModels.json` (native BYOK, `toolCalling: true`) and `mcp.json` (reload window → *Chat: Manage Language Models*; also auto-registered in Continue.dev when present).
- **Claude Code:** run **`mekia use claude`** (or `mekia local-model enable claude` to persist in `~/.claude/settings.json`, reversible with `disable`).
- **ChatGPT Codex CLI:** profile auto-registered in `~/.codex/mekia-local.config.toml` (`wire_api = "responses"`) → run **`codex --profile mekia-local`** or `mekia use codex`.
- **Cursor:** recommended via **local Multi-Role MCP** (no tunnel, `alwaysApply: true` rule, `~/.cursor/skills/`, and global *User Rules*: cloud orchestrates, `mekia-qwen-4-local` executes, 11L Shield audits). *Note:* Cursor routes *Override OpenAI Base URL* through its cloud (`api2.cursor.sh`), so raw `127.0.0.1` in Cursor's dropdown requires an HTTPS tunnel (`cloudflared tunnel --url http://127.0.0.1:8788`).
- **Google Antigravity:** MCP + **always-on Multi-Role plugin** (`~/.gemini/config/plugins/mekia-connect/rules/AGENTS.md`) + `mekia-qwen-4-local` skill (`mekia_consult(role="executor", max_tokens=64..8192)`).
- **Windsurf / Hermes Agent:** Hermes auto-configured in `~/.hermes/mekia-provider.yaml`; Windsurf linked via local MCP (`mcp_config.json`) + `http://127.0.0.1:8788/v1` when localhost is allowed.
- Ships **native Windows (`.exe` + `mekia_cuda.dll`) and Linux x86_64 (`bin/mekia` + `libmekia_cuda.so` supporting `sm_61..sm_89` including 2 GB VRAM NVIDIA GPUs in hybrid mode)**, C11 **Anti-CJK (`ban_cjk`)** sampler, **Anti-Think-Leak** guard (strips/retries unlabeled internal monologue and closes Markdown fences on truncation), automatic **Logos RAG grounding** with ES/EN stopword filtering and lexical-overlap verification (`≥ 0.72` with overlap or `≥ 0.85`), a **deterministic chemical stoichiometry & safety auditor** (`review_flags`/`review_priority` with auto-retry), up to **`8192` output tokens** (with accurate `finish_reason`/`stop_reason` across OpenAI & Anthropic protocols), and Adaptive Governor (`0 MB VRAM` at idle).

### 1b. Smart Tiered Router (`T0 → T5`, `mekia-auto` & Adaptive Effort)
Use **every model and reasoning-effort tier** in your subscription (Claude Code, Codex, Cursor, Antigravity, OpenCode, VS Code, Windsurf, Hermes, and BYOK), always starting on the cheapest capable tier and climbing **one rung at a time** only when deterministic verification fails or complexity requires it:
- **`T0` (`$0`, `<15 ms`):** deterministic (SymPy, 11L Shield, Collective/Local Memory).
- **`T1` (`$0`):** `mekia-qwen-4-local` for simple tasks, tests, docs, boilerplate, and translations (verified before returning).
- **`T2` (Economy · `low`):** `claude-haiku-5-5` / `gpt-5.6-luna` / `gemini-4-hydrogen` / `composer-2.5` — fast executor and **first cheap repair rung if `T1` fails**.
- **`T3` (Balanced · `medium`):** `claude-sonnet-5-5` / `gpt-6.1-terra` / `gemini-4-neon` — multi-file edits, debugging, and API design.
- **`T4` (Frontier · `high`):** `claude-opus-5-5` / `gpt-6.2-sol` / `gemini-4-carbon` — deep architecture, security, and concurrency.
- **`T5` (Ultra-Frontier · `max`, `quality` preset):** `claude-fable-5-2` / `gpt-6.2-astra` / `gemini-4-argon`.
- Ships with **`eco` | `balanced` | `quality` | `local_only`** presets, `max-tier` (`T1..T5`) and `cap-usd` ceilings, **empirical floor learning** per `(IDE, category)`, virtual model **`mekia-auto`**, 4 native Claude Code subagents (`~/.claude/agents/mekia-t*.md`), 4 Codex TOML profiles (`mekia-auto|fast|balanced|frontier`), optional proxy model + effort rewriting (`mekia use claude|codex|opencode --smart` and `mekia router proxy on`) with automatic fallback on `model_not_found`, and `mekia_consult(role="route")` while keeping the **3/18** compact MCP footprint (`-80.2%`).

### 2. MEKIA Studio (Local GUI `127.0.0.1:8788` + Web `metakronlabs.com/app#studio`)
Monochrome agentic workbench with **18 native tools** (workspace explorer, live `update_steps` checklist, downloadable Markdown artifacts, per-edit Atomic Snapshot/Undo, SSE command approval, `delegate_to_executor`, `request_review`, and `web_search`):
- **Multi-Role Orchestration (`Model Roles`):**
  - **Orchestrator:** auto-promoted to your Cloud BYOK model when a key is connected (or local Qwen 4 when offline).
  - **Executor:** **Local Qwen 4 (`$0`)** by default (switchable to Cloud for *Cloud-Only* mode).
  - **Reviewer:** **11-Language Polyglot Shield + Local (`$0`)** by default.
  - 1-click presets: **Hybrid**, **100% Local**, **Cloud-Only**, and **Custom**.
- **100% Local BYOK Vault + Outbound DLP Firewall:** supports **OpenAI, Anthropic Claude, Google Gemini, OpenRouter, DeepSeek, Groq, xAI Grok, and Ollama / LM Studio**. Keys live strictly on your machine (`~/.mekia_connect/byok_vault.json` mode `0600` or browser `localStorage` in web mode) and are never sent to Metakron AWS.

### 3. Automatic Live Web Search Escalation & Strict RAG-Only Policy
- **Zero hallucinations on live facts:** queries about current real-time facts (current presidents/leaders, today's USD/TRM or crypto prices, news, weather) automatically escalate to your connected Cloud BYOK model with **Live Web Search** (`web_search` + **Web** toggle). If no cloud key is connected, MEKIA honestly explains that the offline local model lacks internet access.
- **Strict RAG-only (zero raw LOGOS dumps):** every reply is generated by your active model (local Qwen 4 or Cloud BYOK). The **Living Library (`48,911+` entries)** and **LOGOS Knowledge Graph (`97,524` concepts & relations)** are injected strictly as verifiable RAG context `[BIB-1..N]` in `< 15 ms`.

### 4. Compact Lazy-Load MCP (`-80.2%` Overhead), Polyglot Shield & Collective Brain
- **Compact MCP Mode:** exposes only **3 root tools** (`mekia_consult`, `mekia_absorb`, `mekia_tools`) at startup and unlocks all **18 full tools** + `mekia_library_search` on demand.
- **11-Language Polyglot Shield (`< 5 ms`, `0` tokens):** deterministic static security & bug audit for Python, TypeScript, JavaScript, Rust, C, C++, Go, C#, SQL, Bash, and PowerShell + Atomic Snapshot/Undo + `mekia guard install`.
- **Cross-IDE Collective Brain & DLP Proxy:** ONNX MiniLM-L12 (384-dim) embeddings, multi-IDE corroborations, `▲`/`▼` community voting, outbound secret redaction, spend-loop detection, failover, and FinOps.

### 5. MKIR v5.0 — Autonomous AI Language + Bare-Metal OS Builder/Optimizer + Influencer/EL/HF Studio + Pro Projects (11 Domains)
- **Multi-Architecture Bare-Metal Operating System Builder & Optimizer (`os_build`, `os_optimize`, `os_arches`, `rust_nostd` & `c11_freestanding`, skill `os-kernel-architect`):** Build and optimize **ultra-fast Operating Systems from scratch (`$0`)** across **6 real CPU/MCU architectures** (`x86_64`, `aarch64` ARM64, `riscv64`, `arm32_cortex_m` RTOS, `x86_32`, `wasm32_wasi`, or `all`) and **5 kernel paradigms** (`microkernel`, `exokernel`, `unikernel`, `rtos`, `monolithic_modular`), composing **6 no-FPU Z3-proved OS subsystems** (MMU/Buddy paging, O(1) EEVDF scheduler, lock-free SPSC ring-buffer, seL4-style capability gate, 16B Slab & RT Watchdog), `#![no_std]` Rust (`mkos_*` C-ABI), freestanding C11 (`-ffreestanding -nostdlib`), pure `.wasm` microkernel, `boot.S`, `linker.ld`, HAL, `Dockerfile.cross`, QEMU & a 0–100 bare-metal optimizer (no-FPU, no-heap, 64B cache-line alignment, syscall pointer guard).
- **Social Communication, Influencer UGC & Broadcast Presenter (`influencer_promo_plan`, `promo_script_audit`, skill `social-influencer-presenter`):** Turns any product or campaign into a natural, confident, high-converting presenter spot comparable to hiring a pro influencer (`$0`): **6 archetypes** (`ugc_confidant`, `tv_presenter_authority`, `founder_storyteller`, `problem_agitate_solve`, `unboxing_demo`, `luxury_spokesperson`), **3 A/B/C scroll-stopper hooks (0–2 s)**, duration-calibrated conversational copy (`12s`/`18s`/`28s`) free of corporate clichés, beat-by-beat acting & body-language direction (Duchenne smile, direct warm eye contact, open-palm gestures, affirmative nod), clean full-bleed portraits with zero fake social UI + `eleven_v4` + `wan2_7`/`intone`, and a deterministic **0–100 persuasion auditor**.
- **Unified ElevenLabs + Higgsfield Director (`studio_director_plan`, `elevenlabs_plan/validate/exec`, `higgsfield_plan/validate`, skills `elevenlabs-higgsfield-studio`, `higgsfield-image-pro` & `higgsfield-video-director`):** 1-command connector for the official **ElevenLabs Hosted MCP server** (`https://api.elevenlabs.io/v1/mcp`, OAuth 2.1: Agents, TTS, Voice History, Workflows, Image/Video, Voice Design) plus local BYOK REST API & SDK onboarding (`npx -y @elevenlabs/cli@latest onboard init`), synchronizing `eleven_v4`/`eleven_v3` studio voices (129 languages), SFX (`/v1/sound-generation`), instant voice cloning, audio isolation & dubbing with keyframes, video, `wan2_7`, `intone`, native GIF/SVG (`gpt_image_2_6`), Genjutsu, Kling 3.0, `sync_so` lipsync, Ads Studio, AI Influencer, Editing Room, `/3d-jutsu` & `virality_predictor` from **Higgsfield** + DLP-guarded **`$0`-credit preflight validators**.
- **Universal Professional Project Architect (`pro_project`, `pro_blueprints`, skill `pro-project-architect`):** Generates complete verified repositories in **1 call (`$0`)** across **11 production domains** (`saas_fullstack`, `ai_agent_platform`, `ecommerce_store`, `fintech_risk_engine`, `mobile_crossplatform`, `creative_media_campaign`, `realtime_game_or_3d`, `data_ml_pipeline`, `enterprise_api_microservice`, `cli_or_extension`, `operating_system_kernel`) with SHA-256 linked Z3 cores, `SECURITY_AND_COMPLEXITY.json`, `.mkp.json` cert, `.wasm`, host bridge, `Dockerfile`, GitHub Actions CI, `ARCHITECTURE.md`, and an embedded Higgsfield + ElevenLabs media plan.
- **Formal Superpowers (`51` MCP / `39` cloud-safe actions · `52+` skills · `40` Z3 kernels):** `opt<T>`/`res<T>`, 14 string/JSON ops, `(->)` pipes, pure `.wasm` compiler (`93–1,200 B`), `security_audit`, `prove_equiv` (Z3 Python↔Rust/TS/C in ~2 ms), `auto_test_gen`, `eval_fn` (`<0.3 ms`), `compose`, `scaffold`, 8 bridges, multicore AVX-512 (`5.58×` at 100k, `2.94×` at 1M vs OpenBLAS) & CUDA `sm_89` (`535.8 GB/s`).

---

## Transparent Pricing

- **Local Engine, `mekia-qwen-4-local` & MEKIA Studio (`$0` forever):** unlimited local inference, Studio GUI, BYOK Roles, 11L Shield, SymPy, DLP Proxy, Snapshot/Undo, Git Guard, and Compact MCP.
- **Free Plan (`$0/mo`):** 40 Cloud Living Library / Collective Brain queries/day + 10 web asks/day + **+15 extra free Cloud queries** for every verified global recipe you contribute.
- **Pro Plan (`$5 USD/mo`):** 100% ad-free, 2,000 Cloud queries/day, 500 web asks/day, up to 5 synced devices, and 365-day FinOps history with CSV/JSON export.
- **Team (`$12/seat/mo`) & Enterprise (from `$299/mo` dedicated AWS VPC):** Private Org Brain, centralized DLP, SAML/OIDC SSO, and SLA.

---

## Essential Commands

```bash
mekia up                           # 1-step setup: login + 8 IDEs + mekia-qwen-4-local + Hub
mekia use claude                   # Launch Claude Code on local mekia-qwen-4-local ($0)
mekia use claude --smart           # Launch Claude Code with T0->T5 smart router & adaptive effort
mekia use codex                    # Launch Codex CLI with --profile mekia-local
mekia use codex --smart            # Launch Codex CLI with --profile mekia-auto (T0->T5)
mekia use opencode                 # Launch OpenCode on mekia-local/mekia-qwen-4-local
mekia use opencode --smart         # Launch OpenCode on mekia-local/mekia-auto (T0->T5)
mekia router status --ide claude   # Show policy, T0->T5 ladder, effort & live routing stats
mekia router classify "your task"  # Dry-run tier, model, effort & estimated savings
mekia router mode eco              # Switch preset: eco | balanced | quality | local_only
mekia router apply                 # Re-apply T0->T5 rules, Codex profiles & Claude subagents

# Adaptive Skills (52+ ready-to-use SKILL.md templates: Bare-Metal OS, Influencer Pro, ElevenLabs+Higgsfield, Pro Projects, T0 math, MKIR v5.0...)
mekia skills list                  # Browse 52+ built-in skills (Bare-Metal OS, influencer, ElevenLabs, Higgsfield, pro projects, T0 math...)
mekia skills match "build bare-metal operating system"  # Check which skill matches and whether it asks confirmation
mekia skills run math-calculus-advanced "integrate sin(x) from 0 to pi"  # Run deterministic T0 skill ($0)
mekia skills learn --scan-history  # Detect repeated tasks in your history and draft new skills
mekia skills confirm <slug>        # Activate a candidate skill (add --always to remember 'always use')
mekia skills import-github <url>   # Safely import a SKILL.md from GitHub (GET-only, no script execution)
mekia skills export --ide all      # Export SKILL.md files to Antigravity, Claude Code, Codex, Cursor, OpenCode, Windsurf & VS Code
mekia skills evolve                # Incremental evolution (triggers, lessons, tier-down, T0 compilation; also runs automatically every 15 min)
mekia skills history <slug>        # Inspect version & maturity history (L0..L3) for a skill
mekia skills rollback <slug>       # Roll back a skill to its previous stable version

# MKIR v5.0 — Bare-Metal Operating Systems, Influencer/ElevenLabs/Higgsfield, 11-Domain Pro Projects & Z3/WASM ($0)
mekia lang os-arches               # List 6 architectures (x86_64, aarch64, riscv64, arm32_cortex_m, x86_32, wasm32_wasi) & 5 paradigms
mekia lang os-build --name "MetakronOS" --arch all --paradigm microkernel --out-dir ./metakron-os --lang en
mekia lang os-optimize ./metakron-os/core_mkir/metakronos_kernel_core.mk --arch aarch64 --to rust_nostd --lang en
mekia lang influencer "App that automates client invoices in 30 seconds" --product "InvoiceNow" --archetype ugc_confidant --platform reels --lang en
mekia lang director "Cinematic launch commercial for FinTech app" --mode ad_campaign --aspect 9:16 --shots 4
mekia lang elevenlabs connect-mcp --ide detected        # Connect official ElevenLabs Hosted MCP (OAuth)
mekia lang pro-project --name "MetakronStore" --domain ecommerce_store --out-dir ./metakron-store
mekia lang auto-solve --intent "matmul" --to wasm       # 1-call MKIR v5.0 (40 Z3 kernels -> pure WebAssembly .wasm at $0)
mekia lang wasm ml_matrix_kernels --verify-node         # Compile to pure .wasm (0 external tools) & verify in Node.js
mekia lang audit binary_search                          # Formal Security + Secret Taint + Big-O complexity audit
mekia lang equiv legacy.py rewrite.rs --lang-a python --lang-b rust  # Z3 cross-language equivalence proof
mekia lang gentests clamp_and_div --framework pytest    # Z3-synthesized boundary & branch test generator
mekia lang eval ml_matrix_kernels matmul_cell --args '[[1,2,3,4],[5,6,7,8],2,2,2,0,1]'  # <0.3 ms serverless eval
mekia lang scaffold parallel_simd_dot --framework mcp_server --to rust --out-dir ./my_mcp  # Full verified project
mekia lang bridge parallel_simd_dot --to cloudflare_worker  # 8 bridges: FastAPI/Cloudflare/NextJS/MCP/Express/PyO3/CLI
mekia lang bench parallel_simd_dot par_dot --n 1000000 --gpu  # Multicore CPU AVX-512 (> OpenBLAS) + CUDA GPU bench
mekia local-model                  # Show endpoints, status & setup guide for all 8 IDEs
mekia local-model enable claude    # Persist mekia-qwen-4-local in ~/.claude/settings.json
mekia studio                       # Open MEKIA Studio GUI at http://127.0.0.1:8788/
mekia doctor                       # Full diagnostic: Hub, GPU, Qwen 4, Living Library & 8 IDEs
mekia proxy-env --local            # Print OPENAI_MODEL / ANTHROPIC_MODEL = mekia-qwen-4-local
mekia model unload                 # Unload Qwen 4 immediately (0 MB VRAM standby)
```
