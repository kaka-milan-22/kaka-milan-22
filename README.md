# Kaka

**Building least-privilege infrastructure for non-human callers.**

I'm a Senior DevOps Engineer and independent developer working across Kubernetes, networking, Zero Trust,
and real-time systems. My open-source work applies cryptographic and policy boundaries
to AI agents: let them use privileged capabilities without inheriting raw secrets or
unconstrained authority.

[![Blog](https://img.shields.io/badge/blog-kakacn.com-59636e?style=flat-square)](https://blog.kakacn.com/)
[![Focus](https://img.shields.io/badge/focus-agent%20security-64748b?style=flat-square)](https://github.com/kaka-milan-22/AnB)

## Featured project · LingoTap

I built [LingoTap](https://github.com/kaka-milan-22/LingoTap) to learn English while browsing. Select a sentence to see its translation in context, hear it read aloud, or save a word for later.

[Official website](https://lingotap.kakacn.com/?utm_source=github&utm_medium=referral&utm_campaign=github_profile) · [GitHub repository](https://github.com/kaka-milan-22/LingoTap)

[![Add to Chrome](https://img.shields.io/badge/Add%20to%20Chrome-406552?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/lingotap/cfdncgeodbegdpcedkcgnofdkpnkmjdg)

![LingoTap translates Chinese, Japanese, and Korean sentences into English.](assets/lingotap-zh-ja-ko-to-english.gif)

[Watch LingoTap translate an English NASA Webb post into Chinese](assets/lingotap-nasa-webb.gif)

Built with TypeScript, WXT, and Manifest V3, with a choice of LLM providers and automated browser regression tests. [GitHub releases](https://github.com/kaka-milan-22/LingoTap/releases)

## Current focus

```text
untrusted agent  →  constrained interface  →  policy / custody boundary  →  capability
                      MCP · CLI · JSON          mTLS · allowlists             secrets · K8s · EVM
```

Prompt instructions are guidance. Security guarantees belong below the model—in
identity, authorization, key custody, policy enforcement, and auditable execution.

## Featured work

| Project | What it does | Boundary |
|---|---|---|
| **[AnB](https://github.com/kaka-milan-22/AnB)** · Go | Self-hosted secrets vault and compact KMS for AI agents | The client keeps ciphertext; a separate mTLS daemon holds the master key |
| **[AnB MCP](https://github.com/kaka-milan-22/AnB_MCP)** · Go | Lets agents use secrets through MCP without returning plaintext | Dedicated identity, scoped authorization, command allowlists, redacted output |
| **[RepoAudit](https://github.com/kaka-milan-22/repoaudit)** · Python | Static security auditing CLI for inspecting repositories before running their code | Traces sensitive data from source to destination and records supply chain evidence at a specific commit |
| **[kops](https://github.com/kaka-milan-22/kops)** · Python | Read-only Kubernetes diagnostics exposed as structured MCP tools | Hardcoded safe verbs, validated inputs, bounded output |
| **[wallet](https://github.com/kaka-milan-22/wallet)** · Python | Agent-native EVM wallet with machine-readable workflows | Policy gates, idempotency, audit trail, isolated signing path |

Also building **[kind-reminder](https://github.com/kaka-milan-22/kind-reminder)** for
single-node task orchestration and **[Encipherr](https://github.com/kaka-milan-22/aes_cli)**
for local AES-256-GCM encryption. **[agent-vault](https://github.com/kaka-milan-22/agent-vault)**
is the TypeScript predecessor to AnB and established its placeholder-based redaction model.

### Developer tools

**[IT Tools](https://github.com/kaka-milan-22/it-tools)** is a fork of [upstream IT-Tools](https://github.com/CorentinTh/it-tools) that I maintain and deploy on Cloudflare Pages at [tools.kakacn.com](https://tools.kakacn.com/). The live site offers 86 developer utilities. My work on the fork includes searchable tool guides, isolation for pages that handle sensitive inputs, and automated tests for cryptographic behavior and browser regressions.

## Engineering principles

| Principle | Practical consequence |
|---|---|
| Least privilege by construction | Give each agent only the identity, commands, and resources required for one job |
| Separate custody from execution | The component performing work should not own the root secret or signing key |
| Enforce below the prompt | Safety controls live in code and policy, not in instructions the model may ignore |
| Design for machines | Stable CLIs, structured JSON, idempotency, bounded output, and useful audit trails |

`Go` · `Python` · `Kubernetes` · `MCP` · `mTLS / PKI` · `AES-GCM` · `EVM` · `Terraform`
