# Hi, I'm Kaka 👋

**I build secrets & safety infrastructure for the age of AI agents.**

DevOps / platform engineer by trade (Kubernetes, networking, Zero Trust),
with a long-running obsession with applied cryptography and key management.
When you hand the keyboard to an autonomous agent, the old assumptions about
*who can read your secrets* and *who can sign a transaction* break. I build
the missing rails.

---

### 🔐 Secrets & key custody for agents

- **[AnB](https://github.com/kaka-milan-22/AnB)** — *Alice & Bob* · `Go`
  A client/server secrets vault for the age of AI agents. The client (**Alice**)
  keeps only ciphertext on disk; the master key lives inside a separate
  authenticated daemon (**Bob**) and acts as an encrypt/decrypt oracle over
  mutual TLS — the key never touches the client. Spiritual successor to
  agent-vault, with custody split into its own service.

- **[agent-vault](https://github.com/kaka-milan-22/agent-vault)** — `TypeScript` · [npm](https://www.npmjs.com/package/@kaka-milan-22/agent-vault)
  Keep secrets hidden from AI agents. A secret-aware file I/O layer: agents see
  placeholders like `<agent-vault:openai-key>`, never the real values that would
  otherwise flow through an LLM provider's servers.

- **[Encipherr (aes_cli)](https://github.com/kaka-milan-22/aes_cli)** — `Python`
  A no-frills local AES-256-GCM encryption CLI for text and files. Key via env
  var only; authenticated encryption; never overwrites your originals.

### 🤖 Agent-native infrastructure

- **[wallet](https://github.com/kaka-milan-22/wallet)** — `Python`
  An AI-agent-native EVM wallet — a CLI built for LLM agents, scripts, and cron
  jobs to call, with safety rails an autonomous caller can't bypass.

- **[kops](https://github.com/kaka-milan-22/kops)** — `Python`
  Read-only `kubectl` exposed to Claude Code as an MCP server. Verbs are
  hardcoded and safe; returns structured JSON instead of text tables. One-shot
  `triage` and `inventory` tools collapse multi-step diagnostics into a single
  round-trip.

- **[kind-reminder](https://github.com/kaka-milan-22/kind-reminder)** — `Go`
  A single-node task orchestration engine: scheduled, ordered steps
  (Shell → Webhook → Notification) where each step can reference prior results.
  API-first, zero external dependencies.

---

### Stack

`Go` · `Python` · `Kubernetes` · `mTLS / PKI` · `AES-GCM` · `MCP` · `EVM / on-chain` · `Cloudflare Workers`

> Theme: the same principle runs through all of it — **least privilege for
> non-human callers.** Agents are powerful and careless; the infrastructure has
> to assume the caller can't be trusted to behave.
