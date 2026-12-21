# MEKIA Connect & MEKIA Studio (`mekia-connect` v1.4)

> **Idioma / Language:** **Español** · [English](https://github.com/stiven-skyward/mekia-connect/blob/main/README.en.md)

Infraestructura local-híbrida de IA soberana y **MEKIA Studio** (interfaz gráfica agéntica local y web) para **Windows, macOS y Linux**: elige **`mekia-qwen-4-local` (`$0`)** como modelo local directamente en **OpenCode, Claude Code, Codex, Cursor, Windsurf, VS Code, Hermes y Antigravity**, orquesta tus modelos locales (`$0`) y tus propias claves de nube (**BYOK**) con roles independientes (**Orquestador**, **Ejecutor**, **Revisor**), **escalación automática a Búsqueda Web en vivo** para datos actuales, **Biblioteca Viva RAG estricta (`48,901+` fichas verificadas ES ↔ EN)**, **binarios nativos Windows + Linux x86_64 CPU/CUDA con sampler C11 Anti-CJK**, **Modo MCP Compacto (`-79.6%`)**, **Escudo Políglota (11 lenguajes)** y **Proxy DLP**.

- **Web oficial:** https://metakronlabs.com
- **MEKIA Studio (Web + Puente Local) y Dashboard:** https://metakronlabs.com/app#studio
- **Documentación técnica completa:** https://metakronlabs.com/docs
- **API Alfa Pública (AWS + Cloudflare):** https://api.metakronlabs.com
- **Repositorio público de configuración y docs:** https://github.com/stiven-skyward/mekia-connect

---

## Instalación y puesta en marcha en 1 comando

### Opción A — Conexión 1-comando a tus 8 IDEs (sin instalar Python)
Auto-detecta y enlaza **OpenCode, Claude Code, Cursor, Codex, Antigravity, Windsurf, VS Code y Hermes** creando respaldos `.mekia.bak`:

```powershell
# Windows (PowerShell 5.1 / 7+ — copia el comando con tu -Code en metakronlabs.com/app)
irm https://api.metakronlabs.com/connect/install.ps1 | iex
```
```bash
# macOS / Linux / WSL
curl -fsSL https://api.metakronlabs.com/connect/install.sh | bash
```

### Opción B — Motor Local Completo (`$0` siempre) + MEKIA Studio GUI
```bash
pip install --upgrade mekia-connect
mekia up
mekia studio
```
- `mekia up` realiza login (si falta), auto-diagnóstico de hardware y de los 8 IDEs, activa MCP Compacto (`-79.6%`), inicia el Hub local en `127.0.0.1:8788` y verifica la conexión en vivo.
- `mekia studio` abre **MEKIA Studio** en tu navegador conectado al Hub local.

---

## Capacidades principales en v1.4

### 1. MEKIA Studio (GUI Local `127.0.0.1:8788` + Web `metakronlabs.com/app#studio`)
Workbench agéntico monocromático con **18 herramientas nativas** (explorador de workspace, checklist vivo `update_steps`, artefactos Markdown descargables, Snapshot/Undo atómico por edición, aprobación SSE de comandos, `delegate_to_executor`, `request_review` y `web_search`):
- **Orquestación Multi-Rol (`Roles de Modelos`):**
  - **Orquestador:** promovido automáticamente a tu modelo de nube BYOK al conectar una clave (o Qwen 4 local si trabajas 100% offline).
  - **Ejecutor:** **Qwen 4 Local (`$0`)** de forma predeterminada (cambiable a nube si deseas modo *Solo Nube*).
  - **Revisor:** **Escudo Políglota 11L + Local (`$0`)** por defecto.
  - Presets 1-clic: **Híbrido**, **100% Local**, **Solo Nube** y **Personalizado**.
- **Bóveda BYOK 100% Local + Firewall DLP Saliente:** soporta **OpenAI, Anthropic Claude, Google Gemini, OpenRouter, DeepSeek, Groq, xAI Grok y Ollama / LM Studio**. Las claves viven únicamente en tu equipo (`~/.mekia_connect/byok_vault.json` permisos `0600` o `localStorage` en modo web) y nunca se envían a AWS de Metakron.

### 2. Escalación Automática a Búsqueda Web y Política RAG Estricta
- **Datos actuales sin alucinaciones:** preguntas sobre hechos en tiempo real (presidente actual, precio del dólar/TRM hoy, criptomonedas, noticias, clima) escalan automáticamente al modelo de nube BYOK con **Búsqueda Web en vivo** (`web_search` + interruptor **Web**). Si no hay clave de nube conectada, MEKIA avisa honestamente que el modelo local offline no cuenta con acceso a internet.
- **RAG estricto (cero volcados crudos de LOGOS):** todas las respuestas las genera tu modelo activo (Qwen 4 local o BYOK de nube). La **Biblioteca Viva (`48,901+` fichas)** y el **Grafo LOGOS (`97,512` conceptos y relaciones)** se inyectan únicamente como contexto RAG verificable `[BIB-1..N]` en `< 15 ms`.

### 3. Enrutador Inteligente Multi-Nivel (`T0 → T5`, `mekia-auto` y Esfuerzo Adaptativo)
Aprovecha **todos los modelos y niveles de esfuerzo** de tu suscripción (Claude Code, Codex, Cursor, Antigravity, OpenCode, VS Code, Windsurf, Hermes y BYOK) empezando por la opción más barata capaz y escalando **un solo peldaño a la vez** cuando la verificación determinista detecta un fallo o sube la complejidad:
- **`T0` (`$0`, `<15 ms`):** determinista (SymPy, Escudo 11L, Memoria Colectiva/Local).
- **`T1` (`$0`):** `mekia-qwen-4-local` para tareas simples, tests, docs, boilerplate y traducciones (verificado antes de devolver).
- **`T2` (Económico · `low`):** `claude-haiku-5-5` / `gpt-5.6-luna` / `gemini-4-hydrogen` / `composer-2.5` — ejecutor rápido y **primer escalón de reparación si `T1` falla**.
- **`T3` (Balanceado · `medium`):** `claude-sonnet-5-5` / `gpt-6.1-terra` / `gemini-4-neon` — multi-archivo, debugging y diseño API.
- **`T4` (Frontera · `high`):** `claude-opus-5-5` / `gpt-6.2-sol` / `gemini-4-carbon` — arquitectura profunda, seguridad y concurrencia crítica.
- **`T5` (Ultra-Frontera · `max`, preset `quality`):** `claude-fable-5-2` / `gpt-6.2-astra` / `gemini-4-argon`.
- Incluye presets **`eco` | `balanced` | `quality` | `local_only`**, techo configurable (`--max-tier T1..T5`), tope de costo por turno (`cap-usd`), **aprendizaje empírico de suelos** por `(IDE, categoría)`, modelo virtual **`mekia-auto`**, 4 subagentes nativos para Claude Code (`~/.claude/agents/mekia-t*.md`), 4 perfiles TOML para Codex (`mekia-auto|fast|balanced|frontier`), reescritura opcional de modelo + esfuerzo en el proxy (`mekia use claude|codex|opencode --smart` y `mekia router proxy on`) con fallback automático ante `model_not_found`, y `mekia_consult(role="route")` manteniendo **3/18** herramientas MCP compactas (`-79.6%`).

### 4. Modelo Local Seleccionable `mekia-qwen-4-local` en Cualquier Editor (`.mkia v2`, C11 Anti-CJK)
- Elige **`mekia-qwen-4-local`** (Qwen 4 local a `$0`) directamente en tu editor favorito a través de las APIs locales **OpenAI (`/v1/chat/completions`, `/v1/models`)**, **OpenAI Responses (`/v1/responses`)**, **Anthropic (`/v1/messages`, `/v1/messages/count_tokens`)** y descubrimiento Ollama (`/api/tags`):
  - **OpenCode:** registrado automáticamente al ejecutar `mekia up` (`tool_call: true`) -> abre `/models` y selecciona **`MEKIA Qwen 4 Uncensored Local ($0)`**.
  - **VS Code:** registrado automáticamente en `chatLanguageModels.json` (BYOK nativo, `toolCalling: true`) y `mcp.json` (recarga ventana -> *Chat: Manage Language Models*; también Continue.dev).
  - **Claude Code:** ejecuta `mekia use claude` (o `mekia local-model enable claude` para dejarlo persistente en `~/.claude/settings.json`).
  - **ChatGPT Codex CLI:** perfil registrado automáticamente en `~/.codex/mekia-local.config.toml` (`wire_api = "responses"`) -> ejecuta `codex --profile mekia-local` (o `mekia use codex`).
  - **Cursor:** recomendado por **MCP Multi-Rol local** (sin túnel, regla `alwaysApply: true`, skills `~/.cursor/skills/` y *User Rules* globales: nube orquesta, `mekia-qwen-4-local` ejecuta y Escudo 11L audita). *Nota:* Cursor enruta *Override OpenAI Base URL* por su nube (`api2.cursor.sh`), así que un `127.0.0.1` directo en el selector requiere un túnel HTTPS (`cloudflared tunnel --url http://127.0.0.1:8788`).
  - **Google Antigravity:** MCP + **plugin always-on Multi-Rol** (`~/.gemini/config/plugins/mekia-connect/rules/AGENTS.md`) + skill `mekia-qwen-4-local` (`mekia_consult(role="executor", max_tokens=64..8192)`).
  - **Windsurf / Hermes Agent:** Hermes auto-configurado en `~/.hermes/mekia-provider.yaml`; Windsurf conectado vía MCP local (`mcp_config.json`) + `http://127.0.0.1:8788/v1` si admite localhost.
- Incluye binarios nativos **Windows (`.exe` + CUDA `.dll`) y Linux x86_64 (`bin/mekia` + `libmekia_cuda.so` con `sm_61..sm_89`)**, sampler nativo C11 **Anti-CJK (`ban_cjk`)**, guardia **Anti-Think-Leak** (bloquea monólogo interno sin `<think>` y cierra bloques Markdown al truncar), anclaje **Logos RAG automático** con filtrado de stopwords ES/EN y solapamiento léxico (`≥ 0.72` con solapamiento o `≥ 0.85`), **auditor determinista de estequiometría química y seguridad** (`review_flags`/`review_priority` con auto-reintento), salida hasta **`8192` tokens** (con `finish_reason`/`stop_reason` exacto en OpenAI/Anthropic) y **Gobernador Adaptativo** (`auto | cpu | hybrid | gpu`, `0 MB VRAM` en reposo).

### 5. Modo MCP Compacto Lazy-Load (`-80.2%` Overhead) y 8 IDEs
- Expone solo **3 herramientas raíz** (`mekia_consult`, `mekia_absorb`, `mekia_tools`) al arrancar la sesión y desbloquea bajo demanda las **18 herramientas completas** + `mekia_library_search`.
- Auto-conexión para **OpenCode, Claude Code, Cursor, Codex, Antigravity, Windsurf, VS Code y Hermes**.

### 6. Escudo Políglota (11 Lenguajes), Cerebro Colectivo y Proxy DLP
- **Escudo Políglota (`< 5 ms`, `0` tokens):** auditoría estática determinista para Python, TypeScript, JavaScript, Rust, C, C++, Go, C#, SQL, Bash y PowerShell + Snapshot/Undo atómico + `mekia guard install`.
- **Cerebro Colectivo Multi-IDE:** embeddings ONNX MiniLM-L12 (384-dim), corroboraciones multi-IDE, votación `▲`/`▼`, filtro DLP/anti-inyección y cuarentena automática.
- **Proxy Transparente OpenAI / Anthropic (`127.0.0.1:8788`):** redacción DLP saliente de API keys/JWTs/secretos, compresión de logs, detección de bucles, failover y FinOps.

### 7. MKIR v3.0 — Lenguaje Autónomo para IAs (BPE Compacto + Tier-0 `<1 ms` + Multihilo AVX-512 > OpenBLAS + Z3 + Puentes)
- **Uso autónomo sin intervención humana:** cualquier IA descubre MKIR v3.0 vía `https://metakronlabs.com/.well-known/mkir.json`, `https://metakronlabs.com/mkir-spec.md`, MCP remoto/local (`mekia_lang`, **30 acciones**) o `POST /v1/lang/auto_solve`, resolviendo en **1 sola llamada** desde código (`MKIR/Python/TS/Rust/C`) o por intención sobre la **Stdlib verificada Z3** (`<2 ms`, `$0`, ahora con `matmul`, `conv1d`, `softmax`, `prefix_sum` y `map<K,V>`/`str`).
- **Auto-reparación `<1 ms` + VM Tier-0 instantánea + sintaxis BPE-compacta:** `auto_fix` corrige paréntesis, `let`, literales `i64/f64` y parámetros faltantes en `<1 ms` (subiendo el éxito de LLMs en 1 pasada hacia 100%) y reporta `cegis_repairs` + `repair_feedback`; `run_fast` ejecuta micro-scripts en `<1 ms` con `0.0 ms` de compilación; la sintaxis BPE-compacta (`a:f64[]`, `a[i]`, `m[r,c,cols]`, `a.len`, `@fn`) usa menos tokens `cl100k_base` que TypeScript (`-4.3%`), C++20 (`-11.0%`), Rust (`-16.3%`), CUDA (`-26.9%`), Python (`-35.7%`) y C11 (`-38.7%`).
- **Rendimiento nativo medido + Puentes de producción (`$0`):** pool CPU multihilo sin bloqueos **LLVM AVX-512/AVX2+FMA** más rápido que NumPy OpenBLAS incluso sin GPU (`12.0 µs` / **5.58×** en `N=100k`, `29.6 µs` / **2.94×** en `N=1M`, **1.06×** en `N=5M`) y **NVIDIA CUDA `sm_89`** (`535.8 GB/s` en RTX 4070), **HashMap + Strings + Puentes `fastapi`/`express_ts`/`pyo3_rust`/`python_sdk`**, certificados auditables **SMT-LIB2**, **CEGIS** y traducción determinista a **10 destinos (`$0`)**.

---

## Precios transparentes

- **Motor Local & MEKIA Studio (`$0` para siempre):** ilimitado (Studio GUI, Roles BYOK, Qwen 4 C11 Anti-CJK, Escudo 11L, SymPy, Proxy DLP, Snapshot/Undo, Git Guard y MCP Compacto).
- **Plan Free (`$0/mes`):** 40 consultas/día a Biblioteca Viva & Cerebro Colectivo AWS + 10 consultas web/día + **+15 consultas Cloud extra gratis** por cada receta global verificada que aportes.
- **Plan Pro (`$5 USD/mes`):** 100% libre de anuncios, 2,000 consultas Cloud/día, 500 web/día, hasta 5 equipos sincronizados y 365 días de historial FinOps con exportación CSV/JSON.
- **Team (`$12/usuario/mes`) y Enterprise (desde `$299/mes` VPC AWS dedicada):** Cerebro Privado de Organización, DLP centralizado, SSO SAML/OIDC y SLA.

---

## Comandos esenciales

```bash
mekia up                           # Instalación 1-paso: login + 8 IDEs + modelo mekia-qwen-4-local + Hub
mekia use claude                   # Lanzar Claude Code usando el modelo local mekia-qwen-4-local ($0)
mekia use claude --smart           # Lanzar Claude Code con enrutador inteligente T0->T5 y esfuerzo adaptativo
mekia use codex                    # Lanzar Codex CLI con --profile mekia-local (mekia-qwen-4-local)
mekia use codex --smart            # Lanzar Codex CLI con --profile mekia-auto (T0->T5)
mekia use opencode                 # Lanzar OpenCode con mekia-local/mekia-qwen-4-local
mekia use opencode --smart         # Lanzar OpenCode con mekia-local/mekia-auto (T0->T5)
mekia router status --ide claude   # Ver politica, escalera T0->T5, esfuerzo y estadisticas de enrutamiento
mekia router classify "tu tarea"   # Simular clasificacion, modelo, esfuerzo y ahorro estimado
mekia router mode eco              # Cambiar preset: eco | balanced | quality | local_only
mekia router apply                 # Re-aplicar reglas T0->T5, perfiles Codex y subagentes Claude

# Skills Adaptativas (45 skills SKILL.md listas + auto-aprendizaje de tareas repetitivas)
mekia skills list                  # Ver las 45+ skills integradas (matemáticas T0, login/UI, web, docs, GitHub, DevOps...)
mekia skills match "crear login"   # Comprobar qué skill encaja y si pide confirmación
mekia skills run math-calculus-advanced "integral de 0 a pi de sin(x)"   # Ejecutar skill determinista T0 ($0)
mekia skills learn --scan-history  # Detectar tareas repetitivas en tu historial y proponer nuevas skills
mekia skills confirm <slug>        # Activar una skill candidata (añade --always para recordar 'siempre usar')
mekia skills import-github <url>   # Importar SKILL.md desde GitHub (solo GET, sin ejecutar scripts)
mekia skills export --ide all      # Exportar SKILL.md a Antigravity, Claude Code, Codex, Cursor, OpenCode, Windsurf y VS Code
mekia skills evolve                # Evolución incremental (triggers, lecciones, bajada de tier, compilación T0; también corre automático cada 15 min)
mekia skills history <slug>        # Ver historial de versiones y madurez (L0..L3) de una skill
mekia lang auto-solve --intent "matmul" --to rust       # 1 llamada autónoma MKIR v3.0 (Stdlib ML 2D Z3 -> Rust a $0)
mekia lang run ml_matrix_kernels --fast                 # Ejecución instantánea en VM Tier-0 (<1 ms frío, 0 ms compile)
mekia lang bpe ml_matrix_kernels                        # Emitir sintaxis BPE ultra-compacta (mismo SHA-256 canónico)
mekia lang bridge parallel_simd_dot --framework fastapi # Generar puente FastAPI/Express/PyO3/SDK a $0
mekia lang evolve --fuzz 16                             # Evolución autónoma: fuzzing diferencial + reglas Z3 + 0 regresiones
mekia lang verify parallel_simd_dot --strict            # Verificación formal Z3 SMT de MKIR v3.0
mekia lang cegis mi_codigo.py --from python             # Lifter + auto-reparación CEGIS desde contraejemplos ($0)
mekia lang bench parallel_simd_dot par_dot --n 1000000 --gpu  # Benchmark CPU multihilo AVX-512 (> OpenBLAS) + CUDA
mekia skills rollback <slug>       # Revertir una skill a su versión estable anterior
mekia local-model                  # Ver endpoints, estado y guía para usar mekia-qwen-4-local en los 8 IDEs
mekia local-model enable claude    # Fijar mekia-qwen-4-local de forma permanente en ~/.claude/settings.json
mekia studio                       # Abrir MEKIA Studio GUI en http://127.0.0.1:8788/
mekia doctor                       # Diagnóstico completo: Hub, GPU, Qwen 4, Biblioteca Viva y 8 IDEs
mekia proxy-env --local            # Imprimir variables OPENAI_MODEL / ANTHROPIC_MODEL = mekia-qwen-4-local
mekia model unload                 # Liberar VRAM/RAM al instante (0 MB en reposo)
```
