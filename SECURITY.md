# Security Policy — MEKIA Connect & MEKIA Studio (Metakron Labs)

## Outbound DLP, Local BYOK Vault & Privacy Guarantee
- **Local-First Execution:** Static code audits (11-language Polyglot Shield), symbolic math (SymPy), Atomic Snapshot/Undo, workspace confinement, and outbound DLP secret redaction run **100% locally** on your machine before any request leaves your workstation.
- **Zero-Server BYOK Keys:** Cloud LLM API keys added in **MEKIA Studio** (OpenAI, Anthropic, Google Gemini, OpenRouter, DeepSeek, Groq, xAI Grok, Ollama/LM Studio) are stored strictly on your device (`~/.mekia_connect/byok_vault.json` with `0600` permissions locally, or browser `localStorage` in zero-install web mode) and are **never transmitted to Metakron Labs AWS servers**.
- **Safe Command Execution & Rollback:** Shell commands in MEKIA Studio support real-time SSE approval gates, workspace-root confinement, and automatic Snapshot/Undo before file writes.

## Reporting a Vulnerability
If you discover a security vulnerability in `mekia-connect`, MEKIA Studio, our MCP gateway (`api.metakronlabs.com`), or `metakronlabs.com`, please report it privately to:

- **Email:** `master@metakronlabs.com` (subject: `[SECURITY] MEKIA`)
- **In-app DLP-scrubbed reporter:** `https://metakronlabs.com/app` → Bug & Gap Reporter

Please do not disclose security issues publicly before we have had a chance to investigate and patch them.
